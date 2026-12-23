# core.lui.props

Typed props and the attributes they become.

A primitive lists the prop groups it accepts (`core.lui.primitives`); each group is a
table `propName -> { ATTRIBUTE, converter, types }`. `attributes(def, props)` turns a
props table into the attribute map the widget should have, and the reconciler writes
only the entries that differ from the last map it wrote. Nothing in here touches a
widget.

The names are Lunar's, not IUP's: `hidden` / `invisible`, `grow`, `tooltip`,
`focusable`, `selected`. IUP attributes and callbacks are reachable only through the
explicit compatibility namespace `iup = { RASTERSIZE = "40x", k_any = fn }`.

In development mode (the default; `ui.setDevMode(false)` or `LUNAR_LUI_DEV=0` turns it
off) `validate` rejects an unknown prop, a value of the wrong type, a typed prop and a
raw attribute that set the same attribute, and a theme `role` combined with a palette
token colour (see "Styling ownership" in docs/lunar-ui.md).

### `size(v)`

`{ w, h }` (either may be nil: natural on that axis).

**Parameters**

- `v`

### `spacing(v)`

A margin or padding: a number for both axes, or `{ x, y }`.

**Parameters**

- `v`

### `setPalette(fn)`

Where palette tokens resolve.

`core.ui.ThemeReactor.palette` unless replaced.

**Parameters**

- `fn`

### `token_used()`

Set while converting one prop: whether a palette token was read.

### `color(v)`

`"r g b"`, `{ r, g, b }`, `"#rrggbb"`, `"#rgb"`, or a palette token name
(`"text_secondary"`), resolved through the active theme and re-resolved on each
theme switch.

A token the palette lacks leaves the attribute unset;
`ui.token(name, fallback)` gives it a fallback.

**Parameters**

- `v`

### `token(name, fallback)`

`ui.token(name, fallback)`: an explicit palette token with a fallback colour.

**Parameters**

- `name`
- `fallback`

### `common(enabled, tooltip, font, bg, fg, role, name, grow, minSize, maxSize, focusable, tabTitle, tabImage, cursor)`

Props every primitive accepts.

**Parameters**

- `enabled`
- `tooltip`
- `font`
- `bg`
- `fg`
- `role`
- `name`
- `grow`
- `minSize`
- `maxSize`
- `focusable`
- `tabTitle`
- `tabImage`
- `cursor`

### `box(gap, padding, uniform)`

Boxes: hbox, vbox, zbox, frames, scroll boxes.

**Parameters**

- `gap`
- `padding`
- `uniform`

### `control(padding, image, spacing, imagePosition)`

Controls that draw a caption (buttons, labels, toggles).

`align`/`valign` are
combined by the `derive` rule below.

**Parameters**

- `padding`
- `image`
- `spacing`
- `imagePosition`

### `composite({, width, height)`

Props that become more than one attribute, or share one.

`{ keys, check, rule }`.

**Parameters**

- `{`
- `width`
- `height`

**Returns**

- `size = { w, h }, width, height`: RASTERSIZE (either part may be left natural)

### `LAYOUT(RASTERSIZE, SIZE, EXPAND, MARGIN, GAP, ALIGNMENT, HOMOGENEOUS, VISIBLE, FLOATING, MINSIZE, MAXSIZE, TITLE, FONT, PADDING, SPACING, IMAGE, BORDER, ORIENTATION, TABTITLE, TABIMAGE, VALUEPOS, CMARGIN, CGAP, NMARGIN, NGAP, VISIBLECOLUMNS, VISIBLELINES, WORDWRAP, TEXTWRAP, IMAGEPOSITION, CHILDOFFSET)`

Attributes the layout depends on: a change to one of these asks for an `iup.Refresh`.

**Parameters**

- `RASTERSIZE`
- `SIZE`
- `EXPAND`
- `MARGIN`
- `GAP`
- `ALIGNMENT`
- `HOMOGENEOUS`
- `VISIBLE`
- `FLOATING`
- `MINSIZE`
- `MAXSIZE`
- `TITLE`
- `FONT`
- `PADDING`
- `SPACING`
- `IMAGE`
- `BORDER`
- `ORIENTATION`
- `TABTITLE`
- `TABIMAGE`
- `VALUEPOS`
- `CMARGIN`
- `CGAP`
- `NMARGIN`
- `NGAP`
- `VISIBLECOLUMNS`
- `VISIBLELINES`
- `WORDWRAP`
- `TEXTWRAP`
- `IMAGEPOSITION`
- `CHILDOFFSET`

### `known(def)`

The props a primitive knows, as a set (cached on the definition).

**Parameters**

- `def`

### `validate(def, props)`

Development-mode checks of one element's props (see the module header).

**Parameters**

- `def`
- `props`

### `attributes(def, props[, text[, typed_only]])`

The attribute map `props` asks for on primitive `def`.

**Parameters**

- `def` `table`: the primitive (from `core.lui.primitives`)
- `props` `table`: the element's props
- `text` `string`: the element's text children, for a primitive with `content`
- `typed_only` `boolean`: leave out the `iup` namespace (for validation)

**Returns**

- `table`: `{ ATTR = value }`
- `table|nil`: the attributes that came from palette tokens (`{ BGCOLOR = true }`)


[← API Reference](API-Reference)
