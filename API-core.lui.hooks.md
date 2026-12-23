# core.lui.hooks

Hooks: the state model of function components, as a self-contained component model.

A component is a function `props -> element`. Called by the reconciler, it may call
these, always in the same order (never inside an `if` or a loop that changes length):

    local n, setN = ui.useState(0)            -- setN(5) or setN(function(n) return n + 1 end)
    local s, dispatch = ui.useReducer(reducer, initial[, init])
    ui.useEffect(function(scope) ...; return cleanup end, ui.deps(a, b))   -- after commit
    ui.useLayoutEffect(fn, deps)               -- after commit, before useEffect's
    local v = ui.useMemo(function() return expensive(a) end, ui.deps(a))
    local cb = ui.useCallback(function() ... end, ui.deps(a))
    local ref = ui.useRef(initial)              -- ref.current, stable across renders
    local value = ui.useContext(Ctx)
    local sel = ui.useStore(store, function(s) return s.field end)

Deps: `nil` runs the effect after every commit, `{}` once after mount, otherwise when
an entry differs (`~=`) from the previous render's. A list may contain nil: build it
with `ui.deps(a, b, c)`, which records the count (a plain `{ a, nil }` is compared up
to its largest index, which is also correct, but cannot tell `{ nil }` from `{}`).

### The component model interface

The reconciler knows nothing of hooks. It asks a component's *model* (this module,
unless the component type names another in `type.model`) to:

    model.render(inst, fn, props, env) -> output, work
        env.readContext(ctx) -> value     env.schedule()  (render this instance again)
        work.effects = { { phase = "layout"|"effect", setup = fn, cleanup = fn }, ... }
        work.commit()   the render was committed: make its state current
        work.abort()    the render was thrown away
    model.unmount(inst, report)            run every cleanup; report(err) for errors

A render is atomic: until `work.commit()`, no hook state changes. A setup-once
(signal) model would implement the same four calls.

### `deps(...)`

A dependency list that may contain nil: `ui.deps(a, b, c)`.

**Parameters**

- `...`

### `useReducer(reducer, initial, init)`

`useReducer(reducer, initialArg[, init])` -> state, dispatch

**Parameters**

- `reducer`
- `initial`
- `init`

### `useState(initial)`

`useState(initial)` -> value, set.

`initial` may be a function (called once).
`set(v)` or `set(function(prev) return next end)`; setting the value it already has
does not re-render; calling `set` after the component unmounted does nothing.

**Parameters**

- `initial`

### `useEffect(fn, deps)`

Run `fn(scope)` after the commit; when deps change (or on unmount) its returned
cleanup runs first and `scope.alive()` turns false.

**Parameters**

- `fn`
- `deps`

### `useLayoutEffect(fn, deps)`

Like `useEffect`, but run before any `useEffect` of the same commit, right after the
widgets were written: the place to measure or to touch a host widget.

**Parameters**

- `fn`
- `deps`

### `useStore(store, selector)`

`useStore(store, selector)`: the selected slice of a `ui.createStore` store; the
component re-renders when the selected value changes (`~=`).

A change after unmount
does nothing (the subscription ends with the component).

**Parameters**

- `store`
- `selector`

### `render(inst, fn, props, env)`

Render `fn(props)` for `inst` with hooks.

See the module header.

**Parameters**

- `inst`
- `fn`
- `props`
- `env`

### `unmount(inst, report)`

Run every cleanup of an unmounting instance: layout cleanups before effect ones.

**Parameters**

- `inst`
- `report`


[← API Reference](API-Reference)
