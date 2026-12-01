# ADR-003: Build-Tag Gated Request Logging Middleware

## Status

Accepted

## Context

Per [`SPECIFICATION.md`](../../SPECIFICATION.md), request logging (`METHOD /path {time}ms`) should only be attached when building without the `production` build tag.

## Decision

Implement `middleware.Logger` using two files in [`internal/middleware/`](../../internal/middleware/):

- `log_dev.go` (`//go:build !production`): logs request method, path, status code, and duration in milliseconds, and handles `OPTIONS` CORS preflight requests.
- `log_prod.go` (`//go:build production`): returns `next` directly as a no-op.

`Makefile` passes `-tags production` in `make build`.

## Alternatives Considered

### Runtime Flag or Environment Variable (`DEBUG=true`)
- **Pros**: Toggleable without recompiling the binary.
- **Cons**: Leaves wrapper allocation (`responseWriter`) and conditional checks on every request in production.
- **Rejected**: Violates the `SPECIFICATION.md` requirement to gate the middleware at build time via the `production` tag.

## Consequences

- Production binaries compiled with `make build` (`-tags production`) have zero logging/CORS middleware overhead.
- Local `go run` or `go build` without `-tags production` automatically enables request logging and dev CORS preflight handling.
- Any `responseWriter` wrapper in `log_dev.go` must implement `http.Flusher` (`Flush()`) and `Unwrap()` so SSE streaming in `UploadProgress` continues to work in development builds.
