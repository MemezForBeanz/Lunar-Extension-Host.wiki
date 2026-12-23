# core.imgui.widgets.boxes

IUP's layout containers on the ImGui host: hbox, vbox, zbox, fill, cbox, gridbox,
normalizer, backgroundbox, radio, sbox, user, frame.

Each is a port of its iup_<name>.c ComputeNaturalSize / SetChildrenCurrentSize /
SetChildrenPosition, with Lunar's patches: GAP and MARGIN are local (0005), and a box
narrower than its content takes the difference back from its expanding children in
proportion to what each can spare (0008).

`type` is IupGetClassType's answer, the class's nativetype: the boxes, the fill and the
normalizer are "void" (no native window: positions and the native parent pass through
them), IupUser is "other".


[← API Reference](API-Reference)
