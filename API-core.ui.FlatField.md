# core.ui.FlatField

A text field drawn by the app instead of by Windows.

IUP has no flat text control, so a field is a native edit with its border removed,
inside a rounded `flatframe` that draws the edge. This is that pair as one widget,
with what the bare pattern was missing: the edge lights up in the accent colour
while the field has focus, and an optional leading icon sits inside it.

### `core.ui.flatfield:new(iup[, opts])`

Create a field.

**Parameters**

- `iup`: the IUP binding
- `opts` `table`
  - `opts.value` `string`: starting text
  - `opts.cue` `string`: greyed hint while empty
  - `opts.icon` `string`: path of an SVG to show at the left
  - `opts.width` `number`: fixed width in pixels; fills the row when omitted
  - `opts.password` `boolean`: hide the text
  - `opts.on_change` `function`: `fn(text)` on every edit
  - `opts.on_submit` `function`: `fn(text)` on Enter

### `core.ui.flatfield:value()`

The field's text.

### `core.ui.flatfield:setValue(value)`

Replace the text.

**Parameters**

- `value`


[← API Reference](API-Reference)
