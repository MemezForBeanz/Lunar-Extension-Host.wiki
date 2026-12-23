# core.imgui.cimgui

Dear ImGui's C API (cimgui) through LuaJIT's FFI, for code that wants ImGui itself.

Lunar's own UI is the IUP-compatible tree (core.imgui.Runtime); it never creates an
ImGui window. An extension that wants to embed real ImGui content (a debug overlay, a
node editor, a plot) can draw with the same context, on the same draw lists, between
the frame's begin and end:

    local im = require("core.imgui.cimgui")
    local ig = im.C
    -- inside a canvas's ACTION (paint) callback:
    local dl = im.drawList()                  -- the list Lunar is painting into
    ig.ImDrawList_AddCircleFilled(dl, im.vec2(40, 40), 12, 0xFF00C080, 0)

Calls taking ImVec2 by value run in LuaJIT's interpreter rather than its traces; the
per-primitive calls Lunar itself makes go through core.imgui.backend.Native, which
exports scalar-only wrappers for that reason.

The declarations are generated from vendor/cimgui/cimgui.h by scripts/gen_cimgui_cdef.py,
with full struct layouts, and checked against the executable's own sizes on load.

### `drawList(layer)`

The draw list Lunar is painting into: 0 the page, 1 the overlay layer (popups, tips).

**Parameters**

- `layer`

### `font(font)`

The ImFont behind a Lunar font (core.imgui.Fonts font objects carry `.id`).

**Parameters**

- `font`

### `version()`

The version string of the compiled Dear ImGui.


[← API Reference](API-Reference)
