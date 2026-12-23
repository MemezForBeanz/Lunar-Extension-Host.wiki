# imgui.widgets.winscrollbar

Geometry of one bar along its length: arrow, track, thumb (nil when there is none) and
thumb_top, all relative to the bar's start.

### `set(e, vbar, hbar)`

Install the visible bars of `e` for this layout: each `{ vertical, x, y, w, h, max, page,
pos }` in dialog client coordinates, or nil when that bar is hidden.

**Parameters**

- `e`
- `vbar`
- `hbar`

### `at(e, x, y)`

The bar (and its part) at dialog client point (x, y).

**Parameters**

- `e`
- `x`
- `y`

### `client(e, st)`

The client rect of `st` once its visible bars are taken off.

**Parameters**

- `e`
- `st`

### `process(e, owner, vertical, part, trackpos)`

winCanvasProcessVerScroll / HorScroll: the new position for one operation.

`owner` is
{ range = fn(e, vertical) -> max, page, pos; scroll = fn(e, vertical, pos, op) }.

**Parameters**

- `e`
- `owner`
- `vertical`
- `part`
- `trackpos`

### `press(e, owner, x, y, rt)`

A press of button 1 at dialog client (x, y).

Returns true when it was on a bar.

**Parameters**

- `e`
- `owner`
- `x`
- `y`
- `rt`

### `move(e, owner, x, y, rt)`

Pointer motion while tracking; returns true when a track is in progress.

**Parameters**

- `e`
- `owner`
- `x`
- `y`
- `rt`

### `release(e, owner, x, y, rt)`

Button 1 released: SB_THUMBPOSITION after a thumb drag, then the track ends.

**Parameters**

- `e`
- `owner`
- `x`
- `y`
- `rt`

### `tick(e, owner, rt)`

Auto-repeat; call once per frame while the owner is painted.

**Parameters**

- `e`
- `owner`
- `rt`

### `draw(e, st, dc)`

Paint the visible bars and the corner between them.

**Parameters**

- `e`
- `st`
- `dc`

### `info(e, vertical)`

What GetScrollBarInfo reports on the IUP build, for scripts/ui_scroll.lua: the bar rect
in dialog client coordinates, the arrow size and the thumb's ends along the bar.

**Parameters**

- `e`
- `vertical`


[← API Reference](API-Reference)
