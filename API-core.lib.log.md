# core.lib.log

Central application logging built on LuaLogging.

Uses `date` for ISO-8601 timestamps and `serpent` for readable
table/argument formatting.

Logging across the host and plugins is level-filtered and namespaced.
A single call fans out to a console sink (stderr) and, optionally, a
size-rotated log file. Messages accept mixed arguments; any table
argument is pretty-printed with serpent.

**Defensive loading**: LuaLogging, `date`, and `serpent` are embedded
in the shipped exe and available in the dev tree, but ad-hoc scripts
may run without them. Every dependency is loaded with `pcall`; if
LuaLogging is missing the loggers fall back to writing formatted
lines to stderr so logging never hard-fails.

### `available()`

`true` when LuaLogging is present and real sinks are active.

### `now_iso()`

Return the current local time as an ISO-8601 string.

Falls back to `os.date` when the `date` library is unavailable.

### `stringify(...)`

Serialize one or more values to a single space-joined string.

Table arguments are rendered compactly with serpent (no code, no comment
markers). All other values are converted with `tostring`.

**Parameters**

- `...`: any values to serialize; table arguments are serpent-formatted.

### `configure([opts])`

(Re-)build the shared log sinks.

Can be called multiple times; each call tears down existing sinks before
constructing new ones. Calling `get` before `configure` is safe -- sinks
are created on first use with default options.

Timestamp, level, and namespace are rendered by this module, so the sinks
use a bare `"%message"` pattern to avoid double-stamping.

**Parameters**

- `opts` `table`: configuration table.
  - `opts.level` `string`: minimum level: `"DEBUG"`, `"INFO"`, `"WARN"`, `"ERROR"`, or `"FATAL"`.
  - `opts.file` `string`: path for a size-rotated file sink; omit to disable file logging.
  - `opts.max_file_size` `number`: bytes before the file sink rotates (default 512 KiB).
  - `opts.max_backup` `number`: number of rotated backup files to retain.
  - `opts.console` `boolean`: set `false` to suppress the stderr sink.

**Returns**

- `table`: the `core.lib.log` module (for chaining).

### `setLevel(level)`

Adjust the minimum log level on all existing sinks.

Has no effect when LuaLogging is unavailable.

**Parameters**

- `level` `string`: new minimum level: `"DEBUG"`, `"INFO"`, `"WARN"`, `"ERROR"`, or `"FATAL"`.

### `Logger:debug(...)`

Log a message at DEBUG level.

**Parameters**

- `...`: values to log; table arguments are serpent-formatted.

### `Logger:info(...)`

Log a message at INFO level.

**Parameters**

- `...`: values to log; table arguments are serpent-formatted.

### `Logger:warn(...)`

Log a message at WARN level.

**Parameters**

- `...`: values to log; table arguments are serpent-formatted.

### `Logger:error(...)`

Log a message at ERROR level.

**Parameters**

- `...`: values to log; table arguments are serpent-formatted.

### `Logger:dump(label, value)`

Emit a DEBUG-level multi-line dump of a value via serpent.

Handy for inspecting decoded records, settings, or middleclass instances.

**Parameters**

- `label` `string`: label prefix printed before the dump body.
- `value`: the value to dump; any Lua type is accepted.

### `logger:get([name="app"])`

Get a namespaced Logger instance.

Names appear in each log line as `[name]`.
If `configure` has not been called yet, defaults are applied on first use.

**Parameters**

- `name` `string`: logger namespace identifier.

**Returns**

- `Logger`: the namespaced logger.


[← API Reference](API-Reference)
