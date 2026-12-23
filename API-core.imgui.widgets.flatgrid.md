# core.imgui.widgets.flatgrid

Port of Lunar's IupFlatGrid (iup-fork patch 0022, src/iup_flatgrid.c): a virtual cell grid.

Only the cells in view are queried and painted. Cells sit on lanes across the scroll
direction and lines along it, so a vertical grid and a horizontal shelf are the same
arithmetic. The pixels of an image stay with the provider.

C function -> Lua (same names unless noted):
  grid_ticks                 Runtime monotonic clock (rt.now)
  grid_max / grid_min        U.max / U.min
  grid_value                 grid_value
  grid_aspect                grid_aspect
  grid_measure               grid_measure
  grid_lines / grid_total / grid_extent / grid_scroll / grid_set_scroll   same
  grid_cell_xy / grid_hit / grid_first / grid_refresh                     same
  grid_build_corners / grid_draw_corners   DC:bits with a corner radius (ImGui rounds the
                                           image with the same antialiased arc the tiles drew)
  grid_is_marked / grid_draw_cell / grid_redraw                           same (redraw = draw)
  grid_touch                 rt.redraw (the whole control repaints each frame)
  grid_mark_all / grid_mark / grid_alloc_marks / grid_reveal / grid_go / grid_activate  same
  grid_title_matches / grid_type_ahead / grid_key / grid_button           same
  grid_set_hover / grid_motion / grid_leave / grid_focus / grid_rehover   same
  grid_wheel / grid_scrolled / grid_resize                                same
  grid_set_count ... grid_set_scrollbar   class `set` / `get` entries (attribute table below)
  grid_size                  natural
  grid_child_size / grid_child_pos   FlatScrollbar.sync
  grid_destroy / grid_create         destroy / create
  iupFlatGridNewClass        Classes.define at the end


[← API Reference](API-Reference)
