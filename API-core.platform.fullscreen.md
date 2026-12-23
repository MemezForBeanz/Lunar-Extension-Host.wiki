# core.platform.fullscreen

Put a mapped dialog in fullscreen and back, the way the platform does it.

Linux and macOS: IUP's FULLSCREEN, which asks the window manager (GTK's
gtk_window_fullscreen), so the WM hides its own decoration and panels.

Windows: IUP's FULLSCREEN hides the window, sizes it to the primary monitor and
shows it again, which flashes, lands on the wrong monitor, and leaves a
maximized window "zoomed" so the custom frame (winframe) still reserves its top
border. This does it the usual Win32 way instead: drop the caption and sizing
frame, cover the monitor the window is on, and put the saved placement back on
exit, so a maximized or snapped window returns exactly where it was. The
taskbar steps behind a window that covers its monitor on its own.

### `active(dialog)`

Is the dialog fullscreen through this module?

**Parameters**

- `dialog`

### `set(iup, dialog, on[, opts])`

Enter or leave fullscreen.

**Parameters**

- `iup` `userdata`
- `dialog` `userdata`: a mapped dialog
- `on` `boolean`
- `opts` `table`: `iup_only = true` skips the Win32 path (IUP's FULLSCREEN only)

**Returns**

- `boolean`: true when the mode changed, false when it already was so
- `nil`
- `string`: why not


[← API Reference](API-Reference)
