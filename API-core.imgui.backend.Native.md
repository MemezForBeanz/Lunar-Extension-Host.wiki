# core.imgui.backend.Native

The native backend: `lunarimgui` (the C module in src/cpp/lunarimgui.cpp) with its hot
path called through LuaJIT's FFI.

Window, system and resource calls (open, window, clipboard, dialogs, fonts, textures,
frame_begin/frame_end) stay on the Lua C API: they pump Win32 messages, and the window
procedure calls back into Lua while the window is being sized, which a function called
through the FFI must never do. Everything a frame does per primitive (rectangles, lines,
text, images, clipping, measuring) and the frame's input are FFI calls and FFI struct
reads: LuaJIT compiles them into its traces, and no Lua table is built per frame.

The full Dear ImGui C API (cimgui) is in the same executable; `core.imgui.cimgui` gives
extensions that want real ImGui windows or widgets the FFI namespace for it.

### `B.surface(id)`

Draw on a dialog window (id) or the main window (0) from here on.

**Parameters**

- `id`

### `B.glass_ready()`

true while the live device draws glass with the shader (hardware, not WARP)

### `B.glass_copy(x1, y1, x2, y2, kind, lip, radius, soft)`

a glass surface's copy point, before its shadow: it never samples its own shadow

**Parameters**

- `x1`
- `y1`
- `x2`
- `y2`
- `kind`
- `lip`
- `radius`
- `soft`

### `B.scene_begin(w, h)`

Draw on the scene list from here until scene_end; returns the target's size, or nil.

**Parameters**

- `w`
- `h`

### `B.drawList()`

The ImDrawList the next primitive lands on, for code that draws with cimgui directly.


[← API Reference](API-Reference)
