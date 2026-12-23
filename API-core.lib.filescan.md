# core.lib.filescan

Shared directory traversal primitives for plugins and the host.

The packaged host supplies `logscan.list_dir`, which returns entry type
metadata in one native enumeration; development runtimes transparently
fall back to LuaFileSystem (`lfs`).

The walk helpers are coroutine-aware: when running inside a coroutine
the built-in checkpoint timer yields control periodically so that
long scans do not starve the UI event loop.

### `listDir(path)`

List immediate children of a directory.

Uses the native `logscan.list_dir` when available; otherwise falls back
to LuaFileSystem. Returns an empty table when the path does not exist or
cannot be read. The `.` and `..` entries are always excluded.

**Parameters**

- `path` `string`: absolute directory path.

**Returns**

- `table`: array of `{ name: string, dir: boolean }` entry records.

### `newCheckpoint([opts])`

Create a cooperative yield checkpoint for use inside a coroutine.

Returns a no-op function when the current context is not yieldable
(e.g. the main thread), so callers never need to check
`coroutine.isyieldable` themselves.

Each call to the returned function increments an operation counter; when
the counter reaches `max_ops_per_step` or the wall-clock budget expires
the coroutine yields and the counters reset.

**Parameters**

- `opts` `table`: options table.
  - `opts.budget_ms` `number`: wall-clock milliseconds allowed per step.
  - `opts.max_ops_per_step` `number`: maximum operation ticks between yield checks.

**Returns**

- `function`: a `checkpoint()` closure to call inside a traversal loop.

### `walk(root[, opts])`

Recursively collect files under a root directory.

The traversal is depth-first. When running in a coroutine the built-in
checkpoint yields periodically so long scans do not starve the UI.

**Parameters**

- `root` `string`: absolute path to the directory to walk.
- `opts` `table`: options table.
  - `opts.accept_file` `function`: `function(full_path, name, depth) -> boolean`; include only files for which it returns truthy.
  - `opts.should_descend` `function`: `function(full_path, name, depth) -> boolean`; descend only into directories for which it returns truthy.
  - `opts.max_depth` `number`: maximum directory depth (0 = root entries only).
  - `opts.max_files` `number`: stop after collecting this many files.
  - `opts.budget_ms` `number`: coroutine budget per step (forwarded to `newCheckpoint`).
  - `opts.max_ops_per_step` `number`: ops-per-step limit (forwarded to `newCheckpoint`).
  - `opts.checkpoint` `function`: pre-built checkpoint function; overrides the budget/ops options.

**Returns**

- `table`: array of absolute file paths (strings).


[← API Reference](API-Reference)
