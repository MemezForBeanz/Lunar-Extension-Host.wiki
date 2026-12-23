# core.ui.VideoHost

A native window for video, and a libmpv player that draws into it.

libmpv is optional and supplied by the user. Nothing here ships it, and a missing library
is a normal state: `M.requirement()` gives the item for `Kit.requirements`.

```lua
local VideoHost = require("core.ui.VideoHost")
local host = VideoHost.new(iup, { bgcolor = "0 0 0" })   -- host.widget goes in the layout
-- once the widget is mapped:
local player, err = VideoHost.player(host, {
    library = settings.libmpv_path,                      -- optional, see M.candidates
    on_event = function(name, info) end,
})
player:observe("time-pos", "double")
player:load("D:/films/clip.mkv")
local timer = ctx:addTimer({ time = 15, run = true, action = function() player:poll() end }, M)
-- when done, before the widget goes away:
player:destroy()
```

Events reach Lua only through `poll`, on the thread that calls it. mpv's wakeup callback is
never used, because it would enter LuaJIT from mpv's own thread.

`on_event(name, info)`: `name` is mpv's own event name. `info` is
`{ name, value }` for "property-change", `{ reason, error }` for "end-file", else nil.

Behaviour measured on Windows with a D3D11 flip-model output: mpv's child window follows
this host through tab changes, split moves, resizes and dialog fullscreen on its own, so
no resize call exists here. A size change made while a tab is hidden lands when it returns.
The child is disabled, so mouse input goes to the host's own callbacks.

`destroy` blocks until mpv has stopped. Call it before the widget is unmapped: the native
window is what mpv draws into, and `IupReparent` keeps it only when the move can be done
without an unmap.

### `refused(path)`

True for a path this module will not load.

Another product's private copy of libmpv is
not a user-supplied library.

**Parameters**

- `path` `string`

**Returns**

- `boolean`

### `candidates([opts])`

Library names to try, first match wins: `opts.library`, then `LUNAR_LIBMPV`, then the
platform's usual names through the normal library search.

**Parameters**

- `opts` `table`: `library`, `getenv`, `windows`

**Returns**

- `table`

### `library([opts])`

Load libmpv.

**Parameters**

- `opts` `table`: see `M.candidates`

**Returns**

- the library namespace, or nil
- `string`: why not

### `requirement([opts])`

An item for `Kit.requirements`.

**Parameters**

- `opts` `table`: see `M.candidates`, plus `action_title` and `action`

**Returns**

- `table`

### `new(iup[, opts])`

Create the native surface.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `bgcolor`, shown until the first frame; `raw`, for tests

**Returns**

- `table`: `{ widget, windowId = function() }`, or nil when the fork has no video host

### `host.windowId()`

The native window id as a decimal string, nil until the widget is mapped.

### `Player:command(...)`

Run an mpv command.

**Parameters**

- `...`: strings, as mpv's input commands take them

**Returns**

- `string`: the error, nil on success

### `Player:load(path)`

Play a file or URL.

**Parameters**

- `path`

### `Player:stop()`

Stop playback and keep the player.

### `Player:seek(seconds)`

Seek to a position in seconds.

**Parameters**

- `seconds`

### `Player:set(name, value)`

Set a property.

@treturn[opt] string the error, nil on success

**Parameters**

- `name`
- `value`

### `Player:get(name)`

Read a property as a string, nil when it has no value.

**Parameters**

- `name`

### `Player:observe(name[, format])`

Ask for "property-change" events.

**Parameters**

- `name` `string`
- `format` `string`: `string` (default), `double`, `flag` or `int64`

### `Player:poll()`

Deliver waiting events.

Call it from a host timer; it never blocks.

**Returns**

- `number`: how many events were delivered

### `Player:destroy()`

Stop mpv and release it.

Blocks until mpv has stopped. Safe to call twice.

### `player(host[, opts])`

Create a player that draws into a mapped host.

**Parameters**

- `host` `table`: from `M.new`
- `opts` `table`: `library`, `on_event`, and `options`, a list of `{ name, value }`
applied after the defaults

**Returns**

- the player, or nil
- `string`: why not


[← API Reference](API-Reference)
