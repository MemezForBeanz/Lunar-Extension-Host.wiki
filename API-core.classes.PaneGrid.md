# core.classes.PaneGrid

Split the workspace: show any tabs side by side, whoever wrote them.

The window's content is a 2x2 grid of tab strips. `main` is the strip the app has
always had; `right`, `bottom` and `corner` are empty and take no space until a tab
is moved into one.

    +--------+--------+
    |  main  | right  |
    +--------+--------+
    | bottom | corner |
    +--------+--------+

Moving a tab is the same reparent `core.classes.TabGroups` uses to regroup one, so
no extension has to know panes exist: its page keeps its native windows and its
state, and it simply lays out in a different rectangle. The tab bars in every pane
are ordinary strips, so tabs drag between panes the way they drag between groups.

### Why a fixed grid and not a tree of splits

A grid never has to rebuild its containers, because every split exists from the
start. Dissolving a pane is then a matter of setting a number, where a tree would
have to reparent the survivors through splits being destroyed around them, and it
gives snapping four obvious targets instead of an unbounded set of them.

### `core.classes.panegrid.ZONES(main, right, bottom, corner)`

The panes the user can move a tab to, in display order.

**Parameters**

- `main`
- `right`
- `bottom`
- `corner`

### `core.classes.panegrid:zoneAt(fx, fy, used, split_x)`

Which zone a point falls in.

Pure, so the geometry is testable without a window.

**Parameters**

- `fx` `number`: pointer position across the grid, 0 to 1
- `fy` `number`: pointer position down the grid, 0 to 1
- `used` `table`: which panes hold tabs: `{ right = bool, bottom = bool, corner = bool }`
- `split_x` `number`: where the column split sits, 0 to 1

**Returns**

- `string|nil`: a zone name, or nil when the point is outside the grid

### `core.classes.panegrid:zoneRect(zone, rect, used)`

The rectangle a zone will cover once a tab lands in it, for the snap preview.

**Parameters**

- `zone` `string`
- `rect` `table`: the grid: `{ x, y, w, h }`
- `used` `table`: as for `zoneAt`

**Returns**

- `table`: `{ x, y, w, h }`

### `core.classes.panegrid:initialize(opts)`

Build the grid around the main strip.

**Parameters**

- `opts` `table`
  - `opts.iup` `userdata`
  - `opts.main` `userdata`: the main `iup.flattabs`
  - `opts.settings` `table`: `core.classes.SettingsManager`

### `core.classes.panegrid:widget()`

The widget that goes in the window in place of the main strip.

### `core.classes.panegrid:extraStrips()`

The extra strips, keyed by zone (`right`, `bottom`, `corner`).

### `core.classes.panegrid:strip(zone)`

The strip of a zone.

**Parameters**

- `zone`

### `core.classes.panegrid:onLayout(fn)`

Run `fn` whenever panes change size, so pages can re-centre themselves.

**Parameters**

- `fn`

### `core.classes.panegrid:setGroups(groups)`

Connect the tab tree.

Called once; `TabGroups` then treats the panes as roots.

**Parameters**

- `groups`

### `core.classes.panegrid:toggleFocus(strip)`

Focus the active pane, or restore the saved split.

This is session state only.

**Parameters**

- `strip`

### `core.classes.panegrid:isSplit()`

Is more than one pane open?

### `core.classes.panegrid:zoneOf(widget)`

Which zone holds a strip (or a page in it), or nil.

**Parameters**

- `widget`

### `core.classes.panegrid:zoneAtScreen(x, y)`

The zone under a screen position, for a tab being dragged.

**Parameters**

- `x`
- `y`

**Returns**

- `string|nil`: zone
- `table|nil`: the rectangle it will cover

### `core.classes.panegrid:canMove(widget, zone)`

Can `widget` go to `zone`?

The main pane may not be left empty: it holds the
Settings tab's home and is where a restored layout puts unknown tabs.

**Parameters**

- `widget`
- `zone`

### `core.classes.panegrid:move(widget, zone)`

Move a tab or a whole group to a zone and show it there.

**Parameters**

- `widget`
- `zone`

**Returns**

- `boolean`: moved

### `core.classes.panegrid:reset()`

Put every pane's tabs back in the main strip.

### `core.classes.panegrid:sync()`

Size the splits to the panes in use.

Empty panes take no space and show no sash.
Run after any change to the tab tree, and after a theme switch (which rewrites BARSIZE).

### `core.classes.panegrid:showPreview(parent, rect)`

Show where a dragged tab would land.

**Parameters**

- `parent` `userdata`: the main dialog
- `rect` `table`: `{ x, y, w, h }` in screen coordinates

### `core.classes.panegrid:hidePreview()`

Hide the snap preview.


[← API Reference](API-Reference)
