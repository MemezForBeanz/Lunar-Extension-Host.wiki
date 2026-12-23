# iupraw

Expose raw IUP handle pointers to LuaJIT FFI code.

Provides a single function that converts an `iuplua` widget handle into
a Lua `lightuserdata`, which LuaJIT FFI can cast to `Ihandle*` for
direct C API calls that are not wrapped by iuplua.

### `ptr(ih)`

Return the raw `Ihandle*` pointer for an IUP widget as `lightuserdata`.

LuaJIT FFI converts `lightuserdata` to a pointer cdata automatically,
so the returned value can be passed directly to `ffi.cast`.

**Parameters**

- `ih` `ihandle`: An IUP widget handle.

**Returns**

- `lightuserdata`: The underlying `Ihandle*` as `lightuserdata`.
- `nil`: If `ih` is not a valid iuplua handle.


[← API Reference](API-Reference)
