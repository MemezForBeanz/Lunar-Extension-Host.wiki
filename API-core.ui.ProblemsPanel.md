# core.ui.ProblemsPanel

The Problems page: every diagnostic the language servers have published, in
one list, errors first.

Opening a row opens the file at that line.

It reads `core.lsp.Diagnostics` and nothing else, so it shows a problem in a
file that is not open as readily as one in the file in front.

### `core.ui.problemspanel.GLYPHS(error, role)`

The Carbon glyph and colour role for each severity.

**Parameters**

- `error`
- `role`

### `core.ui.problemspanel.SETTLE_MS()`

How long the list waits after a change before it redraws, in ms.

A server
republishes on every keystroke; the list should not flicker with it.

### `core.ui.problemspanel:describe(entry)`

One row's two lines of text.

**Parameters**

- `entry` `table`: a `core.lsp.Diagnostics` entry

**Returns**

- `string`: the message's first line
- `string`: `file:line:column`, then where it came from

### `core.ui.problemspanel:new(opts)`

**Parameters**

- `opts` `table`
  - `opts.iup` `userdata`
  - `opts.diagnostics` `core.lsp.Diagnostics`
  - `opts.on_open` `function`: `fn(entry)`: open the file at the problem
  - `opts.idle_hint` `function`: `fn() -> string`: what to say under
  "No problems" (which servers are running, or that none is)

### `core.ui.problemspanel:widget()`

The page widget.

### `core.ui.problemspanel:schedule()`

Redraw soon.

Called on every diagnostics change.

### `core.ui.problemspanel:refresh()`

Redraw the list from the store now.


[← API Reference](API-Reference)
