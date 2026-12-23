# core.imgui.Layout

IUP's layout, in Lua, for the ImGui host's element tree.

A port of `iupLayoutCompute` (iup_layout.c, iup_classbase.c) with Lunar's patch
series applied, in IUP's three passes:

1. Natural size, bottom-up (`iupBaseComputeNaturalSize`): the user size (SIZE or
   RASTERSIZE, the one set last) wins for a control in each dimension it sets; a
   container takes the larger of its user size and what its children need. EXPAND is
   combined on the way up: a container only expands where its own EXPAND (default
   YES, inherited from enclosing containers) and some child allow it.
2. Current size, top-down (`iupBaseSetCurrentSize`): an element that expands in a
   direction takes the size its parent offers there, otherwise its natural size;
   without SHRINK a container never goes below its natural size.
3. Position, top-down, in dialog client coordinates.

Passes 2 and 3 happen together here (`L.place`), because a box positions a child
right after deciding its size, exactly as IUP's SetChildrenCurrentSize and
SetChildrenPosition do one after the other.

Lunar's patch 0008 is in `M.minContent` (iupLayoutMinContent) and in the boxes: a box
narrower than its content takes the difference back from its expanding children in
proportion to what each can spare.

### `L.expand(el)`

Expand flags of a computed child: (horizontal, vertical) booleans, and the raw bits.

**Parameters**

- `el`

### `L.visible(el)`

Laid out by its parent?

(not FLOATING; VISIBLE=NO still takes its space, as in IUP)

**Parameters**

- `el`

### `L.currentSize(el, w, h)`

iupBaseSetCurrentSize: the size an element takes when offered (w, h).

**Parameters**

- `el`
- `w`
- `h`

### `L.place(el, x, y, w, h)`

Give a child the rect (x, y, w, h): it takes its current size by IUP's rule, sits at
(x, y), and lays out its own children.

**Parameters**

- `el`
- `x`
- `y`
- `w`
- `h`

### `L.set(el, x, y, w, h)`

Put a child exactly at (x, y, w, h), bypassing the expand rule (for containers
that size their children themselves, like a split's two panes).

**Parameters**

- `el`
- `x`
- `y`
- `w`
- `h`

### `placeChildren(el, st)`

Lay out an element's children inside its (already set) rect.

**Parameters**

- `el`
- `st`

### `placeFloating(el, st, parent_st)`

A FLOATING child keeps its natural size; POSITION ("x,y") says where it goes.

As
iBaseSetPositionAttrib stores it in ih->x/ih->y, it is in the native parent's
coordinates: void containers (the boxes, split) have no window and pass those through,
so a floating label in an hbox inside a flat frame sits at POSITION from the frame.

**Parameters**

- `el`
- `st`
- `parent_st`

### `natural(el)`

An element's natural size, computing its subtree.

**Parameters**

- `el`

### `layout(el, x, y, w, h)`

Lay out any subtree in a rect (used by tests and by overlays that host a tree).

**Parameters**

- `el`
- `x`
- `y`
- `w`
- `h`


[← API Reference](API-Reference)
