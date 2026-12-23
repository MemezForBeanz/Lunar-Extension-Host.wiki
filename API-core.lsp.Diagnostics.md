# core.lsp.Diagnostics

Every diagnostic the language servers have published, keyed by file.

One store for the whole app: the code view draws a file's entries, the
Problems tab lists all of them, and the status bar shows the counts. A server
replaces its own entries for a file each time it publishes, so entries are
kept per (file, server) and two servers reporting on one file do not erase
each other.

Positions are stored as the server sent them (protocol line and character);
the code view converts them against the open document when it draws.

### `core.lsp.diagnostics.SEVERITY(error, warning, info, hint)`

Severity names, by protocol number.

A diagnostic without one is an error.

**Parameters**

- `error`
- `warning`
- `info`
- `hint`

### `core.lsp.diagnostics:set(uri, server_id, list)`

Replace one server's diagnostics for a file.

**Parameters**

- `uri` `string`
- `server_id` `string`
- `list` `table`: the `diagnostics` array of `textDocument/publishDiagnostics`

### `core.lsp.diagnostics:clearServer(server_id)`

Drop everything one server reported (it stopped, or its extension unloaded).

**Parameters**

- `server_id`

### `core.lsp.diagnostics:forUri(uri)`

A file's diagnostics, in document order.

**Parameters**

- `uri`

**Returns**

- `{table,...}`

### `core.lsp.diagnostics:counts()`

How many there are of each severity.

**Returns**

- `table`: `{ error, warning, info, hint, total, files }`

### `core.lsp.diagnostics:list()`

Everything, for the Problems list: errors first, then by file and position.

**Returns**

- `{table,...}`

### `core.lsp.diagnostics:onChange(fn)`

Be told when a file's diagnostics change.

`fn(uri)`.

**Parameters**

- `fn`

**Returns**

- `function`: call it to stop listening

### `core.lsp.diagnostics:summary(counts)`

One line describing the counts, for a status element or a tooltip.

**Parameters**

- `counts`

**Returns**

- `string`: e.g. `"2 errors, 1 warning"`, or `"No problems"`


[← API Reference](API-Reference)
