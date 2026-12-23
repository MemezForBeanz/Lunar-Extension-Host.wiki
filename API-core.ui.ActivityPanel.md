# core.ui.ActivityPanel

The Activity popover: what is running, what just ended, and a way back to it.

It opens over the left end of the status bar and wears the command palette's look:
the same roles, read from the active theme at paint time, and the same habit of
closing the moment focus leaves it. What it lists comes from `core.classes.Activity`.

This module also keeps the status bar's activity slot up to date, because the two
show one store and share one timer. That timer runs only while something would
change without the store saying so, so an idle app pays nothing.

### Rows

`ActivityPanel.rows` turns entries into plain tables whose fields are the ones
`core.ui.RowList` takes: `title`, `secondary`, `column1` and `action`. Everything
that draws them is the section marked "Row drawing". To move to `RowList`, build one
in `_build`, give it those tables from `_refreshRows`, and delete that section.
Until then a single canvas draws them, because a row built from flat widgets costs
several windows and has no way to host per-row actions in a flat list.

### `core.ui.activitypanel:rows(store[, opts])`

Turn the store's entries into rows, newest first.

**Parameters**

- `store` `table`: a `core.classes.Activity`
- `opts` `table`
  - `opts.now` `number`
  - `opts.can_show` `function`: `fn(item) -> boolean`: its tab can be revealed

**Returns**

- `{table,...}`: `{ id, state, title, secondary, column1, progress, actions,
  action }`; `action` is the one to lead with, `actions` everything on offer

### `core.ui.activitypanel:hint([row])`

The hint line for a row: only the keys that do something on it.

**Parameters**

- `row` `table`

**Returns**

- `string`

### `core.ui.activitypanel:commandItems(store, query, opts)`

What the `activity ` prefix lists in the palette.

**Parameters**

- `store` `table`
- `query` `string`
- `opts` `table`
  - `opts.score` `function`: `fn(query, text) -> number|nil`
  - `opts.open` `function`: opens the panel
  - `opts.show` `function`: `fn(item) -> boolean`: reveals the entry's tab
  - `opts.can_show` `function`: `fn(item) -> boolean`

**Returns**

- `{table,...}`: palette items

### `core.ui.activitypanel:new(opts)`

Create the panel.

The window is built on first use.

**Parameters**

- `opts` `table`
  - `opts.iup` `userdata`
  - `opts.store` `table`: a `core.classes.Activity`
  - `opts.status_bar` `table`: a `core.ui.StatusBar`
  - `opts.parent` `userdata`: the main dialog
  - `opts.anchor` `function`: `fn() -> x, y`: the screen point to sit above
  - `opts.role` `function`: `fn(name) -> rule`: a role of the active theme
  - `opts.icon_dir` `string`: assets/Icons
  - `opts.show` `function`: `fn(item) -> boolean`: reveal the entry's tab
  - `opts.can_show` `function`: `fn(item) -> boolean`
  - `opts.notify_tree_change` `function`: themes a new widget tree
  - `opts.round` `function`: `fn(dialog)`: rounds the window's corners

### `core.ui.activitypanel:isOpen()`

Is the panel showing?

### `core.ui.activitypanel:open()`

Open the panel.

Opening it counts as seeing what failed.

### `core.ui.activitypanel:close()`

Close the panel and hand focus back to the main window.

### `core.ui.activitypanel:toggle()`

Open the panel, or close it if it is open.


[← API Reference](API-Reference)
