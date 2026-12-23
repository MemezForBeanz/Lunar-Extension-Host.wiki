# core.ui.CommandPalette

The command bar's popup: a field and a filtered list, opened above the bottom toolbar.

Opened by Ctrl+P or by clicking that field. What it lists comes
from `core.classes.CommandRegistry`; this module is only the window and the keys.

It is a borderless child dialog rather than a modal. A modal would dim the app and
block it for something the user dismisses within a second; this one closes itself
the moment focus leaves it, the way a code editor's palette does.

### `core.ui.commandpalette:new(opts)`

Create the palette.

The window is built on first use.

**Parameters**

- `opts` `table`
  - `opts.iup` `userdata`
  - `opts.registry` `table`: a `core.classes.CommandRegistry`
  - `opts.parent` `userdata`: the main dialog
  - `opts.anchor` `function`: `fn() -> x, y, w`: screen position and width of the bar
  - `opts.notify_tree_change` `function`: themes a new widget tree
  - `opts.on_error` `function`: `fn(message)`: a command failed
  - `opts.round` `function`: `fn(dialog)`: rounds the window's corners
  - `opts.muted` `function`: `fn() -> color`: the colour of group headings

### `core.ui.commandpalette:isOpen()`

Is the palette showing?

### `core.ui.commandpalette:toggle([text])`

Open the palette, or close it if it is already open.

**Parameters**

- `text` `string`: starting text

### `core.ui.commandpalette:open([text[, choices]])`

Open the palette.

**Parameters**

- `text` `string`: starting text
- `choices` `table`: show this list in place of commands:
  `{ items = { item, ... }, placeholder = string, hint = string, grouped = boolean }`

### `core.ui.commandpalette:close()`

Close the palette and hand focus back to the main window.


[← API Reference](API-Reference)
