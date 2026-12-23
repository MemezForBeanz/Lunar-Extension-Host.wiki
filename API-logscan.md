# logscan

Native log scanner for the Log File Parser plugin.

Provides fast directory walking and per-file `"failed"` detection in C
while leaving batching, progress reporting, and cancellation to the Lua
orchestrator so the IUP UI thread stays responsive during large or
network-share scans.

### `list_dir(path)`

List the immediate entries of a single directory (non-recursive).

Returns an array of entry tables, each with fields:

- **`name`** (`string`) — entry name (no directory prefix).
- **`dir`** (`boolean`) — `true` if the entry is a sub-directory.

`.` and `..` are omitted. Returns an empty array if the directory
cannot be opened. The directory/file flag is obtained inline from the
Win32 `FindFirstFile` result, avoiding a separate stat round-trip for
each entry (important on network shares).

**Parameters**

- `path` `string`: Directory to list.

**Returns**

- `table`: Array of `{ name = string, dir = boolean }` entries.

### `scan_file(path)`

Scan a single file for lines containing the word `"failed"`.

`"failed"` is matched whole-word and case-insensitively. The most recently
seen `(type)` parenthetical on a non-failure line is attached to each
subsequent failure entry as its `type` field.

Returns a result table with fields:

- **`count`** (`integer`) — number of failure lines found.
- **`failures`** (`table`) — array of failure entries, each containing:
  - **`line`** (`integer`) — 1-based line number.
  - **`message`** (`string`) — trimmed line text.
  - **`type`** (`string`, optional) — nearest preceding `(...)` token.
- **`error`** (`string`, optional) — present if the file could not be read.

**Parameters**

- `path` `string`: Path to the file to scan.

**Returns**

- `table`: Result table `{ count, failures [, error] }`.

### `file_context(path, target[, before[, after]])`

Return surrounding lines of context around a target line number.

Reads `path` and returns a window of lines centred on `target`.
The window spans `[target - before, target + after]`, clamped to
the actual file boundaries.

Each entry in the returned array is a table with fields:

- **`n`** (`integer`) — 1-based line number.
- **`text`** (`string`) — line content (trailing newline stripped).

Returns an empty array if the file cannot be read.

**Parameters**

- `path` `string`: Path to the file.
- `target` `integer`: 1-based line number to centre the window on.
- `before` `integer`: Lines to include before `target` (default: 3).
- `after` `integer`: Lines to include after `target` (default: 3).

**Returns**

- `table`: Array of `{ n = integer, text = string }` entries.


[← API Reference](API-Reference)
