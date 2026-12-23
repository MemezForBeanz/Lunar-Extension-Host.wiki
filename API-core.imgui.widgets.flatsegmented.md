# core.imgui.widgets.flatsegmented

Port of Lunar's IupFlatSegmented (iup-fork patch 0020, src/iup_flatsegmented.c): a joined
option control, 2-5 options on one canvas.

C function -> Lua (same names): seg_count, seg_set_count, seg_get_count, seg_set_value,
seg_get_value, seg_redraw (draw), seg_select, seg_button, seg_left, seg_right, seg_home,
seg_end, seg_focus, seg_post (the frame repaints), seg_size (natural), seg_create (create),
iupFlatSegmentedNewClass (Classes.define).
Lunar's: IMAGEn before an option's title and ENDIMAGEn after it.


[← API Reference](API-Reference)
