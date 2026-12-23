# core.imgui.Element

The retained half of the ImGui host: one element per `iup.*` constructor call.

IUP keeps a widget tree in C and paints it when the OS asks. Dear ImGui keeps
nothing and paints everything every frame. This module is the bridge: the tree
IUP used to keep, held in Lua, with IUP's attribute rules (inheritance, class
defaults, internal `_IUP` names, handle-valued attributes) and iuplua's way of
binding callbacks (`function btn:flat_action() ... end`). `core.imgui.Runtime`
walks it every frame and issues the immediate-mode draw calls.

An element is a plain table with a metatable, so `elem.TITLE = "x"`,
`elem.title`, `iup.SetAttribute(elem, "TITLE", "x")` and a constructor table
`{ TITLE = "x" }` all land in the same store, exactly as under iuplua.

### `hooks(invalidate, destroyed)`

Hooks the runtime installs: invalidate(el, what) is called after any change that
needs a new layout ("layout") or only a repaint ("paint").

**Parameters**

- `invalidate`
- `destroyed`

### `NOINHERIT(TITLE, VALUE, RASTERSIZE, SIZE, USERSIZE, EXPAND, NAME, MARGIN, GAP, CMARGIN, CGAP, NMARGIN, NCMARGIN, NGAP, NCGAP, ALIGNMENT, HOMOGENEOUS, NORMALIZESIZE, EXPANDCHILDREN, ORIENTATION, IMAGE, IMPRESS, IMINACTIVE, IMAGEINACTIVE, IMAGEPRESS, IMAGEHIGHLIGHT, TIP, VISIBLE, FLOATING, MINSIZE, MAXSIZE, POSITION, CX, CY, TABTITLE, TABIMAGE, TABVISIBLE, TABACTIVE, TABTIP, ACTION, THEMEROLE, CANFOCUS, RUN, TIME, COUNT, VALUEPOS, CARETPOS, SELECTION, SELECTIONPOS, BORDER, CORNERRADIUS, GRADIENTCOLOR, GRADIENTDIRECTION, PADDING, SPACING, IMAGEPOSITION, TEXTALIGNMENT, CHILDOFFSET, SCROLLBAR, READONLY, MULTILINE, PASSWORD, CUEBANNER, MASK, NC, FILTER, PLACEMENT, SCREENPOSITION, MAXIMIZED, CLIENTSIZE, BARSIZE, SHOWGRIP, DIRECTION, DRAWCOLOR, DRAWSTYLE, DRAWFONT, DRAWLINEWIDTH, DRAWTEXTALIGNMENT, DRAWTEXTWRAP, DRAWTEXTELLIPSIS, DRAWTEXTCLIP, DRAWTEXTLAYOUTCENTER, DRAWTEXTORIENTATION, DRAWMAKEINACTIVE, DRAWBGCOLOR, SHOWTABS, TABSACTIVELINE, ITEMRADIUS, ITEMMARKERCOLOR, SWITCH, SWITCHPOS, CHECKRADIUS, SB_INSET, FITCONTENT, BORDERSHEENCOLOR, NATIVETEXTSCROLL, STYLE, HLCOLOR, HOSTTABOWNERID)`

Attributes IUP registers as not inherited on every class.

Everything else that is
not internal (`_IUP...`) is inherited, as IUP does with unregistered names.
GAP/MARGIN are here because Lunar's patch 0005 made them local.

**Parameters**

- `TITLE`
- `VALUE`
- `RASTERSIZE`
- `SIZE`
- `USERSIZE`
- `EXPAND`
- `NAME`
- `MARGIN`
- `GAP`
- `CMARGIN`
- `CGAP`
- `NMARGIN`
- `NCMARGIN`
- `NGAP`
- `NCGAP`
- `ALIGNMENT`
- `HOMOGENEOUS`
- `NORMALIZESIZE`
- `EXPANDCHILDREN`
- `ORIENTATION`
- `IMAGE`
- `IMPRESS`
- `IMINACTIVE`
- `IMAGEINACTIVE`
- `IMAGEPRESS`
- `IMAGEHIGHLIGHT`
- `TIP`
- `VISIBLE`
- `FLOATING`
- `MINSIZE`
- `MAXSIZE`
- `POSITION`
- `CX`
- `CY`
- `TABTITLE`
- `TABIMAGE`
- `TABVISIBLE`
- `TABACTIVE`
- `TABTIP`
- `ACTION`
- `THEMEROLE`: inherits, which Lunar relies on
- `CANFOCUS`
- `RUN`
- `TIME`
- `COUNT`
- `VALUEPOS`
- `CARETPOS`
- `SELECTION`
- `SELECTIONPOS`
- `BORDER`
- `CORNERRADIUS`
- `GRADIENTCOLOR`
- `GRADIENTDIRECTION`
- `PADDING`
- `SPACING`
- `IMAGEPOSITION`
- `TEXTALIGNMENT`
- `CHILDOFFSET`
- `SCROLLBAR`
- `READONLY`
- `MULTILINE`
- `PASSWORD`
- `CUEBANNER`
- `MASK`
- `NC`
- `FILTER`
- `PLACEMENT`
- `SCREENPOSITION`
- `MAXIMIZED`
- `CLIENTSIZE`
- `BARSIZE`
- `SHOWGRIP`
- `DIRECTION`
- `DRAWCOLOR`
- `DRAWSTYLE`
- `DRAWFONT`
- `DRAWLINEWIDTH`
- `DRAWTEXTALIGNMENT`
- `DRAWTEXTWRAP`
- `DRAWTEXTELLIPSIS`
- `DRAWTEXTCLIP`
- `DRAWTEXTLAYOUTCENTER`
- `DRAWTEXTORIENTATION`
- `DRAWMAKEINACTIVE`
- `DRAWBGCOLOR`
- `SHOWTABS`
- `TABSACTIVELINE`
- `ITEMRADIUS`
- `ITEMMARKERCOLOR`
- `SWITCH`
- `SWITCHPOS`
- `CHECKRADIUS`
- `SB_INSET`
- `FITCONTENT`
- `BORDERSHEENCOLOR`
- `NATIVETEXTSCROLL`
- `STYLE`
- `HLCOLOR`
- `HOSTTABOWNERID`

**Returns**

- `fallback only`: core.imgui.attrs (IUP's registrations) decides first

### `INHERIT(BGCOLOR, FGCOLOR, FONT, ACTIVE)`

Values that are colours/fonts IUP inherits for every class (listed for clarity; the
default rule already inherits them).

**Parameters**

- `BGCOLOR`
- `FGCOLOR`
- `FONT`
- `ACTIVE`

### `isTrue(v)`

iupStrBoolean: "1", "YES" or "ON" in any case (a Lua true too, for internal flags).

**Parameters**

- `v`

### `new(classname, init)`

Create an element of `class` from a constructor table (children in the array part,
attributes as upper-case keys, callbacks as functions).

**Parameters**

- `classname`
- `init`

### `setAttribute(el, name, value)`

Store an attribute.

Class setters (`class.set[NAME]`) run first; a setter that
returns `false` keeps the value out of the store (IUP's "do not store" return).

**Parameters**

- `el`
- `name`
- `value`

### `SETTERS()`

Names some class (or every class) has a setter for; only these need the walk below.

### `notifyChildren(el, st, name, value, handle)`

iAttribNotifyChildren (iup_attrib.c): an inheritable attribute set on an element reaches
each descendant that holds no value of its own, through that descendant's class setter
(nothing is stored there).

Reading inherits by itself; this is for the setters with side
effects, such as the fork's split VISIBLE rule that clears the bar's own VISIBLE when a
tab shows its page.

**Parameters**

- `el`
- `st`
- `name`
- `value`
- `handle`

### `commonSet()`

Setters every class shares (IUP's base class).

Returning false keeps the value out of
the store; anything else stores it as usual.

### `getAttribute(el, name)`

Read an attribute: class getter, own value, inherited value, class default.

**Parameters**

- `el`
- `name`

### `globals()`

Defaults IUP takes from the driver (`DLGBGCOLOR`, `DLGFGCOLOR`, `DEFAULTFONT`).

### `own(el, name)`

Raw own value, without getters, inheritance or defaults (IupGetAttribute's
`iupAttribGet`).

Used by layout for EXPAND/SIZE that must not inherit.

**Parameters**

- `el`
- `name`

### `autoName(el)`

The element's name, giving it IUP's automatic one ("_IUP_NAME(...)", registered so
IupGetHandle finds it) when it has none: what IupGetName returns for a child a
VALUE attribute reports.

**Parameters**

- `el`

### `insert(parent, ref_child, child)`

iChildTreeInsert: before ref_child (the first child when nil), except that an internal
first child (a split's sash, a flat control's scrollbar) stays first.

**Parameters**

- `parent`
- `ref_child`
- `child`

### `appendInternal(parent, child, first)`

Add a child the class owns (IUP_INTERNAL): it counts in GetChild/GetChildCount like
IUP's, box layout skips it, and its owner sizes and places it.

`first` puts it in
front (iChildTreeInsertFirst), otherwise it goes last (iupChildTreeAppend).

**Parameters**

- `parent`
- `child`
- `first`

### `userChildren(el)`

The children that are not internal, in order.

**Parameters**

- `el`

### `call(el, name, ...)`

Call a callback by its IUP name (`ACTION`, `FLAT_ACTION`, `BUTTON_CB`...).

Returns
the callback's result, or nil when none is set. Errors are reported through
`M.hooks.error` (the runtime logs them) instead of tearing down the frame loop.

**Parameters**

- `el`
- `name`
- `...`


[← API Reference](API-Reference)
