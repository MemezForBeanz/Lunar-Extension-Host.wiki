# core.lsp.Uri

`file:` URIs and file paths, both ways.

Servers disagree about how a Windows path is spelled (`file:///C:/x`,
`file:///c%3A/x`), so anything that compares two URIs goes through `key`.

### `fromPath(path[, windows])`

A `file:` URI for an absolute path.

**Parameters**

- `path` `string`
- `windows` `boolean`: treat `path` as a Windows path (default: this platform)

**Returns**

- `string`

### `toPath(uri[, windows])`

The path a `file:` URI names, or nil when it is not a file URI.

**Parameters**

- `uri` `string`
- `windows` `boolean`: produce a Windows path (default: this platform)

**Returns**

- `string|nil`

### `key(uri[, windows])`

A value equal for every spelling of the same file.

**Parameters**

- `uri` `string`
- `windows` `boolean`: path rules to use; defaults to the running platform's

**Returns**

- `string`

### `basename(uri)`

The last path segment, for display.

**Parameters**

- `uri`


[← API Reference](API-Reference)
