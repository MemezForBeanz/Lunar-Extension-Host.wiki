# core.imgui.widgets.flatframe

IupFlatFrame on the ImGui host: a port of iup_flatframe.c (IUP 3.32 + Lunar fork).

A backgroundbox with decorations: its child sits inside DECORSIZE/DECOROFFSET (the
frame and frame space, plus the title bar when TITLE or TITLEIMAGE make one). The
redraw follows iFlatFrameRedraw_CB: parent background, the (rounded/gradient)
background box, the (rounded, sheened) border, then the title bar.


[← API Reference](API-Reference)
