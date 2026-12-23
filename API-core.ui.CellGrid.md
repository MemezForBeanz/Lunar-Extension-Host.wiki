# core.ui.CellGrid

Thin Lua API for the native virtual cell grid (a contact sheet, or a horizontal shelf).

The C control queries and paints only the cells in view, so a list of any length costs the
same to scroll. Positions are 1 based. A provider is called as `value(position, field)`
with the field in capitals: TITLE, SECONDARY, BADGE (short text tag on the image), PROGRESS
(0 to 100, a line along the bottom of the image) or STATE ("unplayed" marks the cell,
"offline" mutes its title). A plain item table uses the lowercase names.

```lua
local grid = CellGrid.new(iup, {
    count = #films, value = function(pos, field) ... end,
    cell_width = 150, aspect = "2:3",
    on_select = function(pos) end,            -- the cursor moved here
    on_activate = function(pos, how) end,     -- "enter" or "double"
    on_context = function(pos) end,
})
local drain = CellGrid.posters(grid, cache, function(pos) return films[pos].poster_path end)
ctx:addTimer({ time = 30, run = true, action = drain }, M)
```

`opts`: `items` or `count` and `value`, `cell_width` (image width in pixels), `aspect`
("2:3" or a number), `gutter`, `padding`, `shelf` (true for one horizontal line; `rows` for
more), `show_text` (false hides the title lines), `multiple`, `bits`, `type_ahead`,
`empty_title`, `empty_hint`, `role`, `on_select`, `on_activate`, `on_context`, `on_change`.

`bits(pos, w, h)` returns a lightuserdata to w x h BGRA pixels, top row first, and the
stride in bytes, or nil to draw a placeholder tile with the title. The pixels must stay
valid until the paint returns; `media_native` caches keep that promise.

`type_ahead(text)` returns the position to go to, 0 for none, or nil to let the grid scan
titles itself. Give one when titles are not all in memory: the scan asks for every title.

Keyboard: arrows, Page Up, Page Down, Home, End, Enter, type-ahead; with `multiple`, Shift
extends, Ctrl+click and Space toggle, Ctrl+A selects all.

### `parseMask(mask)`

Turn a SELECTIONMASK string into a list of positions.

**Parameters**

- `mask` `string`: one `+` or `-` per cell

**Returns**

- `table`: positions, ascending

### `new(iup[, opts])`

Create a grid.

**Parameters**

- `iup` `userdata`
- `opts` `table`: see the module description

**Returns**

- `table`: `widget`, `setItems`, `setProvider`, `setEmpty`, `select`, `selected`,
`selection`, `scrollTo`, `refreshCell`, `visibleRange`, `setCellWidth`

### `api:setItems(next_items)`

Show a plain list of items.

**Parameters**

- `next_items`

### `api:setProvider(count, fn)`

Show `count` virtual cells.

**Parameters**

- `count`
- `fn`

### `api:setEmpty(title, hint)`

Set the words shown when there are no cells.

**Parameters**

- `title`
- `hint`

### `api:select(pos)`

Move the cursor without firing a callback.

0 clears it.

**Parameters**

- `pos`

### `api:selected()`

The cursor's position, 0 for none.

### `api:selection()`

Every selected position.

### `api:scrollTo(pos)`

Bring a cell to the start of the view.

**Parameters**

- `pos`

### `api:refreshCell(pos)`

Repaint one cell and nothing else.

**Parameters**

- `pos`

### `api:visibleRange()`

The first and last positions in view.

**Returns**

- `number`: first @treturn number last

### `api:setCellWidth(width)`

Change the image width, keeping the first cell in view.

**Parameters**

- `width`

### `posters(grid, cache, source)`

Feed a grid from a `media_native` cache.

Sets `grid.bits`: a cell in view looks itself up, and a miss asks the cache for that poster
at exactly the cell's pixel size. The returned function collects finished decodes and
repaints only their cells; call it from a host timer.

**Parameters**

- `grid` `table`: from `M.new`
- `cache`: a `media_native` cache
- `source` `function`: `source(pos)` returns a file path or nil, or `path, id`, where `id`
names the image if several paths can hold it. Use `{ bytes = data, id = id }` for an image
already in memory.

**Returns**

- `function`: `drain()`, returning how many posters arrived


[← API Reference](API-Reference)
