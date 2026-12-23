# imgui.scintilla.document

A new empty document with no references (Document::Document).

### `from_handle(handle)`

The document a handle names, or nil once it has been released.

**Parameters**

- `handle`

### `Doc:release()`

Drop a reference; a document nobody refers to is forgotten (Document::Release).

### `Doc:line_start(line)`

Document::LineStart: past the last line is the end of the text.

**Parameters**

- `line`

### `Doc:line_end(line)`

Document::LineEnd: where the line's text stops, before its line end characters.

**Parameters**

- `line`

### `Doc:line_from_position(pos)`

Document::LineFromPosition.

**Parameters**

- `pos`

### `Doc:outside_char(pos, dir)`

Document::MovePositionOutsideChar: never inside a UTF-8 sequence or between CR and LF.

**Parameters**

- `pos`
- `dir`

### `Doc:next_position(pos, dir)`

Document::NextPosition: one character on, a CR LF pair counting as one.

**Parameters**

- `pos`
- `dir`

### `Doc:next_word_start(pos, delta)`

Document::NextWordStart (SCI_WORDLEFT / SCI_WORDRIGHT).

**Parameters**

- `pos`
- `delta`

### `Doc:extend_word_select(pos, delta, only_word)`

Document::ExtendWordSelect (SCI_WORDSTARTPOSITION / SCI_WORDENDPOSITION).

**Parameters**

- `pos`
- `delta`
- `only_word`

### `Doc:vc_home_position(pos)`

Document::VCHomePosition: the first non-blank of the line, or its start when already there.

**Parameters**

- `pos`

### `Doc:column(pos)`

Document::GetColumn: tabs go to the next tab stop, every other character is one column.

**Parameters**

- `pos`

### `Doc:find_column(line, column)`

Document::FindColumn.

**Parameters**

- `line`
- `column`

### `Doc:set_line_indentation(line, indent)`

Document::SetLineIndentation (tabs then spaces, as USETABS=YES does).

**Parameters**

- `line`
- `indent`

### `Doc:begin_undo()`

UndoHistory::BeginUndoAction: what follows is one undo step.

### `Doc:delete_undo_history()`

SCI_EMPTYUNDOBUFFER: the history goes and the document counts as saved.

### `Doc:set_save_point()`

SCI_SETSAVEPOINT; every view hears SCN_SAVEPOINTREACHED.

### `Doc:insert_string(pos, s)`

Document::InsertString.

Returns the number of bytes inserted (0 when refused).

**Parameters**

- `pos`
- `s`

### `Doc:delete_chars(pos, len)`

Document::DeleteChars.

**Parameters**

- `pos`
- `len`

### `Doc:undo()`

Document::Undo.

Returns where the caret belongs, or -1 when nothing was undone.

### `Doc:redo()`

Document::Redo.

### `Doc:start_styling(pos)`

SCI_STARTSTYLING.

**Parameters**

- `pos`

### `Doc:set_style_for(len, style)`

SCI_SETSTYLING (Document::SetStyleFor).

**Parameters**

- `len`
- `style`

### `Doc:clear_style()`

SCI_CLEARDOCUMENTSTYLE.

### `Doc:set_lexer(name, id)`

SCI_SETLEXERLANGUAGE / SCI_SETLEXER: "" is the container, which styles the text itself.

**Parameters**

- `name`
- `id`

### `Doc:ensure_styled_to(pos)`

Document::EnsureStyledTo: lex up to `pos` if the lexer has not got there yet.

**Parameters**

- `pos`

### `Doc:colourise(from, to)`

SCI_COLOURISE.

**Parameters**

- `from`
- `to`

### `Doc:marker_add(line, number)`

SCI_MARKERADD.

Returns the marker's handle, or -1.

**Parameters**

- `line`
- `number`

### `Doc:marker_delete(line, number)`

SCI_MARKERDELETE; -1 removes every marker of the line.

**Parameters**

- `line`
- `number`

### `Doc:marker_delete_all(number)`

SCI_MARKERDELETEALL; -1 removes every marker.

**Parameters**

- `number`

### `Doc:marker_get(line)`

SCI_MARKERGET: a bit per marker number on the line.

**Parameters**

- `line`

### `Doc:marker_next(line, mask, dir)`

SCI_MARKERNEXT / SCI_MARKERPREVIOUS.

**Parameters**

- `line`
- `mask`
- `dir`

### `Doc:indicator_fill(indicator, pos, len, value)`

SCI_INDICATORFILLRANGE: ranges stay sorted and apart.

**Parameters**

- `indicator`
- `pos`
- `len`
- `value`

### `Doc:indicator_clear(indicator, pos, len, quiet)`

SCI_INDICATORCLEARRANGE.

**Parameters**

- `indicator`
- `pos`
- `len`
- `quiet`

### `Doc:indicator_value_at(indicator, pos)`

SCI_INDICATORVALUEAT.

**Parameters**

- `indicator`
- `pos`


[← API Reference](API-Reference)
