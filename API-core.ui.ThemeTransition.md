# core.ui.ThemeTransition

The fade between two themes.

Rewriting every widget's colours once per frame is not an option: one theme pass
walks the whole tree. So this fades a picture instead. The window is captured and
laid over itself in the dialog's compositor, the theme changes once underneath it,
and the picture fades away. Every colour in the window appears to move together,
and each frame costs one layer alpha change.

Pressing again mid-fade keeps what is on screen: the half-faded picture stays over
a fresh capture, and the new picture fades from there, so nothing jumps.

With motion off, or where there is no compositor or capture, the theme just changes.

### `core.ui.themetransition:new(opts)`

**Parameters**

- `opts` `table`
  - `opts.compositor` `function`: `fn() -> manager|nil`
  - `opts.motion` `table`: `core.classes.MotionDirector`

### `core.ui.themetransition:busy()`

Is a fade on screen?

### `core.ui.themetransition:settle()`

End any fade now and show the live window.

### `core.ui.themetransition:run(paint)`

Change the theme, faded where it can be.

**Parameters**

- `paint` `function`: does the switch; called exactly once, before this returns


[← API Reference](API-Reference)
