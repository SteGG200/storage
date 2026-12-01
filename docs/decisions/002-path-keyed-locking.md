# ADR-002: Path-Keyed Mutexes (`PathLocks`) for Filesystem Concurrency

## Status

Accepted

## Context

Concurrent HTTP requests can create folders, rename items, delete items, or commit uploads in the same directory at the same time, introducing TOCTOU (time-of-check to time-of-use) races between duplicate/existence checks and filesystem mutations.

## Decision

Use [`locks.PathLocks`](../../internal/locks/locks.go), a `sync.Map` mapping directory paths to `*sync.Mutex`, acquired via `defer h.Locks.Lock(parentDir)()` around mutating operations (`PostSrc`, `PutSrc`, `DeleteSrc`, `PrepareUpload` temp creation, `StreamUpload` rename).

## Alternatives Considered

### Single Global `sync.Mutex`
- **Pros**: Trivial implementation and impossible to deadlock across paths.
- **Cons**: Serializes all mutations across the entire storage tree, blocking unrelated directories.
- **Rejected**: Unnecessary contention when users operate on separate directories.

### Relying Solely on OS Filesystem Atomicity
- **Pros**: Zero in-process lock state.
- **Cons**: Multi-step checks (`CheckDuplicate` followed by `os.Mkdir`, or `os.Lstat` followed by `os.Rename`) still race under concurrent requests.
- **Rejected**: Does not prevent TOCTOU races.

## Consequences

- Mutations within the same parent directory are serialized while operations on different directories run concurrently.
- Each handler acquires at most one directory lock at a time, avoiding lock-ordering deadlocks.
- Entries in `sync.Map` are retained for the lifetime of the process (bounded by the number of distinct mutated directories).
