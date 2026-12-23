# core.imgui.widgets.badge

A badge: a short word in a thin outline, such as where a row's data came from.

A word given as "*Word" is drawn filled instead (a cool glass tint, a fainter edge), so
two kinds of badge side by side are told apart without reading them.

`flatrows` draws its rows' BADGES with it and `flatlabel` draws itself as one (BADGE=YES),
so a badge in a list and the same badge on a card look alike.

### `font(font)`

The font of a badge beside text in `font`: one size under it.

**Parameters**

- `font` `string`: a FONT value

### `size(font, text)`

A badge's size, with the line it stands on no higher than it needs.

**Parameters**

- `font`
- `text`

### `filledColors(color)`

A filled badge's fill, text and edge for a word drawn in `color`: a cool steel-blue
glass pill with near-white text by night (a light `color`), a pale cool tint with deep
ink and a hairline by day.

Cool, so it never washes out on a selected grey row; the text
keeps >= 7:1 on the fill in either mode.

**Parameters**

- `color`

### `draw(dc, x, y, text, color, font)`

Draw one badge with its top left corner at x, y, and return its width.

**Parameters**

- `dc` `table`: the draw context
- `x` `number`
- `y` `number`
- `text` `string`: the word
- `color` `number`: a packed colour, for the word and its outline
- `font` `table`: from `font`

**Returns**

- `number`


[← API Reference](API-Reference)
