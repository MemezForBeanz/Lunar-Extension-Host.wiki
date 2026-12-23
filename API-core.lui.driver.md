# core.lui.driver

The host driver: everything the reconciler does to widgets, behind one small table.

The first driver speaks the `iup` API (`iup[class](attrs)`, `iup.SetAttribute`,
`iup.Append`/`Insert`/`Detach`/`Destroy`, `iup.Map`, `iup.Refresh`), so components
run on the native IUP build and on the ImGui emulator alike, and their widgets are
ordinary iup handles any existing code can hold. A driver that builds emulator
elements directly can replace it later without touching components: the reconciler
uses only the functions below.

    create(class, attrs) -> handle           attrs: { NAME = "string" }
    set(h, name, value)                      value: string, handle, or nil (reset)
    get(h, name) -> string|nil
    setCallback(h, name, fn)                 name: the lower-case iuplua callback name
    children(h) -> { handle, ... }           in order, internal children included
    parent(h) -> handle|nil
    append(parent, child)  insert(parent, ref, child)   (before ref)
    move(parent, child, ref|nil)             reparent a placed child (nil ref: append)
    detach(child)  destroy(h)  map(child)    (map only when the parent is mapped)
    refresh(h)  isHandle(v)  handle(name)    (iup.GetHandle)
    timer(ms, fn) -> { start = fn, stop = fn }

### `iup(iup)`

A driver over an `iup` table.

**Parameters**

- `iup`: the iup binding (`core.imgui.iup` or iuplua)

### `D.move(parent, child, ref)`

Move a child that may already be placed (and mapped) somewhere: IupReparent keeps
a mapped child's native window, Detach + Insert would unmap it.

**Parameters**

- `parent`
- `child`
- `ref`

### `D.timer(ms, fn)`

A one-shot timer the scheduler restarts.

Zero delay is not allowed by IUP; 1 ms
fires on the next pass of the loop.

**Parameters**

- `ms`
- `fn`

### `D.loopLevel()`

The main-loop nesting level (a modal iup.Popup runs one level deeper).


[← API Reference](API-Reference)
