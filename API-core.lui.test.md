# core.lui.test

Testing components the way a user meets them: rendered, clicked, typed into.

```lua
local T = require("core.lui.test")
local r = T.render(Counter, { start = 1 })
r:click(r:getByText("Add"))
assert.equal("Clicked 2 times", r:attr(r:getByRole("counter_text"), "TITLE"))
r:unmount()
```

`render` starts `core.imgui.Runtime` on a fresh Null backend (no window), mounts the
element in a dialog (or shows it, when it is a `Dialog`), lays it out and paints one
frame. Input goes through the backend's event queue, so clicks hit-test the laid-out
widgets and fire the same callbacks a real click would. Queries walk the iup tree.

### `render(what[, props[, opts]])`

Render a component (or an element) into a fresh headless host.

**Parameters**

- `what`: an element, or a component with `props`
- `props` `table`
- `opts` `table`: `{ w, h, onError, mount = { ... extra ui.mount opts } }`

### `Screen:flush()`

Flush pending updates and paint a frame.

### `Screen:rerender(x)`

Render the root again with new props (or a new element).

**Parameters**

- `x`

### `Screen:queryAll(pred)`

Every handle under the dialog for which `pred(handle)` is true, in tree order.

**Parameters**

- `pred`

### `Screen:queryAllByText(text)`

By visible text: TITLE (or VALUE, for entries).

A string matches exactly; a
pattern can be given as `{ pattern = "..." }`.

**Parameters**

- `text`

### `Screen:queryAllByRole(role)`

By THEMEROLE (the `role` prop) set on the element itself.

**Parameters**

- `role`

### `Screen:queryAllByName(name)`

By NAME (the `name` prop).

**Parameters**

- `name`

### `Screen:queryAllByClass(class)`

By iup class name ("flatbutton").

**Parameters**

- `class`

### `Screen:rect(h)`

The rectangle a handle was laid out at (dialog client pixels).

**Parameters**

- `h`

### `Screen:click(h, opts)`

Click the middle of `h` with the left button: move, press and release, one frame.

**Parameters**

- `h`
- `opts`

### `Screen:type(h, text)`

Focus `h` (by clicking it) and type `text`, one character event each.

**Parameters**

- `h`
- `text`

### `Screen:key(code)`

Press a key (an iup code, `iup.K_CR`) on whatever has the focus.

**Parameters**

- `code`


[← API Reference](API-Reference)
