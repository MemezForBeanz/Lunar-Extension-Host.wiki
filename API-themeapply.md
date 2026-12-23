# themeapply

Batch-apply and restore IUP widget attributes in a single C crossing.

Reduces the Lua→C call overhead of a full theme switch by iterating
the attribute table in C and skipping writes when the value is already
current (avoiding the synchronous natural-size re-measure that IUP
performs on every `SetAttribute` call).

### `apply_save(ih, attrs)`

Apply a set of IUP attributes and return the previous values.

Iterates `attrs` (a string-keyed table), captures each attribute's current
value on `ih`, then sets the new value. Writes are skipped when the new
value is identical to the current one to avoid unnecessary IUP geometry
re-measures.

The returned originals table mirrors `attrs` in shape:

- **`string`** — the attribute's value before the call.
- **`false`** — the attribute was not set before the call.

Pass `originals` to `restore` to undo the changes.

**Parameters**

- `ih` `ihandle`: IUP widget handle.
- `attrs` `table`: `{ ATTRNAME = "new_value", ... }` (string values).

**Returns**

- `table`: Originals table `{ ATTRNAME = string|false, ... }`.

### `restore(ih, originals)`

Restore IUP attributes to previously captured original values.

Iterates `originals` (as returned by `apply_save`) and re-applies each
entry:

- **string** values are set with `IupSetStrAttribute`.
- **`false`** values clear the attribute with `IupSetAttribute(NULL)`.

Writes are skipped when the attribute already holds the target value.

**Parameters**

- `ih` `ihandle`: IUP widget handle.
- `originals` `table`: Originals table returned by `apply_save`.


[← API Reference](API-Reference)
