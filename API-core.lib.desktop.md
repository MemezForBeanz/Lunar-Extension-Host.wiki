# core.lib.desktop

Desktop geometry: work area and Windows taskbar state.

`SPI_GETWORKAREA` (what IUP exposes as the SCREENSIZE global) is the right
answer for a *docked* taskbar -- the shell subtracts the bar and a maximized
window lands above it.

It is the WRONG answer for an AUTO-HIDE taskbar. When auto-hide is on the shell
reserves nothing, so the work area equals the whole screen; a maximized window
fills the display and the bar slides out ON TOP of its bottom edge whenever the
pointer goes near. No resize event is raised, because nothing about the work
area changed -- which is exactly why the app "doesn't react" when the taskbar
comes up, and why the status bar ends up underneath it.

Windows only tells you this through the shell app-bar API, so that is what this
module calls:
  * `ABM_GETSTATE`      -> is the taskbar auto-hide / always-on-top?
  * `ABM_GETTASKBARPOS` -> which edge it is docked to, and how thick it is.

Everything is best-effort: without LuaJIT FFI (or on a future Windows that
refuses the call) `taskbar()` reports `available = false` and callers fall back
to the plain work area, which is the old behaviour.

### `workArea()`

The shell work area in pixels (screen minus any DOCKED taskbar).

**Returns**

- `number`: width
- `number`: height

### `taskbar()`

Taskbar state.

**Returns**

- `table`: `{ available, autohide, edge, thickness }` where `edge` is one of
  `"left"|"top"|"right"|"bottom"` and `thickness` is its size in pixels along
  the docked axis. `available` is false when the shell could not be queried.

### `usableArea(fallback_w, fallback_h)`

Area a window should occupy: the shell work area.

An AUTO-HIDE taskbar is deliberately NOT subtracted. It is tempting to reserve
its thickness so it can never overlap the UI, but that leaves a permanent dead
strip of desktop below a "maximized" window -- visibly not full screen, which is
worse than the problem it solves. Windows itself lets an auto-hide bar float
over maximized windows; every other application behaves this way, and the bar is
hidden except while the user is deliberately pointing at it.

The taskbar info is still returned, because it is worth reporting in the
diagnostics and a caller may want to make a different trade-off.

**Parameters**

- `fallback_w` `number`: used when the shell cannot be queried
- `fallback_h` `number`

**Returns**

- `number`: width
- `number`: height
- `table`: the `taskbar()` info, for diagnostics

### `monitorWorkArea(hwnd)`

Work area of the monitor that a given window is currently on.

`SPI_GETWORKAREA` (IUP SCREENSIZE) only reports the PRIMARY monitor. On a
machine with a 1080-tall primary and a 768-tall secondary, `WORK_H = 1080`
and `MAXSIZE = 1120` -- Windows allows the window to be 1120px tall on a
768px screen, so the status bar overflows below the screen edge and is
invisible.  This function is the fix: it resolves the monitor the window is
ACTUALLY ON via `MonitorFromWindow` and returns that monitor's work rect.

`GetMonitorInfo` returns physical pixels, the same space `RASTERSIZE` and
`MAXSIZE` use, so no DPI conversion is needed here.  (The manifest declares
PerMonitorV2, which means Windows never scale-lies to the process.)

cbSize MUST be set before calling `GetMonitorInfoA` or the function returns
FALSE silently -- it is a versioned struct and 0 signals "unknown version".

**Parameters**

- `hwnd` `cdata`: A `void*` HWND from `IupFFI.getptr(p, "HWND")`.

**Returns**

- `table|nil`: `{ left, top, right, bottom }` of the work rect,
  or `nil` when FFI / the call is unavailable (callers fall back to the
  startup-computed primary-monitor values).

### `rectEq(a, b)`

Whether two work-area rects describe the same monitor geometry.

Used by the MOVE_CB guard in main.lua: MOVE_CB fires on every mouse-move
sample during a drag, so attribute writes must be gated on an actual change.

**Parameters**

- `a` `table|nil`: `{ left, top, right, bottom }`
- `b` `table|nil`

**Returns**

- `boolean`

### `windowFit(rect)`

Compute the IUP MAXSIZE and MINSIZE attribute strings for the main dialog
based on a monitor work-area rect.

The `+40` slack in MAXSIZE is REQUIRED -- a maximised window on Windows 10/11
deliberately extends beyond the work area by the invisible resize border on
every side.  Capping at exactly `work_h` would forbid that expansion and the
window would maximise to slightly less than the screen.

A MINSIZE taller than the work area is unsatisfiable: the window cannot
shrink to fit, so its bottom is forced off-screen.  MIN_H is clamped to
`work_h - 80` (leaving a little slack) rather than asserting 500 blindly.

**Parameters**

- `rect` `table`: `{ left, top, right, bottom }` work-area rect in physical px

**Returns**

- `table`: `{ maxsize, minsize, min_w, min_h, work_w, work_h }`

### `roundWindow(iup, dialog)`

Ask Windows 11 to round a borderless window's corners and give it a shadow.

Does nothing on anything else: the window just stays square.

**Parameters**

- `iup` `userdata`
- `dialog` `userdata`: a mapped dialog


[← API Reference](API-Reference)
