# core.ui.DiffModel

Presentation rows for a comparison.

Source positions never include filler
or summary rows; consumers use the row maps to reach language services.

### `Model.new(left, right, mode)`

Construct a comparison from two texts.

**Parameters**

- `left`
- `right`
- `mode`

### `Model:rebuild()`

Rebuild visible rows, retaining expansion state when the mode changes.

### `Model:expand(id)`

Expand a summary row.

**Parameters**

- `id`

### `Model:setMode(mode)`

Switch presentation without recomputing the comparison.

**Parameters**

- `mode`

### `Model:next(row, delta)`

Find the next/previous change from a visible row, wrapping at the ends.

**Parameters**

- `row`
- `delta`


[← API Reference](API-Reference)
