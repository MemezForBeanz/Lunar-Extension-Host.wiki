# core.imgui.native.compositor

ImGui-host compositor compatible with Lunar's native compositor module.

Unlike the IUP backend this does not allocate another OS window.  Its overlay
is a Runtime overlay, so it remains in the same retained frame and never
participates in input routing.


[← API Reference](API-Reference)
