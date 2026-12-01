# Security, Filesystem & Concurrency

## 1. Path Traversal Prevention (`internal/fsutil/validate.go`)

Every endpoint passes the URL `{path...}` parameter through `fsutil.ValidatePath(h.StorageRoot, relPath)` before touching the filesystem:

1. Computes `absRoot, err := filepath.Abs(root)`.
2. Rejects any `requestedPath` that is absolute (`filepath.IsAbs`) or starts with `/` or `\` (`ErrPathTraversal`, mapped to `403 Forbidden`).
3. Joins and cleans the target: `targetPath := filepath.Clean(filepath.Join(absRoot, requestedPath))`.
4. Computes `rel, err := filepath.Rel(absRoot, targetPath)` and rejects `".."` or anything prefixed with `".." + string(filepath.Separator)`.

## 2. Symlink & Hardlink Rejection

`fsutil.RejectSymlinksAndHardlinks(path)` uses `os.Lstat(path)` (so symlinks are not followed):

- If the path does not exist (`os.IsNotExist`), it returns `nil` (allowing callers to handle `404` or creation separately).
- If `fi.Mode()&os.ModeSymlink != 0`, returns `ErrSymlink` (`403 Forbidden`).
- If `!fi.IsDir()`, inspects `fi.Sys().(*syscall.Stat_t)` and rejects `stat.Nlink > 1` (`ErrHardlink`, `403 Forbidden`).

Directory listing (`ListDir`) and recursive search (`Search`) also skip symlinks (returning `fs.SkipDir` for symlinked directories during `fastwalk`) and skip hardlinked files.

## 3. Name & Duplicate Validation

- **`ValidateName(name)`**: Trims whitespace and rejects empty strings, `/`, `\`, null bytes (`\x00`), `.`, `..`, and names longer than `255` bytes (`ErrInvalidName`, `400 Bad Request`).
- **`CheckDuplicate(dirPath, name)`**: Uses `os.Lstat` on `filepath.Join(dirPath, name)` and returns `ErrDuplicate` (`409 Conflict`) if an entry already exists.
- **Root Protection**: `PutSrc` (`PUT /src/`) and `DeleteSrc` (`DELETE /src/`) explicitly reject an empty `relPath` (`400 Bad Request`) so the storage root itself cannot be renamed or deleted.

## 4. Directory Listing & Recursive Search (`internal/fsutil/walk.go`)

- **`ListDir(storageRoot, targetDir)`**: Reads immediate children via `os.ReadDir`, filters out symlinks/hardlinks, and returns `[]model.Item` with slash-normalized paths relative to `storageRoot`.
- **`Search(storageRoot, searchRoot, query)`**: Uses `github.com/charlievieth/fastwalk.Walk` for concurrent directory traversal. Case-insensitive substring matching (`strings.Contains(strings.ToLower(name), queryLower)`) is performed in worker goroutines, and matching `model.Item` values are appended to `results` under a local `sync.Mutex`.

## 5. Path-Keyed Locking (`internal/locks/locks.go`)

`PathLocks` serializes mutating filesystem operations per directory without blocking operations on unrelated directories:

```go
val, _ := pl.locks.LoadOrStore(path, &sync.Mutex{})
mtx := val.(*sync.Mutex)
mtx.Lock()
```

`Lock(path)` returns an `unlock` closure (`defer unlock()`).

### Where Locks Are Acquired

| Operation | Locked Path | Reason |
| --- | --- | --- |
| `PostSrc` (create folder) | `targetPath` (parent dir) | Prevents TOCTOU race between `CheckDuplicate` and `os.Mkdir` |
| `PutSrc` (rename) | `parentDir` | Serializes `os.Lstat` destination check + `os.Rename` |
| `DeleteSrc` (delete) | `parentDir` | Serializes `os.RemoveAll` against sibling mutations |
| `PrepareUpload` (temp file) | `targetPath` (parent dir) | Serializes `os.CreateTemp` in target directory |
| `StreamUpload` (commit) | `parentDir` | Serializes final `os.Rename(tempPath, filePath)` |
