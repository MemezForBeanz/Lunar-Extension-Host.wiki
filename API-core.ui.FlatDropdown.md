# core.ui.FlatDropdown

A dropdown drawn by IUP itself instead of the native combo box.

An `IupDropButton` whose drop child is an `IupFlatList`, themed through the
`dropbutton` and `dropdown_list` roles, so the closed control, its border and
the open list all follow the active theme. A native `iup.list{DROPDOWN="YES"}`
follows the operating system's theme instead (a stock combo on Windows, the
desktop's GTK theme on Linux) and can't be styled to match. Use this for every
choice the user picks from a list.

It carries the fixes the Build Queue selectors arrived at:

  * The popup closes on the list's button **release**. `VALUECHANGED_CB` alone
    can't do it: the flat list fires nothing when the user re-picks the item
    that is already selected, so the popup would stay open. Closing on release
    (not press) leaves the press-time selection dispatch intact.
  * Drags and clicks on the list's own scrollbar don't count as a pick.
  * The attribute that closes it is `SHOWDROPDOWN`; `DROPDOWN` is not a
    dropbutton attribute and setting it does nothing, silently.
  * The closed caption is set from the item the code knows it picked, never
    read back out of a list that may have just been rebuilt.
  * Each dropdown gets its own drop-child handle name: the dropbutton binding
    finds its child by name, and two dropdowns sharing one would share a list.
  * The popup is sized to the button (`visible_columns`), and its height is
    capped (`max_lines`), so a long list scrolls instead of running off screen.

Keyboard, like a native combo box: Space or Enter opens it (the dropbutton's
own handling), the arrow keys move in the open list starting from the selected
item (fork patch 0003), Enter picks and closes, Escape closes. While closed,
Up/Down/Home/End change the selection directly.

Accessibility: this is a drawn control, so a screen reader announces it as a
button with its caption, not as a combo box with items. That is a known gap
against a native list (Windows UI Automation / ATK work, tracked separately).

### `core.ui.flatdropdown:new(iup[, opts])`

Create a dropdown.

**Parameters**

- `iup`: the IUP binding
- `opts` `table`
  - `opts.items` `table`: labels, in order
  - `opts.value` `number`: index of the selected item (nil shows `placeholder`)
  - `opts.placeholder` `string`: caption while nothing is selected
  - `opts.on_change` `function`: `fn(index, label)` when the **user** picks an item
  - `opts.width` `number`: fixed width in pixels
  - `opts.expand` `boolean`: fill the available width instead
  - `opts.font` `string`: IUP font for the button and the list
  - `opts.role` `string`: the closed control's theme role
  - `opts.visible_columns` `number`: popup width hint, in characters
  - `opts.max_lines` `number`: most rows the open list shows before scrolling
  - `opts.name` `string`: a stable prefix for the drop child's handle name

**Returns**

- `FlatDropdown`: with `widget` (the control to place) and `list` fields

### `core.ui.flatdropdown:setItems(items[, value])`

Replace the items, optionally selecting one.

Doesn't call `on_change`.

**Parameters**

- `items` `table`: labels, in order
- `value` `number`: index to select (nil clears the selection)

### `core.ui.flatdropdown:setValue([index])`

Select an item from code.

Doesn't call `on_change`.

**Parameters**

- `index` `number`: (nil, or out of range, shows the placeholder)

### `core.ui.flatdropdown:value()`

The selected index, or nil.

**Returns**

- `number|nil`

### `core.ui.flatdropdown:label()`

The selected label, or nil.

**Returns**

- `string|nil`

### `core.ui.flatdropdown:close()`

Close the popup if it is open.


[← API Reference](API-Reference)
