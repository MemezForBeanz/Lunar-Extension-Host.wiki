# core.imgui.native.winredraw

`winredraw` held WM_SETREDRAW across a batch of IUP changes.

The ImGui host paints
once per frame after all callbacks have run, so a batch never shows half done and
lock/unlock have nothing to do.


[← API Reference](API-Reference)
