# core.classes.IupFFI

Direct LuaJIT FFI access to IUP's attribute entry points.

The `iuplua` binding routes every `iup.SetAttribute`/`GetAttribute` through a
Lua C function that re-validates the handle, looks the attribute up by name, and
copies strings. For the theme walk — thousands of single-attribute reads and
writes across the whole widget tree — that wrapper overhead dominates. This
module lets the hot path call the C IUP functions directly via the FFI, using
the raw `Ihandle*` obtained once from `iupraw.ptr`.

The host executable exports all symbols (`-Wl,--export-all-symbols`), so the
IUP functions linked into the exe resolve through `ffi.C` at runtime. If
LuaJIT/FFI or `iupraw` is unavailable, or the symbols don't resolve, `available`
stays `false` and callers fall back to the normal `iup.*` path.

Not covered by the busted suite: `iupraw` and the IUP symbols only exist
inside the host executable, so `available` is always `false` under the test
runner even though it runs on LuaJIT. This module is exercised by the GUI
integration harnesses (scripts\*_check.lua) instead.

### `ptr(widget)`

Resolve an `iuplua` widget handle to a raw `Ihandle*` cdata pointer (or `nil`).

The pointer is only valid while the widget is alive; the theme walk resolves it
fresh per node.

**Parameters**

- `widget` `ihandle`: An `iuplua` widget handle.

**Returns**

- `cdata|nil`: Raw `Ihandle*` pointer, or `nil` if the handle could not be resolved.

### `get(p, name)`

Read an IUP attribute from a raw `Ihandle*` pointer via `IupGetAttribute`.

Returns `nil` if `p` is `nil` or the attribute is unset.

**Parameters**

- `p` `cdata`: Raw `Ihandle*` pointer from `M.ptr()`.
- `name` `string`: IUP attribute name (e.g. `"BGCOLOR"`).

**Returns**

- `string|nil`: The attribute value, or `nil` if unset.

### `getptr(p, name)`

Read a POINTER-valued IUP attribute from a raw `Ihandle*` as a `void*` cdata.

IUP registers some attributes with `IUPAF_NO_STRING`, meaning the stored value
is a raw pointer rather than text -- `HDC_WMPAINT` on a canvas (the device
context live during `WM_PAINT`) is the one this app needs. `M.get` would hand
such a value to `ffi.string` and either truncate it at the first zero byte or
read wildly out of bounds, so pointer attributes must come through here.

**Parameters**

- `p` `cdata`: Raw `Ihandle*` pointer from `M.ptr()`.
- `name` `string`: IUP attribute name registered as `IUPAF_NO_STRING`.

**Returns**

- `cdata|nil`: The value as `void*`, or `nil` if unset.

### `setstr(p, name, value)`

Set an IUP string attribute on a raw `Ihandle*` pointer via `IupSetStrAttribute`.

No-op if `p` is `nil`.

**Parameters**

- `p` `cdata`: Raw `Ihandle*` pointer from `M.ptr()`.
- `name` `string`: IUP attribute name.
- `value` `string`: String value to set.

### `clear(p, name)`

Clear an IUP attribute on a raw `Ihandle*` pointer via `IupSetAttribute(p, name, NULL)`.

No-op if `p` is `nil`.

**Parameters**

- `p` `cdata`: Raw `Ihandle*` pointer from `M.ptr()`.
- `name` `string`: IUP attribute name to clear.


[← API Reference](API-Reference)
