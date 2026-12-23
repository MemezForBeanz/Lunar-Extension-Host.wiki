# core.ui.StatusIcon

Theme-aware status indicator widget backed by `core.ui.VectorIcon`.

Maps nine semantic state names (e.g. `"db_ok"`, `"build_error"`, `"upd_get"`) to
source SVG files and semantic color roles so icons recolor live on every theme
switch.  Public API is identical to the retired PNG-based version — all existing
call sites work unchanged.

When LuaJIT FFI or the `svgicon` C bridge is unavailable (`VectorIcon.available`
is `false`) a transparent no-op stub is returned so callers never error.

**State names** (pass to `set` / `startSpinState`):
`db_ok`, `db_alert`, `db_error`, `upd_complete`, `upd_get`, `upd_check`,
`upd_now`, `build_ok`, `build_warn`, `build_skip`, `build_error`.

### `new(iup[, opts])`

Create a new StatusIcon.

**opts fields:**

* `dir` `string` — absolute path to the source SVG folder (`assets/Icons`).
* `size` `number` (default `20`) — icon square size in pixels.
* `tip` `string` *(optional)* — initial tooltip text.
* `state` `string` *(optional)* — initial state name (one of the state names listed in the module description).

**Parameters**

- `iup` `userdata`: The IUP library reference.
- `opts` `table`: Construction options (see above).

**Returns**

- `StatusIcon`: New instance (or a no-op stub when `VectorIcon.available` is `false`).

### `widget()`

Return the IUP label widget to add to a layout.

**Returns**

- `userdata`: IUP label handle.

### `imageHandle(iup, dir, basename[, size=20])`

Register a static icon image handle for use outside a widget (e.g.

a list's per-row `IMAGEid`).
Colors are resolved from the **current** theme at call time; request a fresh handle after a
theme switch if live recoloring is needed.  Returns `nil` when VectorIcon is unavailable or
`basename` is not a known state name.

**Parameters**

- `iup` `userdata`: The IUP library reference.
- `dir` `string`: Absolute path to the source SVG folder.
- `basename` `string`: State name (e.g. `"build_ok"`).
- `size` `number`: Square render size in pixels.

**Returns**

- `string|nil`: IUP image handle name, or `nil` on failure.

### `set(basename[, tooltip])`

Switch the displayed icon to a named state and optionally update the tooltip.

Missing states or missing SVG files are ignored gracefully.
The icon remains theme-aware and recolors on future theme switches.

**Parameters**

- `basename` `string`: State name (e.g. `"db_ok"`, `"build_error"`).
- `tooltip` `string`: New tooltip text; `nil` leaves the current tooltip unchanged.

**Returns**

- `StatusIcon`: `self` for chaining.

### `setTooltip(text)`

Update the hover tooltip text.

**Parameters**

- `text` `string`: New tooltip string.

**Returns**

- `StatusIcon`: `self` for chaining.

### `startSpin([tooltip])`

Begin a continuous rotation animation using the generic `in-progress.svg` spinner glyph.

Switches to the spinner icon and starts rotating it at 12 fps clockwise.
Call `stopSpin` to stop and settle on a final state.

**Parameters**

- `tooltip` `string`: Tooltip shown while spinning.

**Returns**

- `StatusIcon`: `self` for chaining.

### `startSpinState(basename[, direction[, tooltip]])`

Spin a specific named state icon in place (without switching to the generic spinner glyph).

Useful for animating a semantic icon — e.g. the update icon while a check is in flight.

**Parameters**

- `basename` `string`: State name whose SVG file is used as the spinning glyph.
- `direction` `string`: `"ccw"` for counter-clockwise; default is clockwise.
- `tooltip` `string`: Tooltip shown while spinning.

**Returns**

- `StatusIcon`: `self` for chaining.

### `stopSpin([finalState[, tooltip]])`

Stop spinning and optionally settle on a final state.

**Parameters**

- `finalState` `string`: State name to switch to after stopping (e.g. `"build_ok"`).
- `tooltip` `string`: Tooltip text after stopping.

**Returns**

- `StatusIcon`: `self` for chaining.

### `isSpinning()`

Return whether the spinner is currently running.

**Returns**

- `boolean`: `true` while a spin animation is active.


[← API Reference](API-Reference)
