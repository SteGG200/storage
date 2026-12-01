# Upload Pipeline & SSE Progress

File uploads are split into three endpoints (`PrepareUpload`, `UploadProgress`, `StreamUpload`) so the server can validate metadata and allocate a temporary file before any large binary payload is streamed, while broadcasting real-time byte counts over Server-Sent Events (SSE). See [ADR-001](./decisions/001-three-step-upload-and-sse.md) for the design rationale.

## End-to-End Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Handler (upload.go)
    participant S as uploadProgressStore
    participant FS as Filesystem

    C->>H: POST /upload/{dir} (name, size, modifiedAt)
    H->>FS: ValidatePath, RejectSymlinksAndHardlinks, CheckDuplicate
    H->>FS: os.CreateTemp(targetPath, "upload-*.tmp")
    H->>S: Register(filePath, tempPath, size, modTime)
    Note over S: Starts 1-hour expireTimer
    H-->>C: 200 OK {"status":"oke"}

    par Optional SSE Progress
        C->>H: GET /progress/{dir}/{name}
        H->>S: Subscribe(filePath)
        S-->>H: buffered chan int64 (cap 10) + current bytes
        loop On each Write()
            H-->>C: data: {"bytesWritten":N,"totalBytes":M}
        end
    and Binary Stream
        C->>H: PATCH /upload/{dir}/{name} (Content-Length == size)
        H->>S: Tracker(filePath) (stops expireTimer)
        H->>FS: io.Copy(progressWriter, io.LimitReader(r.Body, totalSize))
        H->>FS: tempFile.Sync(), os.Rename(tempPath, filePath), os.Chtimes
        H->>S: tracker.Cleanup() (closes channels, deletes store entry)
        H-->>C: 200 OK {"status":"oke"}
    end
```

## Tracker Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Registered: "POST /upload/{dir} (1h expireTimer)"
    Registered --> Streaming: "PATCH /upload/{file} claims Tracker()"
    Registered --> Expired: "1h elapsed without PATCH"
    Streaming --> Committed: "Sync + Rename + Chtimes succeed"
    Streaming --> Failed: "IO or validation error"
    Expired --> CleanedUp: "Cleanup()"
    Committed --> CleanedUp: "defer tracker.Cleanup()"
    Failed --> CleanedUp: "defer tracker.Cleanup()"
    CleanedUp --> [*]
```

## 1. Session Initialization (`PrepareUpload`)

Handled by `POST /upload/{path...}` in [`internal/handler/upload.go`](../internal/handler/upload.go):

1. Validates the target directory (`fsutil.ValidatePath`, `fsutil.RejectSymlinksAndHardlinks`, `os.Stat` + `fi.IsDir()`).
2. Wraps `r.Body` with `http.MaxBytesReader(w, r.Body, 10<<20)` (10 MiB) and parses form fields:
   - `name` (required): validated with `fsutil.ValidateName` and `fsutil.CheckDuplicate`.
   - `size` (required): parsed as `int64`; must be `> 0` and `<= 10 GB` (`maxUploadSize = 10 * 1024 * 1024 * 1024`).
   - `modifiedAt` (optional): parsed as `time.RFC3339` or `time.RFC3339Nano`.
3. Acquires `h.Locks.Lock(targetPath)` to create `upload-*.tmp` inside `targetPath` via `os.CreateTemp`, then immediately closes it and unlocks.
4. Registers the session in `h.uploadStore` keyed by `filepath.Join(targetPath, name)`.

## 2. In-Memory Progress Store (`upload_progress_store.go`)

`uploadProgressStore` wraps a `sync.Map` mapping target `filePath` -> `*progressTracker`:

- **Expiration**: `Register` attaches a `time.AfterFunc(time.Hour, t.Cleanup)`. If the client never calls `PATCH /upload/...` within 1 hour, `Cleanup()` removes the store entry, closes subscriber channels, and deletes the `.tmp` file. Calling `s.Tracker(filePath)` in `StreamUpload` stops `expireTimer`.
- **Multi-Subscriber Fan-Out**:
  - `Subscribe()` creates a buffered `chan int64` of capacity `10`, immediately pushes `t.current`, and adds it to `t.subscribers`.
  - `Publish(written)` updates `t.current` and sends `written` to every subscriber channel. If a subscriber channel is full (slow client), `Publish` drains one stale value from that channel and attempts to send the latest `written` count so slow consumers do not block the upload stream.
- **Cleanup**: `tracker.Cleanup()` uses `sync.Once` to delete the entry from `sync.Map`, close all subscriber channels (which terminates `UploadProgress` loops), and remove `tempPath` (if `os.Rename` already moved it, `os.Remove` is a harmless no-op).

## 3. Binary Streaming & Atomic Commit (`StreamUpload`)

Handled by `PATCH /upload/{path...}`:

1. Looks up the active tracker via `h.uploadStore.Tracker(filePath)` and schedules `defer tracker.Cleanup()`.
2. Verifies `Content-Length` is present, positive, `<= maxUploadSize`, and exactly equal to `tracker.totalSize`.
3. Opens `tracker.tempPath` (`os.O_WRONLY|os.O_TRUNC`, mode `0600`) and copies `io.LimitReader(r.Body, tracker.totalSize)` through `progressWriter`, which invokes `tracker.Publish(written)` on every `Write`.
4. Calls `tempFile.Sync()` and `tempFile.Close()`.
5. Acquires `h.Locks.Lock(parentDir)` and atomically moves the file into place with `os.Rename(tracker.tempPath, filePath)`.
6. If `modifiedAt` was supplied in step 1, restores timestamps via `os.Chtimes(filePath, *tracker.modTime, *tracker.modTime)`.

## 4. SSE Progress Stream (`UploadProgress`)

Handled by `GET /progress/{path...}`:

- Sets `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `Connection: keep-alive`, and `X-Content-Type-Options: nosniff`.
- Requires `http.Flusher` (supported through `middleware.Logger`'s `responseWriter.Flush()`).
- If no active upload exists for the path, emits `data: {"error":"file uploading progress not found"}` and returns.
- Otherwise, loops on `ctx.Done()` and `progressCh`, flushing `data: {"bytesWritten":...,"totalBytes":...}` until the upload finishes and `Cleanup()` closes `progressCh`.

### Known Gotchas

- **Duplicate check timing**: `CheckDuplicate` runs during `PrepareUpload`, not `StreamUpload`; two concurrent `PrepareUpload` calls for the same filename before `StreamUpload` commits will overwrite the `uploadStore` entry for `filePath` (leaving the first `.tmp` file until its 1-hour timer expires).
- **Temp file placement**: Temp files are created inside `targetPath` (not `/tmp`) so the final `os.Rename` stays on the same filesystem and remains an atomic rename rather than a cross-device copy.
