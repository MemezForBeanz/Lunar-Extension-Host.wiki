# core.classes.Extension

Base class for application extensions (plugins).

Extensions may inherit from this class or use a plain table with the same API.

**Lifecycle:**

 1. `ExtensionManager` injects `self._ctx` (the `HostAPI`) and `self._iup` before `register()`.
 2. `register(ctx)` — called once; set up tabs, menus, hooks.
 3. `shutdown()` — called on unload/reload; clean up resources.

**Convenience methods** (delegate to the `HostAPI` in `self._ctx`, recording this
extension as the owner so everything is torn down precisely on unload/reload):

  * `self:addTab(title, widget[, opts])` — append a tab to the main tab strip
  * `self:addMenuItem(title, callback[, target])` — add item to File/Help/Extensions
  * `self:addTimer({time, action, run})` — create an owned timer (auto-destroyed)
  * `self:addStatusElement(widget[, opts])` — add an owned status-bar element
  * `self:onReady(fn)` — run `fn` after the window is shown
  * `self:log(msg)` — post a message to the status bar

`self.dir` is the extension's own folder (set before `register` runs), for
files it ships with it; an org pack's extensions live outside the app folder.

`ctx` is a `HostAPI` instance. See `core.classes.HostAPI` for the full surface:
`ctx.iup`, `ctx.app{title,version,dir}`, `ctx.settings`, `ctx.subprocess`,
`ctx.tabs`, `ctx.ext_menu`, plus the methods above.

Reusable UI building blocks are available as `ctx.ui`:

  * `ctx.ui.ContextMenu` — declarative right-click popup menus
  * `ctx.ui.ReorderableList` — multi-select list with drag-to-reorder
  * `ctx.ui.CheckList` — scrollable checkbox + selectable-label browser
  * `ctx.ui.SettingsView` — register sections via `ctx:addSettings`

### `core.classes.extension:addTool(spec)`

Register an MCP tool owned by this extension.

**Parameters**

- `spec` `table`: MCP tool specification (see docs/mcp.md)

**Returns**

- `table|nil`: handle, or nil and an error

### `core.classes.extension:removeTool(handle)`

Remove an owned MCP tool.

**Parameters**

- `handle` `table`: tool handle

**Returns**

- `boolean`: removed

### `core.classes.extension:mcpTransport()`

Return the active MCP transport.

**Returns**

- `string|nil`: "stdio", "http", or nil

### `core.classes.extension:initialize([name="Unnamed Extension"[, version="0.0"]])`

Create a new Extension with the given name and version.

Both fields are used for display (Help menu version info, status bar prefix).

**Parameters**

- `name` `string`: Human-readable extension name.
- `version` `string`: Semantic version string.

### `core.classes.extension:register(ctx)`

Called when the extension is loaded.

`ctx` (a `HostAPI`) provides access to the host.
Override in subclasses. The host calls this once after injecting `self._ctx` and
`self._iup`. Use the convenience methods (`addTab`, `addMenuItem`, etc.) to register
UI; they record ownership so everything is torn down automatically on unload.

**Parameters**

- `ctx` `HostAPI`: The host API context.

### `core.classes.extension:shutdown()`

Called when the extension is being unloaded (e.g.

on reload).
Override in subclasses to clean up resources. Tabs, menu items, and timers
added through the convenience methods are removed automatically by the host;
only custom teardown (closing handles, cancelling network calls, etc.) belongs here.

### `core.classes.extension:addTab(title, widget[, opts])`

Add a tab to the main tab strip.

Returns the widget handle.
`opts` is forwarded to `HostAPI:addTab` (e.g. side-padding and max-width centering).

**Parameters**

- `title` `string`: Tab title shown in the tab strip.
- `widget` `ihandle`: The IUP widget to display in the tab body.
- `opts` `table`: Optional layout options passed to `HostAPI:addTab`.

**Returns**

- `ihandle`: The widget handle (same as `widget`).

### `core.classes.extension:addMenuItem(title, callback[, target="extensions"])`

Add an item to a top-level menu.

Returns the menu item handle.
`target` selects the menu: `"file"`, `"help"`, or `"extensions"` (default).

**Parameters**

- `title` `string`: Menu item title shown to the user.
- `callback` `function`: Called when the item is activated.
- `target` `string`: Which top-level menu to append to.

**Returns**

- `ihandle`: The IUP menu item handle.

### `core.classes.extension:addTimer(opts)`

Create a timer owned by this extension (auto-destroyed on unload).

Returns the IUP timer handle so the caller can start/stop it via `RUN`.
`opts` is a table with `{ time = <ms>, action = <fn>, run = <bool> }`.

**Parameters**

- `opts` `table`: Timer options: `time` (interval in ms), `action` (callback), `run`.

**Returns**

- `ihandle`: The IUP timer handle.

### `core.classes.extension:startJob(opts)`

Run a tool as a JSON-lines job owned by this extension (`HostAPI:startJob`).

Unloading the extension cancels the job and ends the tool.

**Parameters**

- `opts` `table`: `core.lib.ProcessJob.start` options

**Returns**

- `table|nil`: the job, or `nil` and why it could not start
- `string|nil`: error

### `core.classes.extension:spawn(opts)`

Start a process owned by this extension (`HostAPI:spawn`).

Unloading the extension ends the process and everything it started.

**Parameters**

- `opts` `table`: `{ argv, cwd, env, stdin }`

**Returns**

- `userdata|nil`: the process, or `nil` and why it could not start
- `string|nil`: error

### `core.classes.extension:onReady(fn)`

Run a function once the main window is shown and all widgets are mapped.

**Parameters**

- `fn` `function`: Zero-argument callback to invoke when the window is ready.

### `core.classes.extension:animate(spec)`

Animate a value over time, following the Carbon motion system.

See `HostAPI:animate` for the full `spec` field list, and `docs/motion.md` for
the duration tokens and easing curves to pick from.

Prefer this over `ctx:animate` for the same reason as every other wrapper here:
it files the animation under this extension, so unloading or reloading cancels
anything still in flight. Without an owner, a 60 Hz frame callback outlives the
widgets it writes to and keeps poking handles the host has already destroyed.

When motion is disabled, `on_frame` is called once with the final value and
`on_done(true)` follows, both synchronously -- so this is always safe as the only
way a property reaches its destination.

**Parameters**

- `spec` `table`: Animation specification (see `HostAPI:animate`).

**Returns**

- `table|nil`: Handle with `cancel()`, `finish()` and `done()`.

### `core.classes.extension:motion()`

Return the shared animation scheduler (`core.classes.MotionDirector`).

Use `Extension:animate` for ordinary animation; this is for the cases that need
the director itself, such as checking `enabled()` before doing expensive work
whose only purpose is animation.

**Returns**

- `MotionDirector|nil`: The shared director.

### `core.classes.extension:registerPageTransition(name, def)`

Add a tab page transition kind, filed under this extension (removed when it
unloads).

See `HostAPI:registerPageTransition` and docs/motion.md.

**Parameters**

- `name` `string`: the kind's name
- `def` `table`: `{ label, frame = function(t, ctx) return outgoing, incoming end, role }`

**Returns**

- `boolean|nil`: true, or nil and why

### `core.classes.extension:addSettings(category, opts)`

Register a settings section in the centralized Settings view.

See `HostAPI:addSettings` for the full option set (title, fields, callbacks).

**Parameters**

- `category` `string`: Display category for this settings section.
- `opts` `table`: Section definition passed to `HostAPI:addSettings`.

### `core.classes.extension:addShortcut(key, fn)`

Register a dialog-level keyboard shortcut owned by this extension.

`key` is an IUP key code (e.g. `iup.K_cA`); `fn` should return a truthy value
to consume the key event. The shortcut is automatically removed on unload.
See `HostAPI:registerShortcut`.

**Parameters**

- `key` `string`: IUP key code string (e.g. `"K_cA"`).
- `fn` `function`: Handler; return truthy to consume the key.

### `core.classes.extension:addStatusElement(widget[, opts])`

Add a widget to the status bar.

Elements are tab-scoped unless `opts.persistent` is `true`.
See `HostAPI:addStatusElement` for ordering, padding, tooltip, and click callback options.

**Parameters**

- `widget` `ihandle`: The IUP widget to place in the status bar.
- `opts` `table`: Options: `persistent`, `order`, `padding`, `tooltip`, `onclick`.

**Returns**

- `ihandle`: The widget handle.

### `core.classes.extension:addStatusWidget(widget)`

Backward-compatible tab-scoped status-widget helper.

Equivalent to `addStatusElement(widget)` with no extra options.

**Parameters**

- `widget` `ihandle`: The IUP widget to place in the status bar.

### `core.classes.extension:addRoute(action, fn)`

Register a route handler for a Lunar routing action.

Delegates to `HostAPI:registerRouteHandler`. See the routing guide for action format.

**Parameters**

- `action` `string`: The action name (e.g. `"open_build"`).
- `fn` `function`: Handler function called with the route payload.

### `core.classes.extension:setRouteSerializer(fn)`

Register a route serializer for this extension.

Delegates to `HostAPI:registerRouteSerializer`.

**Parameters**

- `fn` `function`: Serializer function that produces a route payload.

### `core.classes.extension:notify(spec)`

Post a Carbon toast notification owned by this extension.

The toast is dismissed automatically when this extension is unloaded,
exactly like animations scheduled through `Extension:animate`.

See `HostAPI:notify` for the full `spec` field list.

**Parameters**

- `spec` `table`: `{ title, body, kind, timeout }` (see `HostAPI:notify`)

### `core.classes.extension:log(msg)`

Post a message to the host status bar, prefixed with the extension name.

**Parameters**

- `msg` `string`: The message to display.

### `core.classes.extension:getLogger([name])`

Return a namespaced application logger (console + rotated log file).

Defaults the namespace to this extension's name. Distinct from `log()` above,
which posts to the status bar. Delegates to the host; falls back to
`core.lib.log` directly for context-less or plain-table extensions.

**Parameters**

- `name` `string`: Logger namespace; defaults to `self.name`.

**Returns**

- `table`: Logger object with `info`, `warn`, `error` methods.


[← API Reference](API-Reference)
