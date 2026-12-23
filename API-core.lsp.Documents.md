# core.lsp.Documents

The documents a language server has open: `didOpen`, debounced `didChange`,
`didClose`, versions, and the mapping between an editor's byte columns and the
protocol's positions.

The editor (Scintilla) counts columns in UTF-8 bytes. The protocol counts in
UTF-16 code units unless the server agreed to `utf-8`, so every position that
crosses the boundary is converted here, against the text the server has.

Changes are sent whole (a `contentChanges` entry without a range), which every
server accepts whichever sync kind it advertises. Typing is debounced: `change`
only records the text, and `tick` sends it once the document has been quiet.

### `core.lsp.documents.DEBOUNCE()`

Seconds a document must be quiet before its change is sent.

### `core.lsp.documents:byteToCharacter(line, bytes, encoding)`

UTF-16 code units in the first `bytes` bytes of a UTF-8 string.

Bytes that are not valid UTF-8 count one unit each, so a position is always
produced.

**Parameters**

- `line`
- `bytes`
- `encoding`

### `core.lsp.documents:characterToByte(line, character, encoding)`

The byte offset in a UTF-8 line of protocol character `character`.

A character past the end of the line maps to the end of the line, as the
protocol says it should.

**Parameters**

- `line`
- `character`
- `encoding`

### `core.lsp.documents:new(opts)`

**Parameters**

- `opts` `table`
  - `opts.notify` `function`: `fn(method, params)`: send a notification
  - `opts.clock` `function`: seconds
  - `opts.debounce` `number`: seconds (default `Documents.DEBOUNCE`)

### `core.lsp.documents:setEncoding(encoding)`

The position encoding agreed with the server (`utf-16` or `utf-8`).

**Parameters**

- `encoding`

### `core.lsp.documents:count()`

How many documents are open.

### `core.lsp.documents:get(uri)`

The open document for a URI, or nil.

**Parameters**

- `uri`

### `core.lsp.documents:all()`

Every open document, in no particular order.

### `core.lsp.documents:open(uri, language_id, text)`

Open a document (or replace the text of one already open).

**Parameters**

- `uri` `string`
- `language_id` `string`: the protocol's language id, e.g. `"lua"`
- `text` `string`

**Returns**

- `table`: the document

### `core.lsp.documents:change(uri, text)`

Record new text.

It is sent once the document has been quiet for the
debounce interval (see `tick`), or at once by `flush`.

**Parameters**

- `uri`
- `text`

### `core.lsp.documents:flush(uri)`

Send pending changes now: one document's, or every document's.

Call it
before a request whose answer depends on the text (hover, completion).

**Parameters**

- `uri`

### `core.lsp.documents:tick()`

Send the changes whose quiet period has passed.

### `core.lsp.documents:close(uri)`

Close a document.

**Parameters**

- `uri`

### `core.lsp.documents:setLive(live)`

Say whether an initialized server is listening.

Going live opens every
document again with its current text, which is what a restarted server needs.

**Parameters**

- `live`

### `core.lsp.documents:lineOf(doc, line)`

One line of a document's text, without its line ending.

**Parameters**

- `doc` `table`
- `line` `number`: zero-based

**Returns**

- `string`: `""` past the end

### `core.lsp.documents:toPosition(uri, line, byte_column)`

A protocol position for a zero-based line and a byte column in it.

**Parameters**

- `uri`
- `line`
- `byte_column`

**Returns**

- `table`: `{ line, character }`

### `core.lsp.documents:fromPosition(uri, position)`

The zero-based line and byte column a protocol position names.

**Parameters**

- `uri`
- `position`

**Returns**

- `number`: line
- `number`: byte column


[← API Reference](API-Reference)
