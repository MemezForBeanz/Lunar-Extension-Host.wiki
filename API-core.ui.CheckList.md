# core.ui.CheckList

Scrollable multi-select list with per-row textual checkboxes backed by a single `iup.flatlist`.

Because the whole list is one IUP widget (not one widget per row), a list of hundreds of items
is cheap to re-theme and to reload. For drag-to-reorder, see `core.ui.ReorderableList`.

Item text colour is intentionally NOT set per row; every row inherits the list's
themed `FGCOLOR`, so a theme switch recolours all rows by re-theming the single widget.

**Construction options** (`CheckList:new(iup, opts)`):

* `opts.format` `function(item) -> string` *(required)* — row label text.
* `opts.checked_default` `boolean` (default `true`) — initial checkbox state for new items.
* `opts.show_checkboxes` `boolean` (default `true`) — render a textual `[x]`/`[ ]` prefix.
* `opts.show_border` `boolean` (default `true`) — render a themed border.
* `opts.font` `string` (default `"Segoe UI, 11"`) — list font.
* `opts.menu` `ContextMenu|items-spec` — optional right-click context menu.
* `opts.on_check` `function(index, checked)` — called when a checkbox changes.
* `opts.on_activate` `function(exclusive)` — user interacted with this list (focus hint);
  `exclusive` is `true` for a plain (non Ctrl/Shift) selection.
* `opts.on_double` `function(index)` — a row was double-clicked.
* `opts.role` `string` — `BQROLE` tag for focus routing.
* `opts.themerole` `string` (default `"list_bordered"`) — `THEMEROLE` for appearance; defaults to the
  active-queue accent-text/no-fill selection style.
* `opts.motion` `core.classes.MotionDirector|nil` — optional director for staggered entrance
  animation when the list is populated. Omit to keep today's instant behaviour.

### `core.ui.checklist:initialize(iup, opts)`

Create a new CheckList.

**Parameters**

- `iup` `userdata`: The IUP library reference.
- `opts` `table`: Construction options (see module description).

**Returns**

- `CheckList`: New instance.

### `core.ui.checklist:widget()`

Return the IUP flatlist handle to add to a layout.

**Returns**

- `userdata`: IUP flatlist handle.

### `core.ui.checklist:items()`

Return a live reference to the backing item array.

**Returns**

- `table`: The item array last passed to `setItems`.

### `core.ui.checklist:setItems(items)`

Rebuild rows from a new item array.

Resets all checkboxes to `opts.checked_default` and clears the selection.
No widgets are created or destroyed — only the single flatlist is refilled.
When a director was supplied at construction, the list widget enters with a
height-grow animation so the population reads as a cascade rather than a snap.

**Parameters**

- `items` `table`: Array of item objects; each is passed to `opts.format`.

### `core.ui.checklist:getSelection()`

Return the 1-based indices of all selected rows.

**Returns**

- `table`: Array of selected row indices, e.g. `{1, 3}`.

### `core.ui.checklist:setAllSelected(value)`

Select or deselect all rows at once.

**Parameters**

- `value` `boolean`: `true` to select all, `false` to deselect all.

### `core.ui.checklist:setSelected(index, value)`

Set the selected state of a single row without affecting the others.

**Parameters**

- `index` `number`: 1-based row index.
- `value` `boolean`: `true` to select, `false` to deselect.

### `core.ui.checklist:selectOnly(index)`

Select only the given row (all others are deselected) and update the anchor for shift-click.

**Parameters**

- `index` `number`: 1-based row index.

### `core.ui.checklist:invertSelection()`

Invert the current selection (selected rows become unselected and vice versa).

### `core.ui.checklist:isChecked(index)`

Return whether the given row's checkbox is checked.

**Parameters**

- `index` `number`: 1-based row index.

**Returns**

- `boolean`: `true` if checked.

### `core.ui.checklist:setChecked(index, value)`

Set the checkbox state of a single row.

Fires `opts.on_check(index, value)` if the state actually changed.

**Parameters**

- `index` `number`: 1-based row index.
- `value` `boolean`: `true` to check, `false` to uncheck.

### `core.ui.checklist:getChecked()`

Return the checkbox state of every row.

**Returns**

- `table`: Array of booleans, one per row (1-based), e.g. `{true, false, true}`.

### `core.ui.checklist:setSelectionChecked(value)`

Set the checkbox of every currently selected row to `value`.

**Parameters**

- `value` `boolean`: `true` to check, `false` to uncheck.

### `core.ui.checklist:toggleSelectionChecked()`

Toggle the checkboxes of the selection as a group.

If any selected row is checked, all are unchecked; otherwise all are checked.

**Returns**

- `boolean`: `false` if nothing is selected; `true` otherwise.

### `core.ui.checklist:hasFocus()`

Return whether this list currently owns keyboard focus.

**Returns**

- `boolean`: `true` when this list has focus.


[← API Reference](API-Reference)
