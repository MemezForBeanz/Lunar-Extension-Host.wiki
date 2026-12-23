# core.ui.WorkspaceFrame

Rounded workspace junctions against the top, left and bottom toolbars.

Small native canvas bands keep child windows out of the rounded corners.

Lunar's glass palettes (ImGui host) make the workspace a matte sheet lying on the
backdrop: the sheet (role `workspace_sheet`) paints itself as a rounded card, an outer
margin (`glassReveal`) lets the backdrop show around it, and the bands only hold the
children out of the corners and draw nothing, so the corners show the backdrop and the
chrome behind them continuously. Other themes keep the bands' painted corners.

### `Frame.setReveal(widget, progress)`

Show part of the rounded edges: 1 is all of them, 0 none, for fullscreen.

**Parameters**

- `widget` `userdata`: what `wrap` returned
- `progress` `number`: The bands and the glass sheet's insets shrink together, so fullscreen reaches the edges.
The caller refreshes the layout (ViewLayout batches it with the rest of the shell).

### `Frame.sheetMode(iup)`

Is the active theme a glass sheet on this host?

(Glass off keeps the same layout.)

**Parameters**

- `iup`

### `Frame.metrics(iup)`

The band height and the sheet's insets ({ band, left, top, right, bottom }), for the
active theme and window class.

Outside glass sheets: the old bands and no insets.

**Parameters**

- `iup`

### `Frame.verticalChrome(iup)`

Vertical pixels the frame adds around the workspace (both bands and the insets).

**Parameters**

- `iup`

### `Frame.setWidth(w)`

The client width decides wide or narrow insets (called on resize).

**Parameters**

- `w`

### `Frame.refit()`

Refit every frame (the theme's insets changed).

### `Frame.dock(iup, slot)`

The dock under the sheet (the media player): in glass themes its card floats as a
capsule inset from the sheet's sides (`glassTransport`) and above the status strip.

Returns the box to lay out; `slot` stays the box docks are added to.

**Parameters**

- `iup`
- `slot`


[← API Reference](API-Reference)
