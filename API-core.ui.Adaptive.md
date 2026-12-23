# core.ui.Adaptive

Pages that fit the pane they are in.

A tool page can land in a split pane a third of the window wide, so its layout has to
answer to the pane's width, not the screen's. Below `NARROW` a rail and its work area stack
instead of clipping. Report the width with `ctx:fitPage(panel, fit)`.

### `railPage(iup, opts)`

`L.railPage` that stacks when the pane is narrow.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `side`, `main`, `width`, as `L.railPage`, and `side_expand`: how the side
  column fills a stack, default "HORIZONTAL" (its natural height)

**Returns**

- `ihandle`: the page
- `function`: `fit(width)`

### `segmented(iup, opts)`

Two to five joined options, one chosen, that fill the row.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `labels`, `value_pos` (0 based), `on_change` `fn(position)`, 0 based

**Returns**

- the control; `VALUEPOS` chooses, and `SetAttributeId(w, "TITLE", i, text)` relabels

### `setSecondPane(iup, split, second, open, value[, anchor])`

Show or hide the second pane of a split; its room goes to the first while hidden.

Not IupSplit's AUTOHIDE: that stores VISIBLE=YES on the panes, which then show through
whichever tab is in front. The split needs a MINMAX that reaches 1000.

**Parameters**

- `iup` `userdata`
- `split`
- `second`: the split's second child
- `open` `boolean`
- `value` `number`: where the sash sits while open, per mille
- `anchor`: see `Kit.show`


[← API Reference](API-Reference)
