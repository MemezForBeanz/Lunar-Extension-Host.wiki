# core.ui.CodeBinder

Connects one `core.ui.CodeView` to the language server for its file.

The view knows nothing about servers and the client knows nothing about
widgets; this is the thin piece between them. It opens the document with the
right client, forwards edits, draws the server's diagnostics on the view, and
turns three gestures into requests:

  * resting the pointer on text asks for hover and shows the card;
  * typing (in an editable view) asks for completion and shows the list;
  * F12 or Ctrl+click asks for the definition and hands the answer to `navigate`.

Each feature is offered only when the server says it has it. With no server
for the file, or none found on the computer, the binder says so through
`on_status` and the view stays a plain code view.

### `core.ui.codebinder.MAX_BYTES()`

Files larger than this are shown without language features: the whole text
goes to the server on every edit.

### `core.ui.codebinder:attach(opts)`

Attach a view to its file's server.

**Parameters**

- `opts` `table`
  - `opts.iup` `userdata`
  - `opts.view` `core.ui.CodeView`
  - `opts.path` `string`: the file's absolute path
  - `opts.registry` `core.lsp.Registry`
  - `opts.diagnostics` `core.lsp.Diagnostics`
  - `opts.popup` `core.ui.CodePopup`: shared by every view in the window
  - `opts.navigate` `function`: `fn(locations)`: go to a definition. Each
  location is `{ uri, path, line, character, end_line, end_character, encoding }`
  - `opts.on_status` `function`: `fn(state, message)`: the server's state
  in words, for the page to show
  - `opts.on_key` `function`: `fn(key) -> handled`: keys the binder did not use

### `core.ui.codebinder:complete([trigger])`

Ask the server for completions at the caret.

**Parameters**

- `trigger` `string`: the character that prompted it

### `core.ui.codebinder:definition(line, column)`

Go to the definition of what is at a place (default: the caret).

**Parameters**

- `line`
- `column`

### `core.ui.codebinder:onChange(fn)`

`fn(text)` after each edit, once the server has been told.

**Parameters**

- `fn`

### `core.ui.codebinder:client()`

The server client behind the view, or nil.

### `core.ui.codebinder:uri()`

The file's URI.

### `core.ui.codebinder:saved()`

Tell the server the file was saved.

### `core.ui.codebinder:byteColumn(line_text, character, encoding)`

Convert a protocol `character` on a line of text to a byte column.

**Parameters**

- `line_text`
- `character`
- `encoding`

### `core.ui.codebinder:semanticSnapshot(opts)`

Colour a printed snapshot using an already running server, without starting one.

Borrow an editor's document only when its text agrees; never change it for a print.

**Parameters**

- `opts`

### `core.ui.codebinder:detach()`

Close the document with the server and stop listening.

The view is left alone.


[← API Reference](API-Reference)
