# Architecture & Request Lifecycle

## High-Level Component & Dependency Flow

`storage` is a single-binary, layered Go HTTP service. Dependencies flow strictly downward—domain and utility packages (`model`, `fsutil`, `locks`) have no knowledge of HTTP or `server`.

```mermaid
flowchart TD
    CLI["cmd/storage/main.go (CLI + Signal Handling)"] --> Server["internal/server/server.go (NewServer)"]
    Server --> MW["internal/middleware (Logger: dev or prod)"]
    Server --> Handler["internal/handler (HTTP Handlers)"]
    MW --> Mux["http.ServeMux (Go 1.22+ Method Routing)"]
    Mux --> Handler
    Handler --> FSUtil["internal/fsutil (ValidatePath, Walk, ListDir)"]
    Handler --> Locks["internal/locks (PathLocks)"]
    Handler --> Store["uploadProgressStore (sync.Map)"]
    FSUtil --> Model["internal/model (Item)"]
```

## 1. Entrypoint & Graceful Shutdown (`cmd/storage/main.go`)

1. **Flag & Environment Resolution**:
   - Parses `-p` / `--port` flags.
   - Falls back to `os.Getenv("PORT")`, then `"8080"`.
   - Requires exactly one positional argument: the storage root directory.
2. **Root Validation**:
   - Resolves `filepath.Abs(storagePath)` and verifies via `os.Stat` that the path exists and is a directory (`fi.IsDir()`).
3. **Server Startup & Shutdown**:
   - Starts `srv.ListenAndServe()` in a goroutine and forwards non-`http.ErrServerClosed` errors to `srvErr`.
   - Listens for `SIGINT` and `SIGTERM` on a `shutdown` channel.
   - On signal, calls `srv.Shutdown(ctx)` with a `15 * time.Second` timeout, falling back to `srv.Close()` if graceful shutdown fails.

## 2. HTTP Server & Routing (`internal/server/server.go`)

`server.NewServer(cfg)` constructs a `handler.Handler` bound to `cfg.StorageRoot` and registers 8 routes on `http.NewServeMux()` using Go 1.22+ method+wildcard patterns:

| Pattern | Handler Method | Purpose |
| --- | --- | --- |
| `GET /src/{path...}` | `h.GetSrc` | List directory or search recursively (`?q=`) |
| `POST /src/{path...}` | `h.PostSrc` | Create directory |
| `PUT /src/{path...}` | `h.PutSrc` | Rename file or directory |
| `DELETE /src/{path...}` | `h.DeleteSrc` | Delete file or directory (`os.RemoveAll`) |
| `POST /upload/{path...}` | `h.PrepareUpload` | Register upload session & allocate temp file |
| `PATCH /upload/{path...}` | `h.StreamUpload` | Stream raw file bytes & commit to target |
| `GET /progress/{path...}` | `h.UploadProgress` | Stream upload progress via SSE |
| `GET /download/{path...}` | `h.DownloadFile` | Download or inline-preview (`?preview=true`) |

## 3. Cross-Cutting Concerns

### Timeouts

`http.Server` is configured with:

- `ReadTimeout: 2 * time.Hour`
- `WriteTimeout: 2 * time.Hour`
- `IdleTimeout: 120 * time.Second`

The 2-hour read/write timeouts accommodate large file uploads (up to 10 GB) and long-lived SSE progress streams.

### Error Handling

All JSON errors are emitted via `sendError(w, status, msg)` in [`internal/handler/helper.go`](../internal/handler/helper.go) as `{"error": "<message>"}`. `500 Internal Server Error` responses are also logged with `log.Printf`.

### Build-Tag Middleware (`internal/middleware/`)

`middleware.Logger` uses Go build tags to switch behavior at compile time (see [ADR-003](./decisions/003-build-tag-logging-middleware.md)):

- **Development (`//go:build !production`, `log_dev.go`)**:
  - Intercepts `OPTIONS` preflight requests and responds with `204 No Content` plus permissive CORS headers (`Access-Control-Allow-Origin: *`).
  - Wraps `http.ResponseWriter` in a custom `responseWriter` to capture the status code and logs `METHOD /path STATUS in {duration}ms`.
  - Implements `Flush()` (delegating to `http.Flusher`) and `Unwrap()` so SSE streaming in `UploadProgress` works transparently through the wrapper.
- **Production (`//go:build production`, `log_prod.go`)**:
  - `Logger` is a zero-overhead no-op returning `next` directly. `make build` passes `-tags production`.

## 4. Extending the Server

To add a new endpoint:

1. Add the handler method on `*Handler` in `internal/handler/`, validating `{path...}` with `fsutil.ValidatePath` and `fsutil.RejectSymlinksAndHardlinks` before any filesystem access.
2. Acquire `h.Locks.Lock(parentDir)` for any mutating operation.
3. Register the Go 1.22+ method pattern on `mux` in [`internal/server/server.go`](../internal/server/server.go).
4. Add unit/handler tests in `internal/handler/handler_test.go` and run `make test && make lint`.
