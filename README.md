# Storage API Server

[![Go Version](https://img.shields.io/github/go-mod/go-version/SteGG200/storage)](https://go.dev/)
[![License](https://img.shields.io/github/license/SteGG200/storage)](./LICENSE)
[![Test & Lint](https://img.shields.io/github/actions/workflow/status/SteGG200/storage/release.yml?branch=master)](https://github.com/SteGG200/storage/actions/workflows/test.yml)

A local file management RESTful HTTP API server written in Go using `net/http` and `charlievieth/fastwalk`.

> [!CAUTION]
> This project was written almost entirely by AI.

## Features

- **File & Folder Operations**: List directories, search recursively, create folders, rename items, delete items, download/preview files, and stream uploads.
- **3-Step Resumable-Style Upload with SSE Progress**: Initialize upload metadata (`POST`), stream raw file bytes up to 10 GB (`PATCH`), and subscribe to real-time `bytesWritten` / `totalBytes` updates via Server-Sent Events (`GET`).
- **Concurrency Safety**: Path-keyed locking (`sync.Map` of mutexes) serializes mutating operations on the same directory while keeping unrelated paths parallel.
- **Security Hardening**:
  - Rejects symlinks and hardlinks.
  - Prevents path-traversal attacks outside the configured storage root.
  - Validates item names, duplicate entries, and `Content-Length` / `MaxBytesReader` limits.
- **Conditional Request Logging**: Build-tag gated middleware (`!production`) logs requests as `METHOD /path {duration}ms`.

---

## Getting Started

### Prerequisites

- **Go**: `1.26.2` or later (matching [`go.mod`](./go.mod))
- **Make** (optional, for convenience targets)
- **Docker** (optional, for containerized deployment)

### Build from Source

```bash
git clone https://github.com/SteGG200/storage.git
cd storage
make build
```

This compiles a production binary (`-tags production -ldflags="-s -w"`) to `./bin/storage`.

For a development build with request logging enabled:

```bash
go build -o bin/storage ./cmd/storage
```

### Run with Docker

Build and run the container using the provided [`Dockerfile`](./Dockerfile):

```bash
docker build -t storage .
docker run -d -p 8080:8080 -v /path/to/your/data:/storage --name storage storage
```

The container runs as a non-root `storage` user (`uid/gid 1000`), exposes port `8080`, and serves `/storage`.

---

## CLI Usage

Start the server by passing the target storage directory:

```bash
./bin/storage [flags] /path/to/storage
```

### Flags & Environment Variables

| Option         | Env Var | Default | Description                                         |
| -------------- | ------- | ------- | --------------------------------------------------- |
| `-p`, `--port` | `PORT`  | `8080`  | Port to listen on (`-p`/`--port` overrides `PORT`). |

The server handles `SIGINT` and `SIGTERM` for graceful shutdown with a 15-second timeout.

---

## API Documentation

All error responses return JSON in the form:

```json
{ "error": "description of the error" }
```

### `Item` Schema

```json
{
	"name": "example.txt",
	"path": "docs/example.txt",
	"size": 1024,
	"isDirectory": false,
	"modifiedAt": "2026-01-01T00:00:00Z"
}
```

### 1. List Directory

- **Endpoint**: `GET /src/{path...}`
- **Response (`200 OK`)**: JSON array of `Item` objects.

```bash
curl http://localhost:8080/src/
curl http://localhost:8080/src/docs
```

### 2. Search Recursively

- **Endpoint**: `GET /src/{path...}?q={query}`
- **Response (`200 OK`)**: JSON array of matching `Item` objects found recursively under `{path...}`.

```bash
curl "http://localhost:8080/src/docs?q=report"
```

### 3. Create Folder

- **Endpoint**: `POST /src/{path...}`
- **Form Data** (`multipart/form-data`):
  - `newName` (required): Name of the new folder.
- **Response (`201 Created`)**:

```json
{ "path": "docs/new-folder" }
```

```bash
curl -X POST -F "newName=new-folder" http://localhost:8080/src/docs
```

### 4. Rename Item

- **Endpoint**: `PUT /src/{path...}`
- **Form Data** (`multipart/form-data`):
  - `newName` (required): New base name for the file or folder.
- **Response (`200 OK`)**:
  - Directory: `{"path": "new/relative/path"}`
  - File: `{"status": "oke"}`

```bash
curl -X PUT -F "newName=renamed.txt" http://localhost:8080/src/docs/old.txt
```

### 5. Delete Item

- **Endpoint**: `DELETE /src/{path...}`
- **Response (`200 OK`)**: `{"status": "oke"}`

```bash
curl -X DELETE http://localhost:8080/src/docs/renamed.txt
```

### 6. Upload File (3-Step Flow with SSE Progress)

File uploads use three endpoints so clients can stream large files (up to **10 GB**) and monitor progress in real time:

1. **Prepare upload**: `POST /upload/{dirPath...}`
   - **Form Data**:
     - `name` (required): Target filename.
     - `size` (required): Exact byte size (`> 0`, `<= 10 GB`).
     - `modifiedAt` (optional): ISO 8601 / RFC 3339 timestamp to restore on the uploaded file.
   - **Response (`200 OK`)**: `{"status": "oke"}`

2. **Subscribe to progress (optional)**: `GET /progress/{filePath...}`
   - **Response (`200 OK`, `text/event-stream`)**:
     - Progress event: `data: {"bytesWritten":4500000,"totalBytes":10000000}`
     - Error event (if no active upload): `data: {"error":"file uploading progress not found"}`

3. **Stream file bytes**: `PATCH /upload/{filePath...}`
   - **Headers**: `Content-Length` (required, must match the `size` declared in step 1).
   - **Body**: Raw binary file content.
   - **Response (`200 OK`)**: `{"status": "oke"}`

```bash
# 1. Initialize upload for docs/hello.txt (12 bytes)
curl -X POST \
  -F "name=hello.txt" \
  -F "size=12" \
  http://localhost:8080/upload/docs

# 2. (In another terminal) Watch SSE progress
curl -N http://localhost:8080/progress/docs/hello.txt

# 3. Stream raw file bytes
curl -X PATCH \
  -H "Content-Length: 12" \
  --data-binary @hello.txt \
  http://localhost:8080/upload/docs/hello.txt
```

### 7. Download or Preview File

- **Endpoint**: `GET /download/{path...}`
- **Query Parameters**:
  - `preview=true` (optional): Serves the file inline without `Content-Disposition: attachment` or `Cache-Control: no-store` headers.
- **Response (`200 OK`)**: Raw file contents.

```bash
# Download as attachment
curl -OJ http://localhost:8080/download/docs/hello.txt

# Inline preview
curl "http://localhost:8080/download/docs/hello.txt?preview=true"
```

---

## Internals & Development

For how `storage` works under the hood (architecture, upload/SSE pipeline, security invariants, locking, and local development commands), see [`docs/`](./docs/README.md).

## License

This project is licensed under the terms of [LICENSE](./LICENSE).
