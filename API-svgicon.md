# svgicon

Wrap NanoSVG rasterised pixels as IUP image handles.

Bridges the LuaJIT FFI-level NanoSVG rasteriser (which writes into a raw
RGBA buffer) and the IUP image API. Also exposes the C-side `sizeof` of
every NanoSVG struct that the Lua FFI layer cdefs, so an ABI mismatch
fails loudly at load time instead of silently corrupting memory.

### `to_image(addr, w, h)`

Wrap a raw RGBA pixel buffer as an IUP image handle.

`addr` is the buffer's address expressed as a plain Lua number — use
`tonumber(ffi.cast("uintptr_t", ptr))` to convert a cdata pointer.
The buffer must be at least `w * h * 4` bytes and must remain valid for
the lifetime of the returned image handle.

**Parameters**

- `addr` `number`: Address of the RGBA pixel buffer (as a Lua number).
- `w` `integer`: Image width in pixels (must be > 0).
- `h` `integer`: Image height in pixels (must be > 0).

**Returns**

- `ihandle`: Ready-to-use IUP image handle on success.
- `nil`: `nil` on failure.
- `string`: Error message on failure.

### `sizeofs()`

Return C `sizeof` values for the NanoSVG structs used by FFI.

Returns a table mapping each NanoSVG struct name to its size in bytes as
compiled into this module. The Lua FFI layer compares these against
`ffi.sizeof(...)` for its own `cdef` of the same structs at load time;
a mismatch triggers a graceful fallback (`available = false`) rather than
silent memory corruption.

Keys present: `NSVGimage`, `NSVGshape`, `NSVGpath`, `NSVGpaint`,
`NSVGgradient`, `NSVGgradientStop`.

**Returns**

- `table`: `{ [struct_name] = integer, ... }` size-in-bytes table.


[← API Reference](API-Reference)
