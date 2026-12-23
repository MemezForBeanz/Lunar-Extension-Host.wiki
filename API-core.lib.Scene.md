# core.lib.Scene

Pure scene validation, ordering, and input hit testing.

Coordinates are device pixels and rectangles use half-open bounds.

### `validate(scene)`

Validate a scene and any attached input regions.

`scene` has positive `w`, `h`, and a dense array of sprites. Image snapshots
may be native userdata or test doubles exposing integer `w`, `h` fields.

**Parameters**

- `scene` `table`: Scene to validate.

**Returns**

- `boolean|nil`: True on success, otherwise nil.
- `string|nil`: Error on failure.

### `hit(regions, x, y)`

Find the last matching region in draw order.

A pass region is returned too, so callers can forward the input.

**Parameters**

- `regions` `table`: Ordered region array.
- `x` `number`: Device-pixel x coordinate.
- `y` `number`: Device-pixel y coordinate.

**Returns**

- `table|nil`: Matching region or nil for unlisted area.

### `flatten(groups)`

Flatten groups by increasing z, then insertion order.

Groups may be an array or a map. Mapped groups need `_order` assigned by
the scene manager; ties use a stable string form of the key.

**Parameters**

- `groups` `table`: Groups with `z`, `sprites`, and `regions` fields.

**Returns**

- `table`: Ordered sprite array.
- `table`: Ordered region array.


[← API Reference](API-Reference)
