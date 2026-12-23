# core.lib.tree

Move widgets between (and within) containers without rebuilding them.

### Why this is not just IupDetach + IupAppend

`IupDetach` opens with `IupUnmap` (`iup_childtree.c`), and `IupUnmap` **destroys
the native window of the widget and of everything under it**. Re-attaching then
calls `IupMap`, which builds that whole subtree again from nothing: new HWNDs,
re-applied attributes, re-created fonts and images, a fresh first paint.

For a status-bar icon that is a flash. For an extension's tab page -- a tree of
hundreds of controls -- it is a complete teardown and rebuild of every window on
that page, and it is why dragging a tab to a new position appeared to refresh
the entire app: nothing about the *content* changed, but every pixel of it was
thrown away and redrawn.

`IupReparent` exists for exactly this case. It performs the same Lua-side tree
surgery and fires the same `ChildRemoved`/`ChildAdded` class methods the detach
path does -- so `IupFlatTabs` still shuffles its position-indexed `TABTITLE`
attributes and still picks a new current tab -- but tells the native system with
a single `SetParent`. No unmap, no remap, no rebuilt windows. Reordering inside
one parent is cheaper still: `iupdrvReparent` compares the old and new parent
HWNDs and skips the `SetParent` entirely, leaving a pure list reorder that the
next layout pass turns into a `SetWindowPos`.

### Why it still falls back

`IupReparent` returns `IUP_ERROR` in four cases, and only one of them is a real
refusal worth reacting to:

  * the widget is already exactly where it is being asked to go -- a no-op, and
    success as far as callers here are concerned;
  * one of the two is mapped and the other is not. Normal during startup, when
    the tree is assembled before `IupShow`;
  * the destination would become its own descendant, or its child type forbids
    another child.

Since only the *tree* can distinguish "declined" from "already done", a refusal
is checked against the tree rather than trusted. If the widget is in place there
is nothing left to do; otherwise the detach/attach path runs exactly as before.

### `indexOf(iup, parent, widget)`

Position (0-based) of `widget` among `parent`'s children, or `nil`.

Compares through `core.lib.handle`, never with `==`: the binding mints a fresh
userdata per push, so a raw comparison never matches.

**Parameters**

- `iup` `table`: the IUP binding
- `parent` `userdata`: the container to scan
- `widget` `userdata`: the child to find

**Returns**

- `number|nil`: 0-based position

### `place(iup, parent, widget[, ref])`

Put `widget` into `parent`, immediately before `ref`.

`ref` must be a current child of `parent`; pass `nil` to append. Matches
`IupInsert`/`IupReparent`, where the reference child is the one the moved widget
lands *in front of*.

**Parameters**

- `iup` `table`: the IUP binding
- `parent` `userdata`: the destination container
- `widget` `userdata`: the widget to move
- `ref` `userdata`: insert before this child; appends when omitted

**Returns**

- `boolean`: `true` when the widget kept its native window, `false` when it
  was detached and re-attached and therefore needs mapping again


[← API Reference](API-Reference)
