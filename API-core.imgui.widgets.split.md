# core.imgui.widgets.split

IupSplit on the ImGui host: a port of iup_split.c with Lunar's patches (patch 0008:
the sash stops where a side runs out of room, content1/content2; patch 0005: SASH grip,
HLCOLOR; the VISIBLE and BARSIZE rules that keep the bar off hidden tabs).

The first child is the internal bar, an IupFlatSeparator. Layout follows the C:
iSplitComputeNaturalSizeMethod sums the children along the split plus the bar and turns
VALUE=-1 into the first child's share; iSplitSetChildrenCurrentSizeMethod gives the
first child ceil(total * VALUE / 1000), cropped to what each side cannot give up, and
each child takes its current size by iupBaseSetCurrentSize (so a child that does not
expand keeps its natural size, as in IUP).

### `CLIENTSIZE(e, s)`

iSplitGetClientSizeAttrib

**Parameters**

- `e`
- `s`


[← API Reference](API-Reference)
