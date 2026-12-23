# core.imgui.Draw

The draw context widgets paint with, and IUP's `iup.Draw*` canvas API on top of it.

One context (`dc`) exists per frame. Its calls are IUP's drawing vocabulary
(`iupdrvDrawRectangle`, `iupFlatDrawBox`, `iupdrvDrawText`...) expressed in client
pixels and handed to the backend's ImDrawList calls. It adds what IUP's drivers did
implicitly: an alpha stack (for transitions), clip culling, text alignment, wrapping
and ellipsis the way IUP lays them out, and recording, so a part of the window can
be captured as a list of calls and replayed by the compositor.

### `new(backend)`

A new draw context over `backend`.

**Parameters**

- `backend`

### `DC:begin(w, h)`

Reset per-frame state (called by the runtime before painting).

**Parameters**

- `w`
- `h`

### `DC:coverBegin()`

Start recording opaque fills (the floor does, as the scene is laid down).

### `DC:coverShift(dx, dy, x, y, w, h, off)`

While a page slides in: record its fills `dx, dy` back, cut to (x, y, w, h), its
place; `off`: record nothing (a page on its way out).

Returns the state to restore.

**Parameters**

- `dx`
- `dy`
- `x`
- `y`
- `w`
- `h`
- `off`

### `DC:visible(x, y, w, h)`

Is any part of the rect inside the current clip?

Widgets and the runtime cull with it.

**Parameters**

- `x`
- `y`
- `w`
- `h`

### `DC:gradient(x, y, w, h, c1, c2, direction, opts)`

A gradient from c1 to c2.

With a radius, ImGui has no rounded multi-colour rect, so
the gradient is clipped by drawing it as horizontal or vertical slices inside the
rounded shape (each slice's ends are shortened to the corner arc).

**Parameters**

- `x`
- `y`
- `w`
- `h`
- `c1`
- `c2`
- `direction`
- `opts`

### `wrap(font, text, width)`

Word-wrap `text` to `width` the way IUP's DT_WORDBREAK does: break at spaces, and
break a single word that does not fit at character boundaries.

**Parameters**

- `font`
- `text`
- `width`

### `ellipsize(font, s, width)`

Shorten `s` to fit `width` with IUP's "..." ellipsis.

**Parameters**

- `font`
- `s`
- `width`

### `DC:measure(str, font, wrap)`

Measure text as IUP does for a control's natural size (each line, widest line wins).

**Parameters**

- `str`
- `font`
- `wrap`

### `DC:text(str, x, y, w, h, color, font, opts)`

Draw text in a box.

`opts.align` left|center|right (or IUP's ALEFT...),
`opts.valign` top|center|bottom, `opts.wrap`, `opts.ellipsis`, `opts.clip`.

**Parameters**

- `str`
- `x`
- `y`
- `w`
- `h`
- `color`
- `font`
- `opts`

### `resolveImage(value)`

An image element from an attribute value: a handle, a SetHandle name, or nil.

**Parameters**

- `value`

### `texture(img, B)`

The texture of an image element, uploaded on first use.

Returns tex, w, h.

**Parameters**

- `img`
- `B`

### `DC:image(img, x, y, w, h, opts)`

Draw an image element.

Without w/h it draws at its own size.

**Parameters**

- `img`
- `x`
- `y`
- `w`
- `h`
- `opts`

### `bitsTexture(B, ptr, w, h, stride)`

The texture for a provider's pixels, uploading them the first time they are seen.

**Parameters**

- `B`
- `ptr`
- `w`
- `h`
- `stride`

### `DC:bits(ptr, w, h, stride, x, y, opts)`

iupdrvDrawBits: provider pixels at x, y at their own size.

`opts.radius` rounds the
corners as the grid's corner tiles do.

**Parameters**

- `ptr`
- `w`
- `h`
- `stride`
- `x`
- `y`
- `opts`

### `DC:surface(id, x, y, w, h)`

Draw on a secondary dialog's own window (the backend surface `id`) until surface_end.

(x, y, w, h) is that window's client in main-window coordinates: culling and clipping
start from it, not from the main window, since the dialog may lie outside the main one.

**Parameters**

- `id`
- `x`
- `y`
- `w`
- `h`

### `DC:record(draw_too)`

Start recording.

With `draw_too`, calls are drawn as well as recorded.

**Parameters**

- `draw_too`

### `DC:stop()`

Stop recording and return the list of calls.

### `DC:replay(list, dx, dy, alpha)`

Replay a recording shifted by (dx, dy) with its alpha scaled by `alpha`.

**Parameters**

- `list`
- `dx`
- `dy`
- `alpha`

### `current()`

The context and canvas the runtime is painting right now.

### `enterCanvas(el, dc)`

Called by the canvas class around its ACTION callback.

**Parameters**

- `el`
- `dc`


[← API Reference](API-Reference)
