# core.lsp.Json

JSON for the language-server client.

Decoding is `cjson`. Encoding is done here because the protocol needs two
things the vendored `cjson` cannot say: an **empty array** (an empty Lua table
encodes as `{}`, and a server reading `"workspaceFolders": {}` is right to
complain) and a guarantee that an integer never leaves as `1e+15` or `3.0`.

### `null()`

JSON `null`.

The same value `decode` produces for a `null`.

### `array([list])`

Mark a table as a JSON array, so it encodes as `[]` even when empty.

**Parameters**

- `list` `table`

**Returns**

- `table`: the same table

### `isNull(value)`

Is `value` JSON null (or absent)?

**Parameters**

- `value`

### `encode(value)`

Encode a Lua value.

**Parameters**

- `value`

**Returns**

- string
- nil
- string why it could not be encoded

### `decode(text)`

Decode JSON text.

`null` becomes `Json.null`.

**Parameters**

- `text`

**Returns**

- the value
- nil
- string why it is not valid JSON


[← API Reference](API-Reference)
