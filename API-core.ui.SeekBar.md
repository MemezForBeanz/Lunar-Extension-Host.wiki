# core.ui.SeekBar

Thin Lua API for the native seek bar.

A thin line with a tall hit area. Values are in whatever unit `max` is, normally seconds.
A drag shows the new place at once and commits on release, and `setValue` from a playback
tick is ignored during a drag, so a timer can call it freely.

```lua
local bar = SeekBar.new(iup, {
    max = 5400,
    on_seek = function(seconds) player:seek(seconds) end,    -- release, click or key
    on_changing = function(seconds) end,                     -- during a drag
    on_hover = function(seconds, x) end,                     -- x is -1 when the pointer leaves
})
bar:setBuffered({ { 0, 120 }, { 300, 360 } })
bar:setMarks({ { at = 95, to = 180 }, { at = 1200 } })       -- a range, and a chapter tick
```

Keys: Left and Right move by `step`, Ctrl+arrows and Page keys by `page_step`, Home and End
to the ends. A key commits at once.

### `formatRanges(ranges)`

Format a list of `{ from, to }` pairs for BUFFERED.

**Parameters**

- `ranges` `table`

**Returns**

- `string`

### `formatMarks(marks)`

Format a list of `{ at, to }` marks for MARKS.

A mark without `to` is a tick.

**Parameters**

- `marks` `table`

**Returns**

- `string`

### `new(iup[, opts])`

Create a seek bar.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `max`, `value`, `step`, `page_step`, `role`, `on_seek`,
`on_changing`, `on_hover`

**Returns**

- `table`: `widget`, `setValue`, `setMax`, `setBuffered`, `setMarks`, `value`

### `api:setValue(value)`

Move the line.

Ignored during a drag.

**Parameters**

- `value`

### `api:setMax(max)`

Set the length.

**Parameters**

- `max`

### `api:setBuffered(ranges)`

Show what is buffered, as a list of `{ from, to }`.

**Parameters**

- `ranges`

### `api:setMarks(marks)`

Show chapters and ranges, as a list of `{ at, to }`.

**Parameters**

- `marks`

### `api:value()`

The current position.


[← API Reference](API-Reference)
