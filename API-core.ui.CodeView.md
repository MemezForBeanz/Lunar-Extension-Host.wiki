# core.ui.CodeView

A code view: monospaced text with line numbers, syntax colour, and the hooks a
language feature needs (diagnostic marks, hover, typed characters, a caret).

It wraps the Scintilla widget (`require("sci")`, core.imgui.widgets.scintilla) and
**knows nothing about language servers**. `core.ui.CodeBinder` connects one to
a server; a pane that only shows JSON or a log uses it bare.

**It themes itself.** Every colour comes from the active theme's palette
(`core.ui.ThemeReactor`) and is recomputed on a theme switch: the surface and
text from the page roles, syntax from `accentBright`, `success`, `warning` and
`info`, diagnostics from `error`, `warning` and `info`. A syntax colour that
would be hard to read on the surface is pulled toward the text colour until it
reaches 4.5:1, so a light theme's yellow does not become invisible code.

**It draws its own scrollbars.** Scintilla's are Win32 scrollbars, which no
theme reaches; they are turned off and replaced by two thin bars drawn with
the same colours as every other flat scrollbar.

Without Scintilla in the build (`CodeView.available()` is false) the view is a
plain read-only text box: the text still shows, the marks and hooks are inert.

Lines and columns are zero-based; columns are **bytes** of UTF-8, which is what
Scintilla counts.

### `core.ui.codeview:available()`

Is the real code view (Scintilla) in this build?

### `core.ui.codeview.LANGUAGES(text, styles)`

What each language looks like: its Scintilla lexer, keyword lists, and which
theme role colours each lexer style.

Roles: `comment`, `keyword`, `type`,
`string`, `number`, `preprocessor`, `operator`, `property`, `error`.

**Parameters**

- `text`
- `styles`

### `core.ui.codeview:languageOf(path)`

The language a file name suggests, or `"text"`.

**Parameters**

- `path`

### `core.ui.codeview:contrast(a, b)`

The WCAG contrast ratio between two `"R G B"` colours.

**Parameters**

- `a`
- `b`

### `core.ui.codeview:readable(color, surface, text[, ratio=4.5])`

`color`, pulled toward `text` just far enough to read on `surface`.

**Parameters**

- `color` `string`
- `surface` `string`
- `text` `string`
- `ratio` `number`: the contrast to reach

### `core.ui.codeview:colors(palette)`

The colours a code view uses, worked out from a theme palette.

**Parameters**

- `palette` `table`: `"R G B"` strings (`core.classes.Themes.Theme`)

**Returns**

- `table`: `surface`, `text`, `muted`, `selection`, `caret_line`, `gutter`,
  `scroll`, `scroll_hover`, `scroll_press`, the syntax roles, and `severity[1..4]`

### `core.ui.codeview:diffColors(p)`

Comparison backgrounds and syntax colours with contrast checked against
every possible row tint, using the same WCAG helpers as ordinary code text.

**Parameters**

- `p`

### `core.ui.codeview:new(iup[, opts])`

Create a code view.

**Parameters**

- `iup` `userdata`
- `opts` `table`
  - `opts.language` `string`: a key of `CodeView.LANGUAGES`
  - `opts.read_only` `boolean`
  - `opts.line_numbers` `boolean`
  - `opts.wrap` `boolean`: wrap long lines
  - `opts.framed` `boolean`: draw the standard recessed edge around it
  - `opts.text` `string`

### `core.ui.codeview:widget()`

The widget to put in a layout.

### `core.ui.codeview:control()`

The text control itself (an `iup.scintilla`, or an `iup.text` without Scintilla).

### `core.ui.codeview:restyle()`

Put the control's own look back after a generic theme pass.

FONT and FGCOLOR on IupScintilla rewrite every style, and both are inherited, so
theming anything above this control undoes the code font and the language colours.
The lexer keeps its place: only the style table needs writing again.

### `core.ui.codeview:setText(text)`

Replace the text.

Diagnostics are cleared: they described the old text.

**Parameters**

- `text`

### `core.ui.codeview:text()`

The current text.

### `core.ui.codeview:setTranscript(text, fragments)`

Update streaming text without moving a selection or a scrolled-back viewport.

**Parameters**

- `text`
- `fragments`

### `core.ui.codeview:setLanguage(language)`

Change the language (a key of `CodeView.LANGUAGES`; unknown means plain text).

**Parameters**

- `language`

### `core.ui.codeview:_lexText(text, language)`

Style a transcript with lexer-coloured fragments and optional byte-range overlays.

The lexer styles are copied to shared colour roles so adjacent languages coexist.

**Parameters**

- `text`
- `language`

### `core.ui.codeview:styleRanges(ranges)`

Apply contrast-safe role colours.

No server or protocol knowledge lives here.

**Parameters**

- `ranges`

### `core.ui.codeview:setReadOnly(read_only)`

Allow or refuse edits.

**Parameters**

- `read_only`

### `core.ui.codeview:isModified()`

Has the text changed since it was loaded or `markSaved` was called?

### `core.ui.codeview:markSaved()`

Say the text is now what is on disk.

### `core.ui.codeview:caret()`

Where the caret is.

**Returns**

- `number`: line
- `number`: byte column

### `core.ui.codeview:pointOf(line, column)`

Screen position of a place in the text: `{ x, y, line_height }`, `y` being the
top of its line.

For anchoring a popup.

**Parameters**

- `line`
- `column`

### `core.ui.codeview:wordAt(line, column)`

The identifier around a column: where it starts and ends on the line, and its text.

**Parameters**

- `line`
- `column`

**Returns**

- `number`: start column
- `number`: end column
- `string`

### `core.ui.codeview:lineText(line)`

One line's text, without its line ending.

**Parameters**

- `line`

### `core.ui.codeview:lineCount()`

How many lines there are.

### `core.ui.codeview:replace(line, from_column, to_column, text)`

Replace a stretch of one line (an accepted completion).

**Parameters**

- `line`
- `from_column`
- `to_column`
- `text`

### `core.ui.codeview:goTo(line, column, end_line, end_column)`

Move the caret to a place and bring it into view, a third of the way down.

With an end, the range is selected, which is how a destination is pointed out.

**Parameters**

- `line`
- `column`
- `end_line`
- `end_column`

### `core.ui.codeview:focus()`

Give the view the keyboard.

### `core.ui.codeview:setDiagnostics(list)`

Mark problems in the text: a squiggle under each range and a mark in the
gutter on its line (the most severe, when a line has several).

**Parameters**

- `list` `{table,...}`: each `{ line, column, end_line, end_column, severity, message }`;
  `severity` is 1 (error) to 4 (hint)

### `core.ui.codeview:diagnosticsAt(line, column)`

The diagnostics covering a place, most severe first.

**Parameters**

- `line`
- `column`

### `core.ui.codeview:diagnosticsOnLine(line)`

The diagnostics on a line, most severe first.

**Parameters**

- `line`

### `core.ui.codeview:onChange(fn)`

`fn(text)` after the user edits.

**Parameters**

- `fn`

### `core.ui.codeview:onHover(fn)`

`fn(line, column, point)` when the pointer rests on text; `fn(nil)` when it moves on.

**Parameters**

- `fn`

### `core.ui.codeview:onChar(fn)`

`fn(character)` after a single character is typed.

**Parameters**

- `fn`

### `core.ui.codeview:onCaret(fn)`

`fn(line, column)` when the caret moves.

**Parameters**

- `fn`

### `core.ui.codeview:onKey(fn)`

`fn(key) -> handled` before the view acts on a key.

**Parameters**

- `fn`

### `core.ui.codeview:onClick(fn)`

`fn(line, column, status) -> handled` on a left press on text.

**Parameters**

- `fn`

### `core.ui.codeview:onScroll(fn)`

`fn()` when the view scrolls.

**Parameters**

- `fn`

### `core.ui.codeview:onBlur(fn)`

`fn()` when the view loses the keyboard.

**Parameters**

- `fn`

### `core.ui.codeview:firstVisibleLine()`

First displayed row, for linked read-only comparison panes.

### `core.ui.codeview:scrollToLine(line)`

Scroll without moving the caret or taking keyboard focus.

**Parameters**

- `line`

### `core.ui.codeview:setSourceRows(sources, rows)`

Colour projected rows from complete source documents.

Lexing the originals
preserves multiline comments and strings across collapsed sections; inline
comparisons may contain two entirely different languages in one surface.

**Parameters**

- `sources`
- `rows`

### `core.ui.codeview:setLineDecorations(rows)`

Overlay comparison rows without replacing syntax or diagnostic styles.

Reserved markers 20..23 and indicators 20..21 belong to this surface. Their
colours use existing palette roles and a very light background mix so code
retains its contrast in every bundled light and dark theme.

**Parameters**

- `rows`


[← API Reference](API-Reference)
