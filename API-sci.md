# sci

IupScintilla for the host: opens the control and reaches the Scintilla
messages IUP has no attribute for.

`require("sci")` registers the Scintilla control class and its Lua binding
(`iup.scintilla`) the first time it runs, so a session that never shows code
never creates the window class. The module it returns sends raw Scintilla
messages, which core.ui.CodeView needs for the handful of things IUP's
attributes do not cover: the drawing technology, the scrollbars, point and
position conversions, and indicator hover.

Built only with LUNAR_SCINTILLA (see cmake/IupScintilla.cmake).

### `send(ih, message[, wparam=0[, lparam=0]])`

Send a message whose arguments are numbers.

**Parameters**

- `ih`: the `iup.scintilla` handle (it must be mapped)
- `message` `integer`: a `SCI_*` message number
- `wparam` `integer`
- `lparam` `integer`

**Returns**

- `integer`: the message's result

### `sends(ih, message, wparam, text)`

Send a message whose lparam is a string (a font name, a word list).

**Parameters**

- `ih`
- `message` `integer`
- `wparam` `integer`
- `text` `string`

**Returns**

- `integer`


[← API Reference](API-Reference)
