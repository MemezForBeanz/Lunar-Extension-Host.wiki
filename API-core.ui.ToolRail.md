# core.ui.ToolRail

The left toolbar: an independent view of root tabs, never a group's child strip.

### `core.ui.toolrail:statusOf(items, tab)`

What a row should say about its tab's background work.

Running wins: it's still going,
and a failure that hasn't been seen waits for it.

**Parameters**

- `items` `table`: `core.classes.Activity:list()`
- `tab`: the tab's id

**Returns**

- `string|nil`: `"running"`, `"failed"` or nil

### `core.ui.toolrail:room()`

Px free between the last entry ("+", or the last shortcut) and the collapse chevron at
the foot (0 before the first layout).

### `core.ui.toolrail:connect(opts)`

**Parameters**

- `opts` `table`: `{ groups, order, activity, prompt, shortcuts }`; `shortcuts` is a list
of `{ icon, title, tip, run }` shown under "New group" while the rail has no tabs of its own,
and `on_shortcuts(shown)` is told when they come and go

### `core.ui.toolrail:width()`

The width the rail is drawn at now (between the two while it moves).

### `core.ui.toolrail:setReveal(progress)`

Change occupied width without changing the remembered expand/collapse choice.

**Parameters**

- `progress`

### `core.ui.toolrail:toggle(transient)`

Extend or collapse.

The rail moves between its widths with the shared motion (the
workspace, the sheet and the dock resize with it in the same frames; the background's
crescent follows through `on_width`); without motion it jumps.

**Parameters**

- `transient`


[← API Reference](API-Reference)
