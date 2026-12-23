# ui.ViewLayout

Remembered shell visibility, animated by the host's shared motion director.

### `Layout:setBudget(fn)`

Say what to recompute when the status bar's height changes: the page's height cap
comes from it, and the page can't grow into space the cap doesn't allow.

**Parameters**

- `fn` `function`

### `Layout:setRoom(fn)`

Say how tall the terminal may be: `fn()` returns the height the panes above leave
(nil when unknown).

The terminal keeps its own minimum.

**Parameters**

- `fn` `function`

### `Layout:setImmersive(on[, opts])`

Hide every part of the shell, animated like the bars, or bring it back.

Session state:
nothing is saved, and the bars and terminal keep their own settings throughout.

**Parameters**

- `on` `boolean`
- `opts` `table`: `on_frame(hidden)` runs inside each frame's layout batch, from 0
  (all shown) to 1 (all hidden), so a page can move its own parts with the shell; `on_done()`


[← API Reference](API-Reference)
