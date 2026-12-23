# core.imgui.widgets.flatlist

IupFlatList, ported from iup_flatlist.c (Lunar's fork: patches 0003, 0005 and 0006).

The C control keeps its items in an array of { title, image, fg_color, bg_color, tip,
font, selected } and draws them with the flat drawing functions; so does this module.
Items are not element attributes: "1", "IMAGE2", "ITEMFGCOLOR3"... reach the item array
through the class's id setters and getters, as IUP's IDVALUE / IMAGE / ITEMFGCOLOR id
registrations do, and REMOVEITEM=ALL empties the array whatever wrote it.

The internal callbacks iFlatListCreateMethod installs (K_UP, K_DOWN, K_sUP, K_sDOWN,
K_cUP, K_cDOWN, K_ANY, K_PGUP, K_PGDN) are installed the same way, as the element's own
callbacks, so the runtime's IupKeyCallKeyCb propagation reaches them and an
application's K_ANY replaces the type-ahead, as on IUP.

With BORDER=YES (the canvas default) the control has WS_BORDER: a 1 px frame outside
the client area. Without FLATSCROLLBAR, SCROLLBAR (default YES) gives the native
Win32 bars (core.imgui.widgets.winscrollbar), shown while the view is smaller than
the content (YAUTOHIDE/XAUTOHIDE are always YES).

### `ITEMFONTSTYLE(e, st, pos, value)`

iFlatListSetItemFontStyleAttrib

**Parameters**

- `e`
- `st`
- `pos`
- `value`

### `ITEMFONTSIZE(e, st, pos, value)`

iFlatListSetItemFontSizeAttrib (the C passes the style words as the size: the size
printed is the first of them, "%d" of a string pointer; the face and value are kept
here, as the intent is plain)

**Parameters**

- `e`
- `st`
- `pos`
- `value`

### `INSERTITEM(e, st, pos, value)`

iFlatListSetInsertItemAttrib

**Parameters**

- `e`
- `st`
- `pos`
- `value`

### `xyToPos(e, st, x, y)`

IupConvertXYToPos: dialog client coordinates in, the 1-based item or -1

**Parameters**

- `e`
- `st`
- `x`
- `y`

### `VALUESTRING(e, st, v)`

iFlatListSetValueStringAttrib

**Parameters**

- `e`
- `st`
- `v`

### `APPENDITEM(e, st, v)`

iFlatListSetAppendItemAttrib

**Parameters**

- `e`
- `st`
- `v`

### `REMOVEITEM(e, st, v)`

iFlatListSetRemoveItemAttrib

**Parameters**

- `e`
- `st`
- `v`

### `TOPITEM(e, st, v)`

iFlatListSetTopItemAttrib

**Parameters**

- `e`
- `st`
- `v`

### `FLATSCROLLBAR(e, st, v)`

iFlatListSetFlatScrollbarAttrib

**Parameters**

- `e`
- `st`
- `v`

### `MULTIPLE(e, st)`

iFlatListSetMultipleAttrib / SetShowDragDropAttrib: valid only before map

**Parameters**

- `e`
- `st`


[← API Reference](API-Reference)
