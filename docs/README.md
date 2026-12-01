# Internal & Developer Documentation

This directory documents how `storage` works under the hood—covering system architecture, the 3-step upload and SSE progress pipeline, filesystem security invariants, concurrency control, and architectural decisions.

## Tech Stack

| Layer | Technology | Source |
| --- | --- | --- |
| Language | Go `1.26.2` | [`go.mod`](../go.mod) |
| HTTP Server & Router | `net/http` (`http.ServeMux` method routing) | [`internal/server/server.go`](../internal/server/server.go) |
| Recursive Traversal | `github.com/charlievieth/fastwalk` `v1.0.14` | [`internal/fsutil/walk.go`](../internal/fsutil/walk.go) |
| Linting & Formatting | `golangci-lint` `v2.12` (`gofmt -s`, `goimports`) | [`.golangci.yml`](../.golangci.yml) |
| Containerization | Multi-stage Alpine `3.24` | [`Dockerfile`](../Dockerfile) |

## Guides

- [Architecture & Request Lifecycle](./architecture.md) — Layer boundaries, startup, graceful shutdown, Go 1.22+ routing, cross-cutting concerns, and extension points.
- [Upload Pipeline & SSE Progress](./upload-and-sse.md) — How `POST /upload`, `PATCH /upload`, and `GET /progress` coordinate temp files, `uploadProgressStore`, `progressTracker` state, and multi-subscriber SSE fan-out.
- [Security, Filesystem & Concurrency](./security-and-concurrency.md) — Path traversal prevention, symlink/hardlink rejection, `fastwalk` search, and `PathLocks`.
- [Architecture Decision Records (ADRs)](./decisions/README.md) — Why key design choices were made and what trade-offs they carry.

## Local Development

### Prerequisites

- **Go**: `1.26.2` (see [`go.mod`](../go.mod))
- **Make**: GNU Make
- **golangci-lint**: `v2.12` (matching [`.github/workflows/test.yml`](../.github/workflows/test.yml))

### Makefile Targets

| Target | Command | Purpose |
| --- | --- | --- |
| `make` / `make all` | `fmt lint build` | Format, lint, and build the production binary. |
| `make test` | `go test -race -v ./...` | Run all tests with the race detector enabled. |
| `make fmt` | `gofmt -s -w .` | Format all Go files in place. |
| `make lint` | `golangci-lint run ./...` | Run linters configured in [`.golangci.yml`](../.golangci.yml). |
| `make verify` | `golangci-lint config verify` | Validate `.golangci.yml` schema. |
| `make build` | `go build -ldflags="-s -w" -tags production -o bin/storage ./cmd/storage` | Build stripped production binary to `bin/storage`. |
| `make clean` | `go clean -cache && rm -rf bin` | Clear Go build cache and remove `bin/`. |

### CI Checks

Every push and pull request to `main`/`master` runs [`.github/workflows/test.yml`](../.github/workflows/test.yml):

- `gofmt -s -l .` (must produce no output)
- `go mod tidy` + `git diff --exit-code`
- `go test -race -v -coverprofile=coverage.txt -covermode=atomic ./...`
- `golangci-lint` (`v2.12`) with rules from [`.golangci.yml`](../.golangci.yml) (`lll` max line length `120`, `revive` exported doc comments, `gosec` excluding `G120`, `gocritic`, `goimports`).
