# core.imgui.native.winframe

The main window's frame on the ImGui host: Lunar's title bar in place of the caption.

The same API as the retired IUP host's C module. There the frame was a Win32 subclass
painting three caption buttons on the dialog's surface. Here the window is already
ours: it opens without a system caption, the backend's hit test makes the bar drag
the window (and the maximize button open Snap Layouts), and the buttons are drawn
after the main dialog each frame with the colours Lua supplies.

    winframe.supported()              true when the backend can run a custom frame
    winframe.attach(dialog)           true once the frame is ours (before the first Show)
    winframe.caption(dialog, height)  the bar's height in pixels
    winframe.colors(dialog, bg, fg, muted, hover, press)  COLORREFs (0x00BBGGRR)
    winframe.reserved(dialog)         the width the buttons take, in pixels


[← API Reference](API-Reference)
