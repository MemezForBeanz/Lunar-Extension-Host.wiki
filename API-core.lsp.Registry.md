# core.lsp.Registry

The language servers extensions have contributed, and the running client
for each (server, workspace folder) pair.

A contribution says which files it serves and how to start its server; it
starts nothing. The first file opened for it resolves the command, finds the
workspace folder and starts a `core.lsp.Client`; files from another project
get a second client for that project's folder.

Contributions belong to an owner (the extension). `removeOwned` ends that
owner's servers and withdraws their diagnostics, which is what makes
unloading an extension stop its language server.

### `core.lsp.registry:new(opts)`

**Parameters**

- `opts` `table`
  - `opts.spawn` `function`: `fn{ argv, cwd, env, stdin = true } -> process | nil, err`
  - `opts.diagnostics` `core.lsp.Diagnostics`: where published diagnostics go
  - `opts.clock` `function`: seconds
  - `opts.exists` `function`: `fn(path) -> boolean`, for finding root markers
  - `opts.list` `function`: `fn(dir) -> { name, ... }`, for `*.ext` root markers
  - `opts.log` `function`: `fn(level, message)`
  - `opts.on_change` `function`: `fn(server_id)`: a server's state changed,
  or the set of servers did
  - `opts.on_active` `function`: called when a client starts needing `pump`

### `core.lsp.registry:register(spec, owner)`

Register a server.

**Parameters**

- `spec` `table`
  - `spec.id` `string`: unique; lowercase letters, digits, `.`, `_`, `-`
  - `spec.name` `string`: display name (default: the id)
  - `spec.languages` `{string,...}`: protocol language ids; the first is the default
  - `spec.extensions` `{string,...}`: file extensions with the dot, e.g. `".lua"`
  - `spec.filenames` `{string,...}`: whole file names, e.g. `"Makefile"`
  - `spec.language_ids` `table`: extension → language id, where it is not
  the default (`{ [".h"] = "c", [".cpp"] = "cpp" }`)
  - `spec.root_markers` `{string,...}`: files or folders that mark a
  project root, nearest first match walking up from the file. `"*.sln"` matches
  any file with that extension
  - `spec.command` `function|table`: `fn(root) -> { argv, cwd, env } | nil, reason`,
  or a fixed `{ argv = {...} }`
  - `spec.settings` `table`: the server's configuration
  - `spec.init_options` `table`: `initializationOptions`
- `owner`: the extension registering it

**Returns**

- `table`: the stored entry
- `nil`
- `string`: why it was refused

### `core.lsp.registry:removeOwned(owner)`

Withdraw everything an owner registered: its servers end, their diagnostics go.

**Parameters**

- `owner`

**Returns**

- `number`: how many servers were removed

### `core.lsp.registry:servers()`

The registered servers, in registration order.

### `core.lsp.registry:get(id)`

A server by id.

**Parameters**

- `id`

### `core.lsp.registry:serverFor(path)`

Which server serves a file, by name.

The first registered wins.

**Parameters**

- `path` `string`

**Returns**

- `table|nil`: the entry
- `string|nil`: the protocol language id for this file

### `core.lsp.registry:rootFor(entry, path)`

The workspace folder for a file: the nearest folder above it holding one of
the server's root markers, or the file's own folder when there is none.

**Parameters**

- `entry`
- `path`

### `core.lsp.registry:clientFor(path)`

The client for a file, created (not started) on first use.

**Parameters**

- `path` `string`: an absolute file path

**Returns**

- `core.lsp.Client`
- `table`: the server entry
- `string`: the file's language id
- `nil`: no server serves this file

### `core.lsp.registry:runningClientFor(path)`

Every client that exists, running or not.

**Parameters**

- `path`

### `core.lsp.registry:status(id)`

What a server is doing, for the UI.

A server with several clients reports
the most alive of them.

**Parameters**

- `id`

**Returns**

- `string`: `"idle"` (never started), or a `core.lsp.Client` state
- `string|nil`: detail: why it failed or is unavailable

### `core.lsp.registry:probe(id, root)`

Try a server's command now, without starting anything: is there a server to run?

**Parameters**

- `id`
- `root`

**Returns**

- `table`: the command
- `nil`
- `string`: why not, in a sentence the UI can show

### `core.lsp.registry:pump()`

Move every client forward.

Call it from one timer.

**Returns**

- `boolean`: true while any client still needs pumping

### `core.lsp.registry:isActive()`

Is any client waiting on `pump`?

### `core.lsp.registry:stopAll()`

End every server now (application exit).

### `core.lsp.registry:uri(path)`

The `file:` URI for a path.

A convenience so callers need only this module.

**Parameters**

- `path`


[← API Reference](API-Reference)
