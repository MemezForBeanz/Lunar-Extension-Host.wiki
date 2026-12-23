# core.imgui.widgets.flatseek

Port of Lunar's IupFlatSeek (iup-fork patch 0022, src/iup_flatseek.c): a seek bar.

A thin
line with a tall hit area. A drag shows the new place at once and commits on release, and a
playback tick arriving during a drag does not move the line.

C function -> Lua (same names): seek_parse, seek_track, seek_x, seek_value_at,
seek_redraw (draw), seek_changing, seek_commit, seek_button, seek_motion, seek_leave,
seek_step, seek_key, seek_focus, seek_set_value, seek_get_value, seek_set_max,
seek_get_max, seek_set_buffered, seek_set_marks, seek_get_accessible, seek_post (the frame
repaints), seek_size (natural), seek_destroy, seek_create (create), iupFlatSeekNewClass.


[← API Reference](API-Reference)
