# core.lui

Lunar UI: components, hooks and a reconciler over the `iup` API.

```lua
local ui = require("core.lui")

local function Counter(props)
  local n, setN = ui.useState(props.start or 0)
  return ui.HBox{ gap = 8, align = "center",
    ui.Text{ "Clicked " .. n .. " times" },
    ui.Button{ "Add", variant = "primary", onClick = function() setN(n + 1) end },
  }
end

local root = ui.mount(Counter, { props = { start = 1 } })
iup.Append(some_box, root:widget())   -- an ordinary iup handle
```

See `docs/lunar-ui.md` for the guide: primitives and their props, hooks, interop with
existing iup code, and testing with `core.lui.test`.

### `ui.setDevMode(on)`

Development mode: unknown props, wrong value types and conflicting props are errors
(on by default; `LUNAR_LUI_DEV=0` starts with it off).

**Parameters**

- `on`

### `ui.flushSync(fn, ...)`

Run `fn` with updates batched, then render and commit everything pending before
returning.

`ui.flushSync()` with no function just flushes.

**Parameters**

- `fn`
- `...`

### `ui.batch()`

Batch updates without forcing a flush when the batch is nested in another.


[← API Reference](API-Reference)
