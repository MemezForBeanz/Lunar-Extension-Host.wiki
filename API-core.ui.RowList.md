# core.ui.RowList

Thin Lua API for the native virtual row canvas and joined option control.

The C controls draw visible rows only. A virtual provider is called as
value(row_number, field_name), where field_name is TITLE, SECONDARY, IMAGE,
COLUMN1..6, ACTIONTEXT or PROGRESS (0 to 100, a line along the bottom of the row).
A row of `rows` can also have `badges`, a list of short words drawn in an outline before
its second line; `RowList.BADGES` says whether the host has them.
Row numbers are 1 based; VALUEPOS is 0 based.

`whole_rows` leaves out the row a longer list would cut at the bottom of its pane.

`row_height` is free, 20 to 400; from 44 up a row has a second line. `image_size` is "16"
or "WxH". `bits(row, w, h)` gives art rows raw pixels instead of a named image, as in
`core.ui.CellGrid`, and reserves the art slot on every row, so a missing image draws a tile
and titles stay in line.

`header` adds a band that stays put when rows scroll: `{ title = "Name", columns = { "Year",
"Size" }, sorted = { column = 0, descending = false } }`. A click calls
`on_sort(column, descending)`, column 0 being the title, and turns the arrow; re-sort the
rows there. Columns draw right to left from the last one with a width.

### `new(iup[, opts])`

Create a row canvas.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `rows` or `value` and `count`, `row_height`, `whole_rows`, `image_size`, `bits`,
`header`, `empty_title`, `empty_hint`, `column_widths`, `column_align` (`{ [3] = "LEFT" }` for
text columns; numbers stay right aligned), `role`, and the `on_*` callbacks

**Returns**

- `table`: `widget`, `setRows`, `setProvider`, `setEmpty`, `select`, `selected`, `setSort`

### `api:setState(pos, state, progress)`

Change only a row's status glyph; unchanged rows retain their cached frame.

**Parameters**

- `pos`
- `state`
- `progress`

### `api:setSort(column, descending)`

Show a sort without a click.

A nil column clears the arrow.

**Parameters**

- `column`
- `descending`

### `segmented(iup[, opts])`

Create a joined option control of two to five labels.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `labels`, `value_pos`, `on_change`, `role`

**Returns**

- the IUP handle


[← API Reference](API-Reference)
