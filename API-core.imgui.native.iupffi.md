# core.imgui.native.iupffi

`core.classes.IupFFI` on the ImGui host.

Over IUP that module calls IupGetAttribute/IupSetStrAttribute straight through the FFI
with a raw Ihandle*, and reads pointer attributes such as HWND. Here there is no
Ihandle: the "pointer" is the element itself and the calls go to the element's
attribute store, so the theme walk, attr.lua and the code that wants a dialog's
window keep working. HWND is the main window's for the main dialog (and the
elements in it); dialogs drawn inside the main window have none, so callers skip
their native step for them exactly as they do when IupFFI is unavailable.


[← API Reference](API-Reference)
