# core.imgui.DialogFit

Keeps secondary dialogs whole: big enough for their content, never bigger than the
monitor they are on, and scrolled when the monitor is smaller than the content.

A dialog asks for a size in pixels (RASTERSIZE) or takes its content's, while its text
follows the display's scale, so a size that fits at 100 % cuts fields and buttons off at
150 %. `core.imgui.Runtime` asks this module for:

* `need`: the smallest client area in which nothing is cut off. It is the smallest size
  the user can drag the dialog to, as long as the monitor has room for it.
* `preferred`: the size a dialog opens at.
* `constrain`: that size and position inside a work area, the window's frame included.

and the dialog class (`core.imgui.widgets.dialog`) for `place`, which lays the content
out and gives the dialog scroll bars in a direction it does not fit.

The main window, and borderless windows (the palette, toasts, popups), size themselves
and are left alone.

### `BAR()`

What a scroll bar of the dialog's takes from its content (px).

### `scale()`

The display scale text is drawn at.

### `managed(d)`

Does this dialog get its size looked after?

One with a caption does.

**Parameters**

- `d`

### `natural(d, st)`

The content's natural size, whatever size the dialog asks for itself.

**Parameters**

- `d`
- `st`

### `need(d, st)`

The smallest client size in which nothing is cut off.

**Parameters**

- `d`
- `st`

### `wraps(el)`

Does the dialog's height depend on its width (a wrapping label)?

**Parameters**

- `el`

### `preferred(d, st, w, h, ratio)`

The client size to open at: (w, h) is what the dialog asks for.

A size in pixels was
chosen at 100 %, so it grows with `ratio` as far as the content makes use of it.

**Parameters**

- `d`
- `st`
- `w`
- `h`
- `ratio`

### `constrain(work, frame, x, y, w, h)`

A client rect moved and cut to fit a work area.

`work` is { x, y, w, h }, `frame` what
the window adds around its client { left, top, right, bottom }; all in one coordinate
space. When the window cannot fit, its top left corner (the caption) stays inside.

**Parameters**

- `work`
- `frame`
- `x`
- `y`
- `w`
- `h`

**Returns**

- `number`: x, y, w, h

### `minimum(d, need_w, need_h, work, frame)`

The window's smallest size, frame included: what the content needs, or less in a
direction where the work area or the dialog's MAXSIZE is too small for that (it scrolls
there), and at least the dialog's own MINSIZE.

**Parameters**

- `d`
- `need_w`
- `need_h`
- `work`
- `frame`

### `squeezes(d, st, w, h)`

What the runtime's layout asks before it places the content: boxes give up their
expanding children's spare room first, and only then does the dialog scroll.

**Parameters**

- `d`
- `st`
- `w`
- `h`

### `place(d, st, L, top)`

Lay the content out in the dialog, under a menu bar `top` pixels high.

**Parameters**

- `d`
- `st`
- `L`
- `top`

### `clip(d, st)`

Where the content shows, when the dialog scrolls; nil otherwise.

**Parameters**

- `d`
- `st`

### `reveal(d, el)`

Scroll the dialog until `el` is in view (keyboard focus moved to it).

**Parameters**

- `d`
- `el`

### `event(d, st, ev, R)`

Mouse input for the dialog's own bars, and the wheel over anything that left it alone.

**Parameters**

- `d`
- `st`
- `ev`
- `R`


[← API Reference](API-Reference)
