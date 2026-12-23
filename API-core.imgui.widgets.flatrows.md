# core.imgui.widgets.flatrows

Port of Lunar's IupFlatRows (iup-fork patches 0020 and 0022, src/iup_flatrows.c): a virtual
row list.

Only visible rows are queried and painted.

C function -> Lua (same names):
  rows_height, rows_header, rows_count, rows_column_flag, rows_image_size,
  rows_column_widths, rows_touch, rows_value, rows_refresh, rows_set_count, rows_get_count,
  rows_get_hover, rows_set_value, rows_get_value, rows_get_accessible, rows_draw_header,
  rows_redraw (the class draw), rows_select, rows_column_at, rows_button, rows_motion,
  rows_leave, rows_focus, rows_up, rows_down, rows_home, rows_end, rows_page, rows_pgup,
  rows_pgdn, rows_enter, rows_wheel, rows_scroll (rows_rehover), rows_resize (place),
  rows_set_scrollbar (create: the flat scrollbar always exists), rows_post_redraw (the
  frame repaints), rows_set_header, rows_set_header_height, rows_set_height, rows_size
  (natural), rows_child_size / rows_child_pos (FlatScrollbar.sync), rows_destroy,
  rows_create (create), iupFlatRowsNewClass (Classes.define)
  rows_get_idvalue: IDVALUEn is answered by the `getId` hook below


[← API Reference](API-Reference)
