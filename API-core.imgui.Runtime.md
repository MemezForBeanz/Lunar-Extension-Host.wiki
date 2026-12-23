# core.imgui.Runtime

The frame loop of the ImGui host.

Everything IUP's driver did between the OS and the widget tree happens here, once
per frame: read input from the backend, find what is under the mouse, fire the
callbacks IUP would have fired (enter/leave, buttons, motion, wheel, K_ANY, focus),
run due timers, lay out what changed, and paint every visible dialog and overlay.

Loops nest like IUP's: `iup.Popup` runs frames until its dialog hides, `iup.MainLoop`
until `iup.ExitLoop`, a callback returning `iup.CLOSE`, or the last dialog closing.
An idle host blocks in `backend.wait` until input or the next timer is due.

### `paintGen(el)`

The newest stamp on el and its ancestors.

**Parameters**

- `el`

### `isVisible(el)`

Is the element and every ancestor visible (and its page the shown one)?

**Parameters**

- `el`

### `pointer()`

The pointer in main-client coordinates, and whether it is over one of the host's windows.

### `toWindow(el, x, y)`

Element rect in OS-window client coordinates.

**Parameters**

- `el`
- `x`
- `y`

### `overlay(o)`

Open an overlay (a dropdown, a menu, a tooltip, a transition layer).

Coordinates are in
the owner's dialog client space.

**Parameters**

- `o`

### `refitDialog(d)`

A dialog's size is worked out again before its next layout (its RASTERSIZE or MINSIZE
was set while it shows).

**Parameters**

- `d`

### `layoutNow(el)`

IupRefresh lays a dialog out at once (iupLayoutCompute + iupLayoutUpdate); this host
does it when it is needed.

Reading a geometry attribute of an element whose dialog
has a layout pending lays that dialog out first, so code that sets sizes, refreshes
and reads RASTERSIZE back sees what IUP would show it. The dialog takes its own
RASTERSIZE, else its current size, else its natural size.

**Parameters**

- `el`

### `flush()`

IupFlush: run what is pending (due timers, then a frame for input and paint).

Called
from inside a paint or a layout, as an ACTION callback might, it only runs the timers.

### `step(wait)`

One iteration: timers, then a frame.

With `wait`, block for input when idle.

**Parameters**

- `wait`

### `dialogHwnd(d)`

The native window of a secondary dialog (made now if needed, as IupMap makes it on
IUP, so code that themes the frame right after mapping finds it), or nil when the
dialog has none (the main dialog, or dialogs drawn as panels).

**Parameters**

- `d`

### `preRoute()`

Hooks run before input routing: preRoute(input) -> true consumes the mouse this frame.

The window frame's caption buttons use it, with postPaint.

### `postPaint()`

Hooks run after painting: postPaint(dc, input) paints over the main dialog.

### `paintHidden(el, d)`

Paint an element although it is not shown itself (VISIBLE=NO): a page leaving during
a transition is still drawn, live, until it has gone.

Its own descendants' visibility
is honoured as usual.

**Parameters**

- `el`
- `d`

### `scrim_over_video(st, color, input)`

Dim the main window's native video children too, under the modal dialog `st` (once its
own window exists: the first frame of a modal has none yet, and the next one covers it).

**Parameters**

- `st`
- `color`
- `input`

### `init(backend)`

Start the runtime over a backend.

Safe to call again (tests do, with a fresh Null).

**Parameters**

- `backend`


[← API Reference](API-Reference)
