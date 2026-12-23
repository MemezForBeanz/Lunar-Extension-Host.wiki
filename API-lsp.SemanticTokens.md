# lsp.SemanticTokens

Decode relative LSP tokens without widgets or a running server.

### `decode(data, legend, text, encoding)`

`data` contains five integers per token; deltas on a new line reset the column.

**Parameters**

- `data`
- `legend`
- `text`
- `encoding`

### `applyDelta(previous, edits)`

Apply a `semanticTokens/full/delta` edit list to a previous integer array.

**Parameters**

- `previous`
- `edits`


[← API Reference](API-Reference)
