# ADR-001: 3-Step Upload Protocol with Out-of-Band SSE Progress

## Status

Accepted

## Context

`storage` supports uploading files up to 10 GB over HTTP while reporting real-time byte progress to clients. A single `POST` `multipart/form-data` request mixes metadata parsing with large binary streaming and cannot easily stream SSE progress back on the same HTTP response while the request body is still uploading.

## Decision

Split file uploads into three endpoints in [`internal/handler/upload.go`](../../internal/handler/upload.go):

1. `POST /upload/{dir}` (`PrepareUpload`): validates metadata (`name`, `size`, optional `modifiedAt`), allocates `upload-*.tmp` in the target directory, and registers a tracker in `uploadProgressStore`.
2. `GET /progress/{file}` (`UploadProgress`): streams `bytesWritten` / `totalBytes` updates via `text/event-stream` (SSE).
3. `PATCH /upload/{file}` (`StreamUpload`): streams the raw binary body with `Content-Length` verification, syncs, and atomically renames the temp file to the final path.

## Alternatives Considered

### Single `POST` Multipart Upload
- **Pros**: Simpler client integration (one HTTP call).
- **Cons**: Cannot push SSE progress on the upload response before the body completes; multipart boundary parsing adds overhead for multi-gigabyte payloads.
- **Rejected**: Does not support real-time server-sent progress for large files.

### WebSockets
- **Pros**: Bidirectional single connection for data and progress.
- **Cons**: Requires an external WebSocket library or custom framing; standard HTTP `Content-Length` and `io.Copy` streaming no longer apply.
- **Rejected**: Adds dependency and protocol complexity over `net/http`.

## Consequences

- Clients must perform two requests (`POST` then `PATCH`) and optionally open a `GET` SSE stream.
- Temp files are created in `targetPath` so `os.Rename` is atomic on the same filesystem.
- Unclaimed upload sessions require a 1-hour `expireTimer` in `uploadProgressStore` to clean up orphaned `.tmp` files.
