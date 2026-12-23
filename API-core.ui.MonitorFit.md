# core.ui.MonitorFit

Keeps the main window's MAXSIZE/MINSIZE on the monitor it is actually on.

IUP sizes a dialog from its content, and with no MAXSIZE nothing stops the
window growing taller than the display (the status bar ended up below the
screen edge). The sizes come from `core.lib.desktop.windowFit`; this object
applies them:

  1. at startup, from IUP's SCREENSIZE (the PRIMARY monitor's work area,
     narrowed for an auto-hiding taskbar) -- `startup`
  2. once the window is shown, for the monitor it opened on -- `refit`
  3. from the dialog's MOVE_CB, whenever it crosses onto another monitor --
     `refit` again; a rect equal to the last one returns at once, because
     MOVE_CB fires on every mouse-move sample of a drag

Updating MAXSIZE can't shrink a window that is already too tall for a new,
shorter monitor (Windows only consults it on the next resize or maximize), so
an overflowing window is clamped, or restored and re-maximized when maximized.
That path needs a second, shorter monitor to verify by hand.

### `core.ui.monitorfit:startup(iup)`

The startup work area and sizes, before the window exists.

**Parameters**

- `iup` `table`

**Returns**

- `table`: `{ work_w, work_h, taskbar, maxsize, minsize }`

### `core.ui.monitorfit:new(opts)`

**Parameters**

- `opts` `table`: `{ iup, dialog, ffi }`; `ffi` is `core.classes.IupFFI`
  (or nil: then only `apply` works, `refit` does nothing)

### `core.ui.monitorfit:apply(rect)`

Size the window for a monitor work rect.

**Parameters**

- `rect` `table`: `{ left, top, right, bottom }`

**Returns**

- `string`: what it did: `"same"`, `"sized"`, `"clamped"` or `"remaximized"`

### `core.ui.monitorfit:suspend(on)`

Stop fitting while the window is fullscreen, where it covers the whole monitor and
the taskbar on purpose: the ceiling would hold it short, and a move would "clamp" it.

Lifts the ceiling on the way in and fits the window again on the way out.

**Parameters**

- `on` `boolean`

### `core.ui.monitorfit:refit()`

Size the window for the monitor it is on now (asks MonitorFromWindow, not
the position, so where its origin lands doesn't matter).

No-op before the
window is mapped or without FFI.


[← API Reference](API-Reference)
