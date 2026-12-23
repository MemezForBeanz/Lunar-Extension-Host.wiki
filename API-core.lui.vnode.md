# core.lui.vnode

Elements: the plain-table description of what a component wants on screen.

`ui.VBox{ gap = 8, ui.Text{ "Hi" } }` and `ui.h(ui.VBox, { gap = 8 }, ui.Text{ "Hi" })`
both build the same element. The array part of the table holds the children; the
string keys are props. Two names are reserved: `key` (identity among siblings) and
`ref` (a `{ current = ... }` table or a function receiving the host handle).

Children may be elements, strings and numbers (text content), nested plain arrays
(flattened, so `ui.VBox{ header, rows }` works with `rows` a list of elements), and
`nil`/`false` holes, which are skipped so `cond and ui.X{}` reads naturally.

### `Fragment()`

The fragment type: children without a host widget of their own.

### `NO_CHILDREN()`

The children of an element that has none (read-only by convention).

### `h(type_[, props], ...)`

Build an element.

**Parameters**

- `type_`: a primitive (from `core.lui.primitives`), a function component,
  `Fragment`, or a special type (`Native`, a context Provider, `ErrorBoundary`)
- `props` `table`: props; its array part is taken as children
- `...`: more children, after the array part

**Returns**

- `table`: the element `{ type, props, key, ref }`; `props.children` is the list

### `callable(t)`

A callable type: `T{ ...

}` builds `h(T, { ... })`. Used for primitives and for
components wrapped with `ui.component`.

**Parameters**

- `t`


[← API Reference](API-Reference)
