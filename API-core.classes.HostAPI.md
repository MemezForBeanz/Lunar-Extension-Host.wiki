# core.classes.HostAPI

The surface the application host exposes to extensions.

A single `HostAPI` instance is created by the host (`main.lua`) and handed to
every extension's `register(ctx)` call as `ctx`. It is the ONLY thing an
extension needs in order to integrate with the application: add tabs, add menu
items, post status, register settings, routes and shortcuts, schedule work for
after the window is shown, and own timers that are cleaned up automatically on
unload.

### Why this exists

* Tabs added during extension load happen BEFORE the dialog is shown. Calling
  `iup.Map()` on a tab at that point — before the dialog owns a native window —
  corrupts dynamically-populated children (e.g. a scrollbox that later has rows
  appended).
* Extensions frequently need to run setup that requires fully-mapped widgets
  (populating lists, selecting defaults). `HostAPI:onReady` provides a reliable
  post-show hook instead of fragile ad-hoc timers.

### Ownership

Every registration takes an optional `owner` value - by convention the extension
table itself. The host records what each owner created and removes all of it in
`HostAPI:removeOwned`, which the `core.classes.ExtensionManager` calls on unload
and reload. Registrations made without an owner belong to a shared default owner
and live for the lifetime of the process.

### Fields (read-only for extensions)

### `core.classes.hostapi:addTool(spec, owner)`

Register an owned MCP tool.

Requires the manifest capability "mcp".

**Parameters**

- `spec` `table`: name, description, input_schema, access and handler
- `owner` `table`: registered extension (required, as for `addRoute`)

**Returns**

- `table|nil`: opaque handle, or nil and an error

### `core.classes.hostapi:removeTool(handle, owner)`

Remove an MCP tool owned by this extension.

**Parameters**

- `handle` `table`: tool handle
- `owner` `table`: registered extension

**Returns**

- `boolean`: removed

### `core.classes.hostapi:mcpTransport()`

Return the active MCP transport.

**Returns**

- `string|nil`: "stdio", "http", or nil

### `core.classes.hostapi:openDatabase(name, owner)`

Open a cached local database owned by an extension declaring "database".

Returns db or nil,error. name is a simple filename stem, never a path.

**Parameters**

- `name`
- `owner`

### `core.classes.hostapi:dataDir(owner)`

The folder an extension keeps files in, beside its databases.

Requires "database".

**Parameters**

- `owner` `table`: owning extension

**Returns**

- `string`: the folder, which exists
- `nil`
- `string`: why

### `core.classes.hostapi:addRoute(method, path, handler, opts, owner)`

Mount an authenticated route under /ext/<manifest-id>.

Requires "http".
A trusted org pack extension declaring "http-public" may set `opts.public = true`.
Returns an opaque handle or nil,error. owner is required.

**Parameters**

- `method`
- `path`
- `handler`
- `opts`
- `owner`

### `core.classes.hostapi:fileResponse(root, relative, opts, owner)`

Create a file response for an extension declaring "http".

**Parameters**

- `root`
- `relative`
- `opts`
- `owner`

### `core.classes.hostapi:removeRoute(handle, owner)`

Remove this owner's HTTP route.

Returns false for another owner's handle.

**Parameters**

- `handle`
- `owner`

### `core.classes.hostapi:issueHttpToken(name, owner)`

Issue or replace a bearer token.

Requires headless mode and a trusted org
pack extension declaring "http-tokens".

**Parameters**

- `name` `string`: Token name, up to 64 letters, digits, underscores, dots or hyphens.
- `owner` `table`: Owning extension.

**Returns**

- `string`: Plaintext token, available only from this call.
- `nil`
- `string`: Error.

### `core.classes.hostapi:revokeHttpToken(name, owner)`

Revoke an issued bearer token.

Requires the same access as issueHttpToken.

**Parameters**

- `name` `string`: Token name.
- `owner` `table`: Owning extension.

**Returns**

- `boolean`: Whether the token was removed.

### `core.classes.hostapi:listHttpTokens(owner)`

List issued bearer tokens.

Requires the same access as issueHttpToken.

**Parameters**

- `owner` `table`: Owning extension.

**Returns**

- `table`: Records with name, issued_at (Unix seconds) and issuer, or an empty list when unavailable.

### `core.classes.hostapi:registerExtension(owner, manifest[, entry])`

Associate a validated manifest with an extension owner.

Called by the `core.classes.ExtensionManager` while loading an extension;
extensions do not call this themselves. Manifest ids must be unique across all
loaded extensions — a duplicate id is rejected instead of silently shadowing
the extension that claimed it first.

**Parameters**

- `owner` `table`: the extension table that owns the registration
- `manifest` `table`: a manifest validated by `core.lib.ExtensionManifest`
- `entry` `table`: the discovery entry; its `group` (the org pack's tool
  group) becomes the outer group of every tab the extension adds

**Returns**

- `boolean|nil`: `true` on success, `nil` on failure
- `string|nil`: error message when registration failed

### `core.classes.hostapi:getManifest(owner_or_id)`

Look up a loaded extension's manifest.

**Parameters**

- `owner_or_id` `table|string`: the owning extension table, or its manifest id

**Returns**

- `table|nil`: the manifest, or `nil` when the extension is not loaded

### `core.classes.hostapi:listLoadedExtensions()`

List the manifests of every loaded extension, sorted by display name.

**Returns**

- `{table,...}`: manifest tables

### `core.classes.hostapi:setStatus(msg)`

Update the status bar text.

**Parameters**

- `msg` `string`: message to display

### `core.classes.hostapi:getLogger([name="extension"])`

Return a namespaced application logger for an extension.

Messages fan out to the host's console and rotated log file, are level-filtered,
and pretty-print any table arguments.

**Parameters**

- `name` `string`: logger namespace

**Returns**

- `table`: a `core.lib.log` logger

### `core.classes.hostapi:setUpdateState(state[, tooltip])`

Update the bottom-bar software-update indicator.

**Parameters**

- `state` `string`: one of `"current"`, `"available"`, `"unavailable"`, `"ready"`
- `tooltip` `string`: overrides the default hover text for the state

### `core.classes.hostapi:notifyTreeChange([widget])`

Ask the host to (re)apply theming to a widget tree.

Extensions that build UI asynchronously (e.g. after an async repo scan) call this
so freshly created widgets are themed to match the active theme. It is a no-op
before the main window is shown, because the host themes everything at that point.

**Parameters**

- `widget` `userdata`: re-theme only this subtree; omit for the whole dialog

### `core.classes.hostapi:runAsync(fn[, cb])`

Run `fn` on the shared cooperative scheduler; `cb(ok, ...)` gets the result.

Use this for anything that talks to the network (for HTTP, `HostAPI:http` does
it for you). IUP timer actions and widget callbacks run on the UI thread, so a
blocking socket call inside one freezes the whole window.

The scheduler is single-threaded and cooperative: tasks resume on the main
thread during the pump, so touching IUP widgets from inside `fn` or `cb` is
safe. ONE pump timer is owned by the host and shared by every caller, rather
than each extension running its own; it only ticks while tasks are live.

Degrades to a synchronous call when copas is unavailable, so callers never need
a separate fallback path.

**Parameters**

- `fn` `function`: work to run
- `cb` `function`: completion callback receiving `pcall` results

**Returns**

- `boolean`: true when scheduled asynchronously

### `core.classes.hostapi:async()`

The shared `core.lib.async` module (copas bridge, `.http` transport, probeTcp).

**Returns**

- `table`: the async module

### `core.classes.hostapi:http(request, callback[, owner])`

Make an HTTP(S) request without blocking the window.

The request runs on the shared scheduler and `callback(res, err)` is called on
the UI thread when it finishes, so it may update widgets directly. HTTPS checks
the certificate chain and the host name unless the request says
`verify = "none"`. See `core.lib.http` for the request and response fields.

A non-2xx status is still a response (`res.ok` is false); `err` is set only
when there is no response at all. The callback is dropped if the owner unloads
first, or after `handle:cancel()`.

**Parameters**

- `request` `table`: `{ url, method, headers, body | json, timeout, verify, cafile, max_bytes, sink }`
- `callback` `function`: `callback(res, err)`
- `owner` `table`: owning extension

**Returns**

- `table`: a handle with `cancel()`

### `core.classes.hostapi:startJob(opts[, owner])`

Run a tool as a JSON-lines job owned by an extension.

Starts a `core.lib.ProcessJob` (see it for `opts` and the protocol) and drives
it from the shared job timer. Unloading the owner cancels the job, which ends
the tool and everything it started, and no callback runs against the unloaded
extension afterwards.

The job appears in Activity by itself, with its `progress` events and its result.
`opts.activity` adjusts that: a table of `title`, `tool` and `cancel` (`true` to offer
Cancel, which ends the tool, or a function of your own), a handle from
`HostAPI:activity` to report into, or `false` for background work the user didn't
ask for. Started during the owner's own `HostAPI:activity`, a job reports into that
rather than adding a second entry, and ending it stays yours to do.

**Parameters**

- `opts` `table`: `core.lib.ProcessJob.start` options (`argv`, `cwd`, `env`,
  `stdin`, `on_event`, `on_stderr`, `on_protocol_error`, `on_exit`, ...)
- `owner` `table`: owning extension

**Returns**

- `table`: the job (`cancel()`, `done()`, `result()`)
- `nil`
- `string`: why the tool could not be started

### `core.classes.hostapi:activity(spec[, owner])`

Show long-running work in Activity, the status bar's background-work surface.

Use this for work that doesn't go through `HostAPI:startJob`, which records itself.
Entries last for the session, and an unloading extension's are ended with it.

**Parameters**

- `spec` `table`: `title`, plus `cancel` (`fn()`) when the work can be stopped
  safely part way; without it no Cancel is offered. `tool` overrides the extension's
  name.
- `owner` `table`: owning extension. Passing it ties the entry to your tab;
  without it the entry belongs to the tab in front

**Returns**

- `table`: a handle: `:progress(done, total, message)`, `:finish(ok, summary)`
  where `ok` may also be `"cancelled"`, `:cancel()`, `:isRunning()`

### `core.classes.hostapi:spawn(opts[, owner])`

Start a process owned by an extension (the native `process` module).

Same options and handle as `process.spawn`: argv only, separate non-blocking
stdout/stderr, child-only `cwd`/`env`, optional `stdin`. Unloading the owner
closes the handle, which ends the process and everything it started. Use
`HostAPI:startJob` for tools that speak the JSON-lines protocol.

**Parameters**

- `opts` `table`: `{ argv, cwd, env, stdin }`
- `owner` `table`: owning extension

**Returns**

- `userdata`: the process (`read`, `poll`, `kill`, `pid`, `close`)
- `nil`
- `string`: why it could not be started

### `core.classes.hostapi:addLanguageServer(spec, owner)`

Contribute a language server (host API 4).

The only way a server reaches the
host: the built-in Lua and C servers use it too.

The manifest must declare the `language_server` capability. Nothing is started
here; the server starts when the first file it serves is opened, and it is
ended when the extension unloads. See `docs/language-servers.md`.

**Parameters**

- `spec` `table`
  - `spec.id` `string`: unique id: lowercase letters, digits, `.`, `_`, `-`
  - `spec.name` `string`: display name
  - `spec.languages` `{string,...}`: protocol language ids; the first is the default
  - `spec.extensions` `{string,...}`: file extensions, e.g. `{ ".py", ".pyi" }`
  - `spec.filenames` `{string,...}`: whole file names it also serves
  - `spec.language_ids` `table`: extension to language id, where not the default
  - `spec.root_markers` `{string,...}`: files that mark a project root
  - `spec.command` `function|table`: `fn(root) -> { argv, cwd, env } | nil, reason`.
  Return `nil` and a sentence when there is no server to run; it is shown to the user.
  - `spec.settings` `table`: the server's configuration
  - `spec.init_options` `table`: `initializationOptions`
- `owner` `table`: the extension

**Returns**

- `table`: the registered server
- `nil`
- `string`: why it was refused

### `core.classes.hostapi:findLanguageServer(spec)`

Find a language server's executable on this computer (host API 4): the path
the user set in Settings, then a copy shipped in Lunar's `servers/` folder,
then `PATH`.

Lunar never downloads one.

**Parameters**

- `spec` `table`: `id` (the server id, for the Settings path), `label`,
  `names` (executable names), optional `bundled` (paths under Lunar's folder)
  and `install` (a sentence saying how to get it)

**Returns**

- `string`: the executable
- `string`: `"settings"`, `"bundled"` or `"path"`
- `nil`
- `string`: a sentence to show the user

### `core.classes.hostapi:getSecret(owner, name)`

Read a secret (an API token, say) from the OS store: Windows Credential
Manager, or the desktop keyring on Linux.

Never put secrets in settings.

**Parameters**

- `owner` `table`: the extension
- `name` `string`: e.g. `"api-token"`

**Returns**

- `string`: the value
- `nil`
- `string`: `"not found"`, or why the store failed

### `core.classes.hostapi:setSecret(owner, name, value)`

Store (or replace) a secret in the OS store.

**Parameters**

- `owner` `table`: the extension
- `name` `string`
- `value` `string`

**Returns**

- `boolean`: true
- `nil`
- `string`: why it couldn't be stored

### `core.classes.hostapi:networkLogin(server, user, password[, remember=true[, check_path]])`

Sign in to a file server (`\\server`) with an account other than the desktop
login, e.g.

a separate file-server account. Remembered like Explorer's
"Remember my credentials", so `\\server\...` paths then work for every
program, including tools an extension runs. Test-connects before returning.
On Linux the share is mounted by the system instead; this returns why.

**Parameters**

- `server` `string`: e.g. `"fileserver"`
- `user` `string`: e.g. `"DOMAIN\\name"` or `"name"`
- `password` `string`
- `remember` `boolean`: keep it after signing out of Windows
- `check_path` `string`: a folder the account must be able to list for the
  sign-in to count (recommended: some servers accept any account as a guest)

**Returns**

- `boolean`: true
- `nil`
- `string`: why, in plain words

### `core.classes.hostapi:networkLogout(server)`

Forget a file-server sign-in made with `networkLogin`.

**Parameters**

- `server`

### `core.classes.hostapi:deleteSecret(owner, name)`

Delete a secret.

Deleting one that doesn't exist succeeds.

**Parameters**

- `owner` `table`: the extension
- `name` `string`

### `core.classes.hostapi:motion()`

The shared `core.classes.MotionDirector`.

Every animation in the application runs on this one scheduler, so extension
motion stays frame-locked with the host's and honours the user's motion
settings automatically. Prefer `HostAPI:animate` unless you need the
director's own methods (`enabled`, `cancel`, `finish`).

**Returns**

- `MotionDirector|nil`: the director, or `nil` if the host has none

### `core.classes.hostapi:setImmersive(on[, opts])`

Fullscreen for one page: the window covers its monitor and the shell around the page
(title bar, sidebar, status bar, terminal, tab strips, other panes) slides away on the
shared motion director, so it follows the motion switch and speed.

Without motion it
all happens at once.

`opts.page` is the page's widget, so its pane and tab strips go too. `opts.on_frame(hidden)`
runs in each frame's layout, from 0 (all shown) to 1 (all hidden), so the page can move its
own parts with the shell. `opts.on_exit()` runs when fullscreen ends some other way (the
page is closed or another page asks).

**Parameters**

- `on` `boolean`
- `opts` `table`: `page`, `on_frame`, `on_exit`

**Returns**

- `boolean`: true once the change has started
- `nil`
- `string`: why not

### `core.classes.hostapi:immersive()`

Is a page fullscreen now?

**Returns**

- `boolean`

### `core.classes.hostapi:animate(spec[, owner])`

Animate a value over time, following the Carbon motion system.

`spec` is passed through to `core.classes.MotionDirector:animate` -- see that
class for the full field list. The essentials:

  * `duration` in ms, or `distance` in px to derive a Carbon-correct duration
  * `curve` -- `"standard"` (default), `"entrance"` or `"exit"`
  * `style` -- `"productive"` (default) or `"expressive"`
  * `from`, `to` -- numeric endpoints
  * `on_frame(value, t)` -- called per frame; keep it cheap
  * `on_done(completed)` -- called once

The animation is tagged with the calling extension, so unloading it cancels
anything still in flight rather than leaving callbacks firing against destroyed
widgets.

**When motion is disabled** -- by the user, or by the OS reduce-motion setting --
`on_frame` is invoked once with the final value and `on_done(true)` follows,
both synchronously. So an animation is always safe to write as the only way a
property reaches its destination; there is no need to set the end state
separately or to branch on whether motion is on.

**Parameters**

- `spec` `table`: animation specification
- `owner` `table`: owning extension (defaults to the host)

**Returns**

- `table|nil`: handle with `cancel()`, `finish()` and `done()`

### `core.classes.hostapi:toasts()`

The shared `core.ui.Toast.ToastHost`, or `nil` if the host has none.

Prefer `HostAPI:notify` unless you need the host's own methods.

**Returns**

- `ToastHost|nil`

### `core.classes.hostapi:notify(spec[, owner])`

Post a Carbon toast notification.

The toast slides into the top-right corner of the main window, holds for
`spec.timeout` ms (or the `toast_enter` role's `hold` extra), then
dismisses itself. Clicking the close affordance dismisses immediately.
Multiple toasts stack vertically; when one leaves the others reflow.

`spec` fields:

  * `title`   -- *(required)* heading text (`heading-compact-01`)
  * `body`    -- *(optional)* secondary text (`body-compact-01`)
  * `kind`    -- `"error"` | `"success"` | `"warning"` | `"info"` (default)
  * `timeout` -- milliseconds before auto-dismiss; overrides the role default

The call is a silent no-op when there is no toast host or when window
creation fails -- callers never need to guard it.

**Parameters**

- `spec` `table`: notification specification (see above)
- `owner` `table`: owning extension (toasts are dismissed on unload)

### `core.classes.hostapi:pickFolder([opts])`

Show the themed, in-app folder picker and return the chosen folder.

Extensions should call this instead of `iup.filedlg{ DIALOGTYPE = "DIR" }`: the
native Win32 folder browser is shell-drawn and stays light under every Lunar dark
theme. This wrapper supplies the parent dialog and the theme hook, so the picker
always matches the active theme.

**Parameters**

- `opts` `table`: forwarded to `core.ui.FolderDialog.show`
  - `opts.title` `string`: dialog caption
  - `opts.value` `string`: folder to open at

**Returns**

- `string|nil`: selected absolute folder path, or `nil` if cancelled

### `core.classes.hostapi:workArea()`

The usable desktop area in pixels: the screen MINUS the taskbar.

SCREENSIZE is IUP's name for SPI_GETWORKAREA (see iupdrvGetScreenSize in
iupwin_info.c) -- the area a maximized window actually gets. FULLSIZE is the raw
panel size and INCLUDES the space behind the taskbar, so sizing against it makes
the app believe it has 40-60px of height (or width, on a side-docked taskbar)
that the shell will never give it. That is how the bottom of the UI ended up
underneath the taskbar. SCREENSIZE is therefore checked first and FULLSIZE is
only a fallback.

**Returns**

- `number`: width in pixels
- `number`: height in pixels

### `core.classes.hostapi:screenWidth()`

The primary monitor's width in pixels (falls back to 1920 if IUP can't say).

**Returns**

- `number`: screen width in pixels

### `core.classes.hostapi:scaleUi(px[, opts])`

Scale a pixel measurement that was authored against a 1920px-wide screen.

Hard-coded pixel sizes (`RASTERSIZE = "132x32"` and friends) are why several
panels look right on a desktop monitor but have buttons running off the edge or
overlapping their neighbours on a laptop: the pixels stay put while the space
around them shrinks. Feeding them through this keeps their proportion of the
screen instead.

The result is clamped: below `min_scale` controls stop being clickable, and
above `max_scale` they turn cartoonish on ultrawides.

**Parameters**

- `px` `number`: measurement authored at `base_width`
- `opts` `table`: options
  - `opts.base_width` `number`: reference screen width
  - `opts.min_scale` `number`: lower clamp
  - `opts.max_scale` `number`: upper clamp

**Returns**

- `number`: the scaled, rounded pixel value

### `core.classes.hostapi:addTab(title, widget[, owner[, opts]])`

Append a tab to the main tab strip.

Lifecycle-aware: the tab is mapped immediately only when the dialog is already
visible; otherwise mapping is deferred to `IupShow`. The tab is recorded against
`owner` and destroyed by `HostAPI:removeOwned` on unload or reload.

**Parameters**

- `title` `string`: tab title
- `widget` `userdata`: tab content
- `owner` `table`: owning extension (defaults to the shared host owner)
- `opts` `table`: layout options
  - `opts.side_padding` `number`: side pixels requested in addition to auto-centering
  - `opts.vertical_padding` `number`: top/bottom pixels; defaults to `side_padding`
  so the tab is inset equally on all four edges
  - `opts.scale_side_padding` `boolean`: scale `side_padding` with monitor width
  - `opts.base_screen_width` `number`: reference width used when scaling
  - `opts.max_content_width` `number`: cap on tab content width; extra width
  becomes symmetric side padding
  - `opts.group` `string`: default tab group for this tab, e.g. `"Diagnostics"`
  or `"Tools/Parsers"` to nest. Overrides the manifest's `group` field. Applied
  only on first run — a user who moves the tab keeps their arrangement.
  - `opts.scroll` `boolean`: wrap the tab in a scroll host so content that
  cannot compress into a small window or split pane stays reachable. Off by default: the scroll host is a native
  container and becomes the background parent for every flat control inside it
  (see `_wrapTabForScroll`), so opt in per tab and check the result visually.

**Returns**

- `userdata`: the original `widget` (not the padding/scroll wrappers)

### `core.classes.hostapi:focusTab(owner, index)`

Bring one of this owner's tabs to the front.

**Parameters**

- `owner` `table`: the extension
- `index` `number`: which of its tabs, in the order they were added

**Returns**

- `boolean`: whether a tab was shown

### `core.classes.hostapi:addStatusElement(widget[, opts[, owner=false]])`

Add any widget to the ordered status area at the right of the status bar (left of

Non-persistent elements are visible only while one of their owner's tabs is
active.

Registrations are removed automatically with the owning extension.

**Parameters**

- `widget` `userdata`: the widget to place in the status bar
- `opts` `table`: placement options
  - `opts.persistent` `boolean`: remain visible when another owner's tab is active
  - `opts.position` `number`: lower values render closer to the right edge
  (defaults to registration order)
  - `opts.padding` `number|string`: number or IUP `"HxV"` string applied only
  around this element
  - `opts.tooltip` `string`: hover text applied to the supplied widget
  - `opts.on_click` `func`: `callback(widget, button, pressed, x, y, status_entry)`
- `owner` `table`: owning extension

**Returns**

- `userdata`: the supplied `widget`

### `core.classes.hostapi:addStatusWidget(widget[, owner])`

Add a tab-scoped status-bar widget.

Backward-compatible wrapper around `HostAPI:addStatusElement`: extension-owned
widgets remain tab-scoped by default.

**Parameters**

- `widget` `userdata`: the widget to place in the status bar
- `owner` `table`: owning extension

**Returns**

- `userdata`: the supplied `widget`

### `core.classes.hostapi:addMenuItem(title[, callback[, target="extensions"[, owner]]])`

Append or insert an extension menu item.

The item is shown only while one of the owning extension's tabs is active
(owners that contribute no tabs are always visible).

**Parameters**

- `title` `string`: menu entry text
- `callback` `func`: invoked when the entry is selected
- `target` `string`: destination menu: `"file"` (above the
  File menu's separator, keeping Exit pinned at the bottom), `"help"` (above the
  Help menu's separator, keeping About pinned at the bottom), or `"extensions"`
- `owner` `table`: owning extension

**Returns**

- `userdata`: the created IUP menu item

### `core.classes.hostapi:setCommands(registry)`

Connect the command bar's registry (`core.classes.CommandRegistry`).

Host only.

**Parameters**

- `registry`

### `core.classes.hostapi:setTasks(runner)`

Connect the task runner (`core.classes.TaskRunner`).

Host only.

**Parameters**

- `runner`

### `core.classes.hostapi:addTask(spec[, owner])`

Add a task to the command bar, listed when the user types `task `.

**Parameters**

- `spec` `table`: `label`, `argv` (an array, never a shell string), optional `cwd`
- `owner`: the extension

**Returns**

- `table|nil`: the stored task

### `core.classes.hostapi:addCommand(spec[, owner])`

Add a command to the command bar (Ctrl+P).

Menu items are added automatically; use this for actions that have no menu item.

**Parameters**

- `spec` `table`: `title` and `run` are required; `category` (defaults to the
  extension's name), `id`, `keywords`, `detail` and `when` are optional. See
  `core.classes.CommandRegistry`.
- `owner`: the extension; pass your module table as usual

**Returns**

- `table|nil`: the stored command

### `core.classes.hostapi:addCommandProvider(spec[, owner])`

Answer the command bar from a function instead of a fixed list.

**Parameters**

- `spec` `table`: `id` and `items` (`fn(query) -> { item, ... }`) are required. A
  `prefix` such as `"task "` gives the provider that prefix to itself; `title` and
  `empty` are the hints shown while it answers. See `core.classes.CommandRegistry`.
- `owner`: the extension

**Returns**

- `table|nil`: the stored provider

### `core.classes.hostapi:registerTheme(theme_class[, owner])`

Add a color theme (host API 2).

`theme_class` subclasses `core.classes.Themes.Theme` (require it as
`"core.classes.Themes.Theme"`). The theme appears in the Theme menu and the
Settings selector, and is removed when the extension unloads. Themes are
applied after extensions load, so a user's saved choice of it is honoured.

**Parameters**

- `theme_class`: Theme subclass.
- `owner` `table`: owning extension

**Returns**

- `string`: the theme id
- `nil`
- `string`: why it was refused (e.g. duplicate id)

### `core.classes.hostapi:registerPageTransition(name, def[, owner])`

Add a tab page transition kind (host API 5).

The kind is geometry only (core.lib.PageTransitions): `frame(t, ctx)` returns the
outgoing and incoming pages' `{ dx, dy, alpha, dim }` for eased progress `t`, and
`role` its own duration, curve and style. It plays on both hosts, appears in
Appearance settings, and a theme names it with `tab_transition = { kind = name }`.
Unloading the extension removes it.

**Parameters**

- `name` `string`: a word (`[%w_-]+`); an existing extension kind is replaced
- `def` `table`: `{ label, frame, role, backdrop }`
- `owner` `table`: owning extension

**Returns**

- `boolean|nil`: true, or nil and why

### `core.classes.hostapi:registerFont(path)`

Make a font file available to this process (host API 2), e.g.

a theme's
typeface shipped inside an org pack. Lasts until the app exits.

**Parameters**

- `path` `string`: font file (`.ttf`, `.otf`, `.ttc`)

**Returns**

- `boolean`
- `string|nil`: why not (Windows: GDI private font; Linux: fontconfig, GUI host only)

### `core.classes.hostapi:addVersionInfo(name, version[, owner])`

Add a disabled `"<name>   v<version>"` info entry pinned to the top of the Help menu.

Called by the `core.classes.ExtensionManager` for each loaded extension so
versions surface prominently; extensions rarely need to call it directly.

**Parameters**

- `name` `string`: display name
- `version` `string`: version string
- `owner` `table`: owning extension

**Returns**

- `userdata|nil`: the created menu item, or `nil` when there is no Help menu

### `core.classes.hostapi:addTimer(opts[, owner=100])`

Create a host-owned IUP timer.

The timer is destroyed automatically when the owner is unloaded. A callback that
raises is isolated: the timer is disarmed and the error is reported once through
the status bar, instead of re-firing and flooding the app with IUP error dialogs.

**Parameters**

- `opts` `table`: timer options
  - `opts.time` `number`: interval in milliseconds
  - `opts.action` `func`: callback invoked on each tick
  - `opts.run` `boolean`: start the timer immediately
  - `opts.keep_on_error` `boolean`: headless only: a callback that raises
  is reported and the timer keeps ticking (a server's scheduler must not stop
  for one bad tick). Ignored by the GUI host.
- `owner` `table`: owning extension

**Returns**

- `userdata`: the timer handle, so `RUN` can be toggled with `iup.SetAttribute`.
  Headless (no IUP) it is a `core.lib.EventLoop` timer: use `:start()` / `:stop()`.

### `core.classes.hostapi:addSettings(category, opts[, owner])`

Register a settings section in the centralized Settings view.

The section appears under a category divider named `category` and is removed with
the owning extension.

**Parameters**

- `category` `string`: category divider the section is filed under
- `opts` `table`: either `{ entries = { { label, description, widget }, ... } }`
  or `{ widget = <prebuilt widget> }`
- `owner` `table`: owning extension

**Returns**

- `table|nil`: the section record, or `nil` when the host has no settings view

### `core.classes.hostapi:registerRouteHandler(action, fn[, owner])`

Register a handler for one `lunar://plugin/<id>/<action>` route action.

The handler receives the parsed query parameters and the full route table, and
runs after the host has activated the extension's first tab.

**Parameters**

- `action` `string`: action name (the path segment after the plugin id)
- `fn` `func`: `handler(params, route)`
- `owner` `table`: owning extension

**Returns**

- `func`: the registered handler

### `core.classes.hostapi:registerRouteSerializer(fn[, owner])`

Register the function that describes this extension's current address.

The host calls it when the user copies the current `lunar://` address. It must
return a route table, e.g. `{ action = "run", params = { preset = "amd" } }`.

**Parameters**

- `fn` `func`: serializer returning a route table
- `owner` `table`: owning extension

**Returns**

- `func`: the registered serializer

### `core.classes.hostapi:openCode(path[, line[, column]])`

Open a file in the Code tab (host API 4), at a line if one is given.

The file opens in the host's Code tab, beside the tool's own page and never
in place of it, with whatever language support is installed for it. The same
as going to `lunar://code/open?path=...&line=...`.

**Parameters**

- `path` `string`: an absolute file path
- `line` `number`: one-based
- `column` `number`: one-based

**Returns**

- `boolean`: true
- `nil`
- `string`: why it could not be opened

### `core.classes.hostapi:openDiff(spec)`

Open two read-only sources in the Code tab without replacing the tool page.

Each side is `{path=absolute_path}` or `{text=contents,name=filename}`.
See docs/diff.md for captions, ranges, focus and presentation modes.

**Parameters**

- `spec` `table`: comparison descriptor

**Returns**

- `table`: comparison handle
- `nil`
- `string`: reason ("no UI" in headless mode)

### `core.classes.hostapi:onReady(fn[, owner])`

Run `fn` once the main window is shown and all widgets are mapped.

If the window is already shown, `fn` runs immediately (post-show semantics still
hold). Errors are caught and reported through the status bar. Pending callbacks
are dropped when the owner is unloaded.

**Parameters**

- `fn` `func`: callback to run after the first show
- `owner` `table`: owning extension

### `core.classes.hostapi:addDock(widget[, owner])`

Keep a band on screen across every tab, above the status bar.

A player uses this so its
transport stays in reach while someone browses.

**Parameters**

- `widget` `userdata`: the band; build it before the window shows
- `owner` `table`: owning extension

**Returns**

- `table`: `setVisible(boolean)`
- `nil`: when there is no window

### `core.classes.hostapi:onTabChange(fn[, owner])`

Hear when the active tab changes.

The callback gets the active page's widget.

**Parameters**

- `fn` `func`: callback
- `owner` `table`: owning extension; the callback goes when it unloads

### `core.classes.hostapi:onWindow(fn[, owner])`

Hear when the main window hides or comes back.

With Keep running when closed on, closing
the window hides it and extensions carry on, so anything that only makes sense on screen,
such as playing a video, should pause. The callback gets `"hidden"` or `"shown"`.

**Parameters**

- `fn` `func`: callback
- `owner` `table`: owning extension; the callback goes when it unloads

### `core.classes.hostapi:localService(owner)`

Where this user's background service listens, for an extension that declares the
`local_service` capability.

The token signs requests to the service's routes.

**Parameters**

- `owner` `table`: owning extension

**Returns**

- `table`: `url`, `token`
- `nil`: when no service is running or the capability is missing

### `core.classes.hostapi:controlLocalService(owner, action)`

Inspect or start/stop this computer's service, with the local_service capability.

**Parameters**

- `owner`
- `action`

### `core.classes.hostapi:isStopping()`

Is the host shutting down?

Headless, this turns true when the process is told
to stop: running jobs get a grace period to finish, and an extension should not
start new work (for example the next job of a sequence) once it is set.

**Returns**

- `boolean`

### `core.classes.hostapi:removeOwned(owner)`

Tear down everything an owner registered.

Removes timers, menu items, status elements, settings sections, tabs, shortcuts,
route registrations and still-pending `onReady` callbacks, cancels HTTP requests
and jobs, and ends processes started through `startJob`, `spawn` or an owned
`subprocess` call. Each step runs on its own, so one that fails is logged and
the rest still run. The
`core.classes.ExtensionManager` calls this on unload and reload, so extensions
get precise cleanup without tracking their own resources.

**Parameters**

- `owner` `table`: the owning extension

**Returns**

- `boolean`: `true` once cleanup has run
- `number`: how many steps failed (each was logged)

### `core.classes.hostapi:dispatchRoute(uri)`

Parse and dispatch a `lunar://` URI.

Host routes (`lunar://host/<id>`) activate a host tab; plugin routes
(`lunar://plugin/<id>[/<action>]`) activate the extension's first tab and then
invoke the handler registered with `HostAPI:registerRouteHandler`.

**Parameters**

- `uri` `string`: a `lunar://` address

**Returns**

- `boolean|nil`: `true` on success, `nil` on failure
- `table`: on success the route (or the handler's return value); on failure an
  error record `{ code, message }` with `code` one of `"invalid_route"`,
  `"unknown_host_target"`, `"unknown_host_action"`, `"host_target_unavailable"`,
  `"unknown_plugin"`, `"unknown_plugin_action"`, `"route_handler_error"`

### `core.classes.hostapi:currentRoute()`

Serialize the currently active tab as a `lunar://` URI.

For an extension tab the registered route serializer supplies the action and
parameters; for a host tab the registered host id is used.

**Returns**

- `string|nil`: the address, or `nil` when the active tab cannot be addressed

### `core.classes.hostapi:installKeyDispatch(root)`

Install the dialog-level key dispatcher on a widget subtree.

Extensions that create their own dialogs can call this so host shortcuts keep
working inside them.

**Parameters**

- `root` `userdata`: the widget (usually a dialog) to install the dispatcher on

### `core.classes.hostapi:currentAddress()`

Describe the currently active tab as a route table.

**Returns**

- `table|nil`: `{ kind = "host"|"plugin", target = <id>, params = {...} }`,
  or `nil` when the active tab cannot be addressed

### `core.classes.hostapi:currentAddressURI()`

Serialized form of `HostAPI:currentAddress`.

**Returns**

- `string|nil`: a `lunar://` URI, or `nil` when the active tab cannot be addressed

### `core.classes.hostapi:dispatchAddress(uri_or_route)`

Dispatch an address supplied as either a `lunar://` URI or an already-parsed route.

This is what the address dialog uses. Compared with `HostAPI:dispatchRoute` it
accepts route tables and reports user-facing error messages.

**Parameters**

- `uri_or_route` `string|table`: a `lunar://` URI or a route table

**Returns**

- `boolean|nil`: `true` on success, `nil` on failure
- `table`: on success the route or handler result; on failure an error record
  `{ code, message }` with `code` one of `"malformed_route"`, `"unknown_route"`,
  `"route_unavailable"`, `"dispatch_failed"`

### `core.classes.hostapi:setDialog(dialog)`

Adopt the main dialog and install the dialog-level key dispatcher.

Called by the host once the dialog exists (it is created after the `HostAPI`).

**Parameters**

- `dialog` `userdata`: the main dialog handle

### `core.classes.hostapi:registerShortcut(key, fn[, owner])`

Register a dialog-level keyboard shortcut.

The shortcut fires only while the owner is in scope (see the scoping rules in
`HostAPI:_dispatchKey`). Multiple owners may register the same key; all
registrations are removed by `HostAPI:removeOwned`.

**Parameters**

- `key` `number`: an IUP key code, e.g. `iup.K_cA`
- `fn` `func`: invoked when the key is pressed while in scope
- `owner` `table`: owning extension

**Returns**

- `table|nil`: the shortcut record, or `nil` when `key` or `fn` is missing


[← API Reference](API-Reference)
