# core.ui.ReorderableList

Multi-select IUP list with mouse drag-to-reorder, per-row colouring, and an optional right-click menu.

Backed by a single native IUP (flat)list; any number of items is supported efficiently.
A horizontal insertion-line indicator shows the drop position during a drag.

For any extension that needs an ordered, reorderable, selectable list.

**Construction options** (`ReorderableList:new(iup, opts)`):

* `opts.format` `function(entry) -> string` *(required)* — row display text.
* `opts.color` `function(entry) -> "r g b"|nil` — per-row foreground color.
* `opts.image` `function(entry) -> string|nil` — per-row IUP image handle name.
* `opts.reorderable` `boolean` (default `true`) — enable drag-to-reorder.
* `opts.on_reorder` `function(from, to)` — called after a drag move completes.
* `opts.menu` `ContextMenu|items-spec` — optional right-click context menu.
* `opts.on_context` `function(pos)` — called before the context menu pops.
* `opts.on_activate` `function(exclusive)` — user interacted with the list (focus hint);
  `exclusive` is `true` for a plain (non Ctrl/Shift) click.
* `opts.tooltip` `function(entry) -> string|nil` — hover tooltip per row.
* `opts.role` `string` — `BQROLE` tag for focus routing.
* `opts.visiblelines` `string|number` (default `"8"`) — visible row count.
* `opts.font` `string` (default `"Segoe UI, 11"`) — list font.
* `opts.flat` `boolean` — use `iup.flatlist` instead of `iup.list`.
* `opts.indicator` `string` — drop-line display text.
* `opts.outer_scroll` `boolean` — wrap in a `flatscrollbox` for external scroll.
* `opts.border` `boolean` (default `true`) — render the native etched border.
* `opts.motion` `core.classes.MotionDirector|nil` — optional director for staggered entrance
  animation when entries are loaded via `setEntries`. Omit for instant behaviour.

### `core.ui.reorderablelist:initialize(iup, opts)`

Create a new ReorderableList.

**Parameters**

- `iup` `userdata`: The IUP library reference.
- `opts` `table`: Construction options (see module description).

**Returns**

- `ReorderableList`: New instance.

### `core.ui.reorderablelist:widget()`

Return the IUP widget handle to add to a layout.

**Returns**

- `userdata`: IUP list (or flatscrollbox wrapper when `opts.outer_scroll` was set).

### `core.ui.reorderablelist:entries()`

Return a live reference to the backing entry array.

**Returns**

- `table`: The array; modifications are reflected immediately on the next `refresh()`.

### `core.ui.reorderablelist:setEntries(t)`

Replace the backing entry array and redraw all rows.

When a director was supplied at construction, the list widget enters with a
height-grow animation so the population reads as a content arrival rather
than a hard swap. `refresh()` itself is not animated — only `setEntries`
triggers the entrance, because a reorder or in-place update should not
replay the cascade.

**Parameters**

- `t` `table`: New array of entry objects.

### `core.ui.reorderablelist:append(entry)`

Append a single entry to the end of the list and refresh.

**Parameters**

- `entry`: An entry object accepted by the `opts.format` function.

### `core.ui.reorderablelist:count()`

Return the number of entries in the list.

**Returns**

- `number`: Entry count.

### `core.ui.reorderablelist:refresh()`

Rebuild all rows from the current entry array.

Clears and repopulates the IUP list; reapplies per-row colors and images.

### `core.ui.reorderablelist:refreshItem(i)`

Refresh a single row's text and color in place.

More efficient than a full `refresh()` when only one entry has changed.

**Parameters**

- `i` `number`: 1-based row index.

### `core.ui.reorderablelist:updateImages([pred])`

Re-evaluate and re-apply the per-row image for rows matching a predicate.

Cheap enough for a timer-driven animation (e.g. a spinner on the active row)
without rebuilding the whole list.

**Parameters**

- `pred` `function`: `pred(entry) -> bool`; `nil` updates all rows.

### `core.ui.reorderablelist:getSelection()`

Return the 1-based positions of all selected rows.

**Returns**

- `table`: Array of selected row indices, e.g. `{1, 3}`.

### `core.ui.reorderablelist:setSelection(positions)`

Set the selection to the given 1-based row positions.

All other rows are deselected.

**Parameters**

- `positions` `table`: Array of 1-based row indices to select.

### `core.ui.reorderablelist:selectAll()`

Select all rows.

### `core.ui.reorderablelist:clearSelection()`

Deselect all rows.

### `core.ui.reorderablelist:hasFocus()`

Return whether this list currently owns keyboard focus.

Matched by the `BQROLE` attribute set during construction, so two lists that
share a tab are disambiguated correctly.

**Returns**

- `boolean`: `true` when this list has focus.

### `core.ui.reorderablelist:setReorderEnabled(enabled)`

Enable or disable drag-to-reorder temporarily.

Useful while a build is running and the queue should be locked.

**Parameters**

- `enabled` `boolean`: `true` to allow reordering, `false` to block it.


[← API Reference](API-Reference)
