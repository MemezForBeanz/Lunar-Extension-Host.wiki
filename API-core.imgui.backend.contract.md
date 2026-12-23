# core.imgui.backend.contract

The backend contract: what `core.imgui` needs from a platform backend.

A backend is a table of functions. The runtime opens a window, runs frames (input in,
draw primitives out), measures text, manages textures and asks the window for a few
operations. Everything else is an optional capability the host uses when present.
`check` reports what a backend lacks; `exercise` drives a live one through the
contract and reports what misbehaves. spec/imgui_backend_contract_spec.lua runs both on
the headless backend, scripts/backend_conformance.lua on the native one; every new
backend (another platform, an embedding host) is held to the same checks.

Units: pixels in the window's client area, origin top left. Colours are packed
0xAABBGGRR numbers (core.imgui.Color). Text sizes are em pixels (pt * dpi / 72).

### `REQUIRED(open, close, alive, now, wait, frame_begin, frame_end, window, layer, rect, rect_filled, rect_gradient, line, circle, poly, text, image, clip_push, clip_pop, text_size, font_metrics, font_load, font_find, texture, texture_free, cursor, clipboard_get, clipboard_set, cursor_pos)`

Calls every backend provides: the window and the loop, drawing, text and resources, system.

**Parameters**

- `open`: open({ title, w, h, x?, y?, maximized?, borderless?, hidden? }) -> ok, err
- `close`: close()
- `alive`: alive() -> bool
- `now`: now() -> seconds, monotonic
- `wait`: unknown)
- `frame_begin`: frame_begin() -> input (M.INPUT)
- `frame_end`: present what was drawn
- `window`: M.WINDOW_REQUIRED, M.WINDOW_OPTIONAL drawing (between frame_begin and frame_end)
- `layer`: layer(0 main | 1 overlay)
- `rect`
- `rect_filled`
- `rect_gradient`
- `line`
- `circle`
- `poly`
- `text`: text(face, px, x, y, col, s, wrap, cx1, cy1, cx2, cy2, gid)
- `image`: image(tex, x1, y1, x2, y2, u1, v1, u2, v2, col)
- `clip_push`
- `clip_pop`: text and resources
- `text_size`: text_size(face, px, s, wrap) -> w, h
- `font_metrics`: font_metrics(face, px) -> ascent, descent, height, avg_char_width
- `font_load`: font_load(path) -> face | nil
- `font_find`: font_find(name, bold, italic) -> path | nil
- `texture`: texture(rgba_string, w, h) -> id | nil
- `texture_free`: texture_free(id) system
- `cursor`: cursor(name)
- `clipboard_get`
- `clipboard_set`
- `cursor_pos`: cursor_pos() -> screen x, y

### `OPTIONAL(live_resize)`

Optional capabilities, by group: the host uses a group only when all of it is there.

**Parameters**

- `live_resize`

### `FLAGS(overlay_windows)`

Capabilities a backend declares with a flag (B[name] == true) on top of the calls
they need.

`overlay_windows`: a menu, a dropdown list or a tooltip that does not fit
its owner's surface, or lies over a native video child, gets a borderless native
window of its own (window("overlay_open"/"overlay_place"/"overlay_close"), drawn
through `surface`, placed with window("monitor")). A backend without it (an embedding
host, where Lunar draws into someone else's ImGui context) draws them on the owner's
surface, clipped to it.

**Parameters**

- `overlay_windows`

### `WINDOW_REQUIRED(title, size, pos, client_origin, show, hide, focus, dpi, screen, full, maximize, minimize, restore, is_maximized, is_minimized)`

window(op) calls every backend answers.

**Parameters**

- `title`
- `size`
- `pos`
- `client_origin`
- `show`
- `hide`
- `focus`
- `dpi`
- `screen`
- `full`
- `maximize`
- `minimize`
- `restore`
- `is_maximized`
- `is_minimized`

### `WINDOW_OPTIONAL(fullscreen, caption, custom_frame, icon, hwnd, window_size, tray_available, tray, traytip, tray_image, tray_balloon, tray_balloon_title, videohost_create, videohost, videohost_frame, videohost_destroy, popup_open, popup_place, popup_focus, popup_hwnd, popup_close, popup_state, popup_frame, overlay_open, overlay_place, overlay_close, monitor)`

window(op) calls the host uses when the backend answers them.

**Parameters**

- `fullscreen`
- `caption`
- `custom_frame`
- `icon`
- `hwnd`
- `window_size`
- `tray_available`: () -> false when no desktop panel is showing the tray icon
- `tray`
- `traytip`
- `tray_image`
- `tray_balloon`
- `tray_balloon_title`
- `videohost_create`
- `videohost`
- `videohost_frame`
- `videohost_destroy`
- `popup_open`
- `popup_place`
- `popup_focus`
- `popup_hwnd`
- `popup_close`
- `popup_state`: (id) -> x, y, w, h, close asked, minimized, active, the user is moving or sizing it, maximized (the last two nil when unknown)
- `popup_frame`: (id, x, y) -> what its frame adds left, top, right, bottom of the client on the monitor at (x, y) overlay windows (M.FLAGS.overlay_windows); coordinates are the main window's client
- `overlay_open`: ({ owner = surface id, passthrough = takes no mouse, under = a dialog window it stacks directly below, optional }) -> id | nil
- `overlay_place`: (id, x, y, w, h, visible, inset) -> false when the window is gone
- `overlay_close`: (id)
- `monitor`: (x, y) -> work x, y, w, h, full x, y, w, h of the monitor there

### `INPUT(w, h, scale, mx, my, inside, focused, resized, minimized, close_requested, quit_requested, wheel_x, wheel_y, down, pressed, released, double, keys, chars, files, mods)`

The table frame_begin returns: field -> Lua type.

**Parameters**

- `w`
- `h`
- `scale`
- `mx`
- `my`
- `inside`
- `focused`
- `resized`
- `minimized`
- `close_requested`
- `quit_requested`
- `wheel_x`
- `wheel_y`
- `down`
- `pressed`
- `released`
- `double`
- `keys`
- `chars`
- `files`
- `mods`

### `EVENT_TYPES(move, press, release, wheel, keydown, keyup, char, leave, file, tray, dismiss)`

An event in input.events (when the backend reports ordered events): field -> type.

`dismiss`: the application lost activation, or the user pressed on a window frame (open
menus and dropdowns close, as the system's do).

**Parameters**

- `move`
- `press`
- `release`
- `wheel`
- `keydown`
- `keyup`
- `char`
- `leave`
- `file`
- `tray`
- `dismiss`

### `check(B)`

What a backend lacks.

Returns missing (list of required names) and caps (group ->
true when the whole group is there).

**Parameters**

- `B`

### `exercise(B, opts)`

Drive a backend through the contract (it opens and closes a window).

Returns a list
of problems, empty when the backend conforms.

**Parameters**

- `B`
- `opts`


[← API Reference](API-Reference)
