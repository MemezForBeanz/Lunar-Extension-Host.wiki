# core.ui.VectorIcon

Runtime SVG vector icon library backed by NanoSVG, replacing the offline PNG pipeline.

Each SVG is parsed once and cached for the process's lifetime; every (size, color,
rotation) combination is rasterized on demand and cached separately.  No baked
frames, no fixed size, no offline tooling: any size/color/angle is available at
runtime and repeats are free.

`VectorIcon.available` is `false` when LuaJIT FFI, the `svgicon` C bridge, or the
NanoSVG struct layout doesn't match what the host was compiled with; callers must
check this flag before use and provide their own fallback.

**One-shot usage** (e.g. a list's per-row `IMAGEid`):

    local VectorIcon = require("core.ui.VectorIcon")
    local handle = VectorIcon.imageHandle(iup, { path = P, size = 20, color = "#24a148" })
    iup.SetAttributeId(list, "IMAGE", row, handle)

**Stateful widget usage** (bound to a label):

    local icon = VectorIcon.new(iup, { path = P, size = 24, color = "#0f62fe" })
    hbox:append(icon:widget())
    icon:setColor("#da1e28")
    icon:setRotation(45)
    icon:spin(12)            -- begin continuous rotation at 12 fps
    icon:stopSpin("#24a148") -- stop and settle on a color

### `roleColor(role)`

Resolve a semantic color role to a `"#RRGGBB"` hex color from the active theme palette.

Falls back to Carbon-equivalent colors when no theme has been applied yet or
`ThemeReactor` is unavailable.

Supported roles: `"success"`, `"warning"`, `"error"`, `"info"`, `"neutral"`, `"accent"`.

**Parameters**

- `role` `string`: Semantic role name.

**Returns**

- `string`: `"#RRGGBB"` hex color string.

### `bindThemeManager(tm)`

Wire the single shared `ThemeManager` `onApply` hook via `ThemeReactor`.

Idempotent; safe to call from multiple modules or multiple times with the same manager.
All `VectorIcon` instances registered with `ThemeReactor` will recolor on each theme switch.

**Parameters**

- `tm` `table`: `ThemeManager` instance.

### `imageHandle(iup, opts)`

Render (or retrieve from cache) an SVG icon and return its IUP image handle name.

The handle is suitable for any IUP attribute that accepts an image handle name
(e.g. a widget's `IMAGE`, or a list's per-row `IMAGEid`).
Returns `nil, reason` on failure; never raises.

**opts fields:**

* `path` `string` *(required)* — absolute path to the source `.svg` file.
* `size` `number` (default `20`) — square render size in pixels.
* `color` `string` (default `"#525252"`) — `"#RRGGBB"` fill/stroke override.
* `rotation` `number` (default `0`) — clockwise rotation in degrees.
* `scale` `number` (default `1.0`) — zoom factor within the canvas.
* `offsetX`, `offsetY` `number` (default `0`) — pixel nudge from the centered position.

**Parameters**

- `iup` `userdata`: The IUP library reference.
- `opts` `table`: Render options (see above).

**Returns**

- `string|nil`: IUP image handle name on success, or `nil` on failure.
- `string|nil`: Error reason string on failure.

### `releasePath(iup, path)`

Release generated animation frames after their owner's LRU evicts them.

**Parameters**

- `iup`
- `path`

### `logoHandle(iup, path[, height=20])`

Render a multi-colour SVG or PNG (an org logo) at a fixed height, keeping its own
colours and aspect ratio, and return its IUP image handle name.

Unlike `imageHandle` this never recolours, so it parses its own copy of the
file rather than sharing the icon cache (whose images get recoloured).

**Parameters**

- `iup` `userdata`: The IUP library reference.
- `path` `string`: Absolute path to the `.svg` file.
- `height` `number`: Height in pixels; width follows the aspect ratio.

**Returns**

- `string|nil`: IUP image handle name, or `nil` on failure.
- `string|nil`: Error reason on failure.

### `new(iup[, opts])`

Create a new stateful VectorIcon bound to an `iup.label` widget.

Accepts all opts from `imageHandle`, plus:

* `role` `string` — semantic color role (`"success"`, `"warning"`, etc.); resolved
  from the active theme instead of a fixed hex color.  Ignored if `color` is also given.
  Role-bound icons recolor automatically on every theme switch.
* `tip` `string` *(optional)* — initial tooltip text.

**Parameters**

- `iup` `userdata`: The IUP library reference.
- `opts` `table`: Construction options (see above and `imageHandle`).

**Returns**

- `VectorIcon`: New stateful icon instance.

### `widget()`

Return the IUP label widget to add to a layout.

**Returns**

- `userdata`: IUP label handle.

### `refresh()`

Re-render from the current state and apply the image to the bound label.

The render cache makes repeats free. Setters below call this automatically;
callers rarely need to invoke it directly.

**Returns**

- `VectorIcon`: `self` for chaining.

### `setPath(path)`

Switch to a different source SVG file and refresh.

**Parameters**

- `path` `string`: Absolute path to the new `.svg` file.

**Returns**

- `VectorIcon`: `self` for chaining.

### `setColor(hex)`

Set a fixed hex fill/stroke color and refresh.

Clears any bound role; the icon will no longer recolor on theme switches.

**Parameters**

- `hex` `string`: `"#RRGGBB"` hex color string.

**Returns**

- `VectorIcon`: `self` for chaining.

### `setRole(role)`

Bind the icon to a semantic color role and refresh.

The icon will recolor automatically on every future theme switch via `_onThemeApply`.

**Parameters**

- `role` `string`: Semantic role name (e.g. `"success"`, `"error"`, `"accent"`).

**Returns**

- `VectorIcon`: `self` for chaining.

### `setSize(size)`

Set the render size and refresh.

Also updates the label's `RASTERSIZE` so layout space is reserved immediately.

**Parameters**

- `size` `number`: New square pixel size.

**Returns**

- `VectorIcon`: `self` for chaining.

### `setRotation([degrees=0])`

Set the clockwise rotation in degrees and refresh.

**Parameters**

- `degrees` `number`: Rotation angle.

**Returns**

- `VectorIcon`: `self` for chaining.

### `setScale([zoom=1.0])`

Set the zoom scale within the canvas and refresh.

**Parameters**

- `zoom` `number`: Scale factor (`1.0` = fit to canvas exactly).

**Returns**

- `VectorIcon`: `self` for chaining.

### `setOffset([x=0[, y=0]])`

Set a pixel nudge from the centered position and refresh.

An optical-alignment escape hatch for pixel-perfect placement next to text.

**Parameters**

- `x` `number`: Horizontal pixel offset.
- `y` `number`: Vertical pixel offset.

**Returns**

- `VectorIcon`: `self` for chaining.

### `setIcon([path[, color]])`

Switch path and fixed color together in one refresh.

Clears any bound role (this is an explicit fixed color, equivalent to `setColor`).

**Parameters**

- `path` `string`: Absolute path to the new `.svg` file; `nil` keeps the current path.
- `color` `string`: `"#RRGGBB"` hex color; `nil` keeps the current color.

**Returns**

- `VectorIcon`: `self` for chaining.

### `setIconRole([path[, role]])`

Switch path and semantic role together in one refresh.

The icon stays theme-aware and recolors on future theme switches.
Used by `StatusIcon` for its state transitions.

**Parameters**

- `path` `string`: Absolute path to the new `.svg` file; `nil` keeps the current path.
- `role` `string`: Semantic role name; `nil` keeps the current role.

**Returns**

- `VectorIcon`: `self` for chaining.

### `setTooltip(text)`

Update the hover tooltip text.

**Parameters**

- `text` `string`: New tooltip string.

**Returns**

- `VectorIcon`: `self` for chaining.

### `spin([fps=12[, tooltip[, direction]]])`

Begin a continuous rotation animation.

Safe to call while already spinning (no-op). Optionally sets the tooltip first.

**Parameters**

- `fps` `number`: Target visual update rate (frames per second).
- `tooltip` `string`: Tooltip shown while spinning.
- `direction` `string`: `"ccw"` for counter-clockwise; default is clockwise.

**Returns**

- `VectorIcon`: `self` for chaining.

### `stopSpin([finalPathOrColor[, colorOrTooltip[, tooltip]]])`

Stop spinning and optionally settle on a final path/color/tooltip.

Rotation resets to 0 so the settled glyph renders upright.

Overload forms:

* `stopSpin()` — stop and re-render at rotation 0.
* `stopSpin(color, tip?)` — stop and apply a new fixed hex color.
* `stopSpin(path, color, tip?)` — stop, switch path, and apply a new fixed color.

**Parameters**

- `finalPathOrColor` `string`: Hex color `"#RRGGBB"` or an absolute SVG path.
- `colorOrTooltip` `string`: Hex color (when `finalPathOrColor` is a path) or tooltip.
- `tooltip` `string`: Tooltip string (when both path and color are given).

**Returns**

- `VectorIcon`: `self` for chaining.

### `isSpinning()`

Return whether the spinner is currently running.

**Returns**

- `boolean`: `true` while a spin animation is active.

### `rasterize(src, w, h)`

Rasterize an SVG (inline markup, or a file path) to straight RGBA pixels, fitted and
centred in a w x h box, keeping its own colours; for textures (core.ui.Background).

**Parameters**

- `src`
- `w`
- `h`

**Returns**

- `string|nil`: w * h * 4 bytes, w, h


[← API Reference](API-Reference)
