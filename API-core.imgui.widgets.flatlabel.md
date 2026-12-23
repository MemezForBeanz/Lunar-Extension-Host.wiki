# core.imgui.widgets.flatlabel

IupFlatLabel on the ImGui host: a port of iup_flatlabel.c (IUP 3.32 + Lunar fork).

A flat label always paints its native parent's background ("always use the parent
background color"), then its image and title through iupFlatDrawIcon. It is a canvas
underneath, so the canvas mouse callbacks (BUTTON_CB, MOTION_CB, WHEEL_CB) reach it.

BADGE=YES (Lunar's) draws the title as a badge, in the colour of the text.


[← API Reference](API-Reference)
