# core.lui.store

A tiny observable store, for state shared between components and plain Lua code.

```lua
local store = ui.createStore({ status = "", busy = false })
store:set({ status = "Building" })            -- shallow merge into a table state
store:update(function(s) return { n = s.n + 1 } end)
local off = store:subscribe(function(state, prev) ... end)
-- in a component: local status = ui.useStore(store, function(s) return s.status end)
```

A table state is replaced, never mutated: `set` builds a new table, so a selector
that returns the whole state still sees a change. Listeners run synchronously, in
subscription order; a listener that unsubscribes others during the call is safe.

### `createStore(initial)`

Create a store.

**Parameters**

- `initial`: any value; a table is treated as a record that `set` merges into

**Returns**

- `Store`

### `Store:get()`

The current state.

### `Store:set(next_state[, replace])`

Replace the state, or merge a table into a table state.

Listeners are told only
when something changed (for a merge: when some field's value differs).

**Parameters**

- `next_state`: a table to merge (when the state is a table), or the new value
- `replace` `boolean`: replace a table state instead of merging

### `Store:update(fn, replace)`

`set(fn(state))`: compute the change from the current state.

**Parameters**

- `fn`
- `replace`

### `Store:subscribe(fn)`

Listen for changes.

Returns a function that unsubscribes.

**Parameters**

- `fn` `function`: `fn(state, prev)`


[← API Reference](API-Reference)
