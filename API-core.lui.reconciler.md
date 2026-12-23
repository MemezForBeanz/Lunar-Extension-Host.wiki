# core.lui.reconciler

The reconciler: turns elements into host widgets and keeps them in step.

A flush has two phases.

**Render** walks from the root and builds a new fiber for every element whose output
may have changed: a component that has queued updates, whose props changed, or whose
context changed; a host element whose element table is new. A subtree whose element
table is the same one as last time and has no pending work is reused untouched (the
bail-out), so an update deep in the tree re-renders only the path to it. Render never
touches a widget and never changes committed state: if a component throws, the new
fibers are dropped and the screen and every hook keep their previous values (unless
an `ErrorBoundary` above it catches the error and renders its fallback instead).

**Commit** applies the result: deletions (effect cleanups, then the widgets are
destroyed; embedded `Native` handles are only detached), then for each new or changed
host fiber the attribute writes that differ from the last ones written, then children
placement (insert, move, detach) for the host parents whose list of children changed,
then one `iup.Refresh` on the lowest common container of everything whose layout
changed, then layout effects, then effects.

### `Native()`

`ui.Native{ handle = some_iup_handle }`: an existing widget placed in the tree.

The
reconciler moves it into place and detaches it on unmount; it never destroys it and
never writes its attributes or children.

### `ErrorBoundary()`

`ui.ErrorBoundary{ fallback = el | function(err, reset) -> el, onError = fn, ...

}`

### `createContext(default)`

`ui.createContext(default)` -> `{ Provider, default }`;
`ctx.Provider{ value = v, ...children }`, read with `ui.useContext(ctx)`.

**Parameters**

- `default`

### `component(fn, opts)`

`ui.component(fn[, name | { name, model }])`: a callable component, `Card{ title = "x" }`.

`model` is the state model rendering it (default `core.lui.hooks`; see its header).

**Parameters**

- `fn`
- `opts`

### `memo(comp, are_equal)`

`ui.memo(component[, areEqual])`: skip re-rendering while props are shallow-equal.

**Parameters**

- `comp`
- `are_equal`

### `request_render(inst)`

Ask for `inst` to render again (its model calls this through `env.schedule`).

A
no-op once the instance has unmounted.

**Parameters**

- `inst`

### `Root:widget()`

The root's top host widget (the first, when the tree has several at the top).

### `Root:widgets()`

All top host widgets.

### `Root:update(x)`

Render a new element, or new props for the root component.

Synchronous.

**Parameters**

- `x`

### `Root:flush()`

Flush this root's pending updates now.

### `Root:layoutChanged()`

What the last flush changed the layout of (the containers it refreshed, or would
have with `layout = "manual"`).

### `Root:unmount()`

Unmount.

The disposal contract:

* every effect cleanup runs (layout before effect, children before parents) and every
  ref is set to nil; setters and store changes reaching the tree afterwards do nothing;
* every widget this root created is destroyed;
* a borrowed `Native` is never destroyed: left where it is when that is a container
  the root does not own (`opts.parent`), detached otherwise; an owned one
  (`ui.Native{ handle = h, owned = true }`) is destroyed;
* children other code appended into the root's widgets are detached before those
  widgets are destroyed, never destroyed with them;
* `opts.parent` itself is untouched;
* unmounting twice is a no-op; `root:update` afterwards is an error, `root:flush` a
  no-op, `root:widget()` nil.

### `mount(el[, opts])`

Mount an element (or a component, with `opts.props`).

**Parameters**

- `el`: an element, or a component (function, `ui.component`, `ui.memo`)
- `opts` `table`
  - `opts.iup`: the iup table (default: the global `iup`)
  - `opts.driver`: a driver instead of the iup one
  - `opts.parent`: an iup container to render the children into
  - `opts.props`: props for a component given as `el`
  - `opts.onError`: `fn(message, err)` for render/effect/handler errors (default: log)
  - `opts.layout`: `"auto"` (default): one `iup.Refresh` per flush where the layout
  changed; `"manual"`: never refresh, the owner does (`root:layoutChanged()`)
  - `opts.theme`: `fn(handle)` for subtrees created after the first commit (default:
  the bound ThemeManager's `themeWidget`); `false` for none
  - `opts.schedule`: `fn(flush)` instead of the driver's timer

**Returns**

- `Root`


[← API Reference](API-Reference)
