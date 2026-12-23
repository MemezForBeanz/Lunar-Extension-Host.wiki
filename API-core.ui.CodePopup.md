# core.ui.CodePopup

The two small windows a code view raises: the hover card and the completion list.

Both are borderless child dialogs that never take the keyboard (the editor
keeps it, so typing carries on), and both are drawn here, line by line, with
colours read from the active theme each time they paint. Scintilla's own
calltip and autocomplete list are native windows no theme reaches.

A language server answers hover in Markdown. It is reduced to what can be
drawn safely: fenced code keeps its monospaced face, everything else becomes
plain wrapped text with the markup removed. Nothing in it is ever executed,
followed or loaded.

### `core.ui.codepopup.HOVER_COLUMNS()`

Widest a hover card's text may be, in characters, and how many lines it shows.

### `core.ui.codepopup.ROWS()`

Completion: rows shown at once, row height and width in pixels.

### `core.ui.codepopup.KINDS(text, method, function, constructor, field, variable, class, interface, module, property, unit, value, enum, keyword, snippet, color, file, reference, folder, enum member, constant, struct, event, operator, type)`

What the protocol calls each completion kind, shortened for the list.

**Parameters**

- `text`
- `method`
- `function`
- `constructor`
- `field`
- `variable`
- `class`
- `interface`
- `module`
- `property`
- `unit`
- `value`
- `enum`
- `keyword`
- `snippet`
- `color`
- `file`
- `reference`
- `folder`
- `enum member`
- `constant`
- `struct`
- `event`
- `operator`
- `type`

### `core.ui.codepopup:wrap(text, columns)`

Break text into lines no wider than `columns`, at spaces where it can.

**Parameters**

- `text`
- `columns`

**Returns**

- `{string,...}`

### `core.ui.codepopup:blocks(contents)`

Turn a server's hover `contents` into drawable blocks.

Accepts every shape the protocol allows: `MarkupContent`, a `MarkedString`
(a string or `{ language, value }`), or an array of those.

**Parameters**

- `contents`

**Returns**

- `{table,...}`: `{ text, code = boolean }`

### `core.ui.codepopup:lines(blocks, columns, max_lines)`

Lay blocks out as lines, wrapped and capped.

**Parameters**

- `blocks`
- `columns`
- `max_lines`

**Returns**

- `{table,...}`: `{ text, code, kind }`; `kind` is a diagnostic severity
  name on the lines that came from one, and `"rule"` between sections

### `core.ui.codepopup:filter(items, typed)`

Filter and order completion items for what has been typed.

A prefix match (ignoring case) ranks above a match of the letters in order;
within each, the server's own order (`sortText`) is kept.

**Parameters**

- `items` `{table,...}`: protocol completion items
- `typed` `string`: the word before the caret

**Returns**

- `{table,...}`

### `core.ui.codepopup:insertion(item)`

The text an accepted completion item inserts.

**Parameters**

- `item`

### `core.ui.codepopup:colors(palette)`

The popup's colours, from a theme palette.

**Parameters**

- `palette`

### `core.ui.codepopup:new(opts)`

**Parameters**

- `opts` `table`
  - `opts.iup` `userdata`
  - `opts.parent` `userdata`: the dialog the popup belongs to
  - `opts.round` `function`: `fn(dialog)`: round the window's corners

### `core.ui.codepopup:isOpen(mode)`

Is the popup showing?

@tparam[opt] string mode `"hover"` or `"list"` to ask for one

**Parameters**

- `mode`

### `core.ui.codepopup:showHover(point, blocks)`

Show a hover card.

**Parameters**

- `point` `table`: `{ x, y, line_height }` in screen pixels (`CodeView:pointOf`)
- `blocks` `{table,...}`: `{ text, code, kind }` (`CodePopup.blocks`, with a
  severity name in `kind` for a diagnostic)

**Returns**

- `boolean`: false when there was nothing to show

### `core.ui.codepopup:showList(point, items, on_accept)`

Show the completion list.

**Parameters**

- `point` `table`: where the word being completed starts
- `items` `{table,...}`: already filtered (`CodePopup.filter`)
- `on_accept` `function`: `fn(item)` for a click on a row

**Returns**

- `boolean`: false when the list is empty

### `core.ui.codepopup:move(delta)`

Move the selection in the list by a number of rows.

**Parameters**

- `delta`

### `core.ui.codepopup:selected()`

The selected completion item, or nil.

### `core.ui.codepopup:hide(mode)`

Hide the popup.

With a mode, only when it is showing that.

**Parameters**

- `mode`


[← API Reference](API-Reference)
