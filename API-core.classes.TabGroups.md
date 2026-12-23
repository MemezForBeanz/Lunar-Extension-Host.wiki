# core.classes.TabGroups

Extension tab groups: a tree of `iup.flattabs` strips.

A **group** is a tab whose page is itself an `iup.flattabs`. Activating the
group tab therefore reveals a second tab bar directly beneath the first, which
holds that group's member tabs. Because a group's page is just another strip,
groups nest to any depth with no extra machinery — a group inside a group is a
strip inside a strip.

### All state lives on the widgets

This class keeps **no Lua-side model at all** — not of the order, not of the
membership, and (since the duplication bug described below) not of the group
metadata either. Everything is read back out of IUP, and every attribute it
writes lives on the widget it describes:

  * `_IUPLUNAR_TABKEY` — stable key for a leaf tab (`"<manifest id>/<n>"`, or
    `"host/<id>"` for host-owned tabs). Set by `core.classes.HostAPI:addTab`.
  * `_IUPLUNAR_GROUPNAME` — display name of a group. Its **presence marks the
    widget as a group strip**; there is no separate registry to consult.
  * `_IUPLUNAR_GROUPSOURCE` — `"user"` or `"manifest"` (see the pruning rule).
  * `_IUPLUNAR_GROUPACTIVE` — the member this group was last left on.
  * `_IUPLUNAR_COLLAPSED` — YES when the group's own strip is hidden.
  * `_IUPLUNAR_GROUPHINT` — optional manifest-supplied default group path,
    applied only the first time a tab is seen.

**The `_IUP` prefix on those names is required for correctness, not style** —
see the comment on the constants below before touching them.

### Tab titles belong to the PARENT, by position

`TABTITLE` looks like a property of the page but is not. `IupFlatTabs` stores
it as a position-indexed attribute on the **strip** — `TABTITLE0`, `TABTITLE1`
— and `iFlatTabsChildAddedMethod` copies it off the child exactly once, when
the child is attached, and *only if the strip has no title at that position
already*. So setting `TABTITLE` on a page that is already attached does
nothing (this is why renaming a group appeared to do nothing), and a page
inserted into a slot a different page used to occupy can inherit the previous
occupant's title.

`_syncTitles` is therefore called after every structural change: it rewrites
every `TABTITLE<pos>` on the strip from its children. Nothing in this class
relies on IUP's one-shot copy.

### Persistence

The whole tree is serialized to the `tab_groups` setting:

    { version = 1, children = {
        { t = "tab",   key = "hello/1" },
        { t = "group", name = "Diagnostics", source = "user",
          active = "logparser/1", children = { { t = "tab", key = "logparser/1" } } },
    } }

### `core.classes.tabgroups:initialize(opts)`

Create the group manager for a root tab strip.

`opts` fields:

  * `iup` — the IUP binding
  * `root_strip` — the host's main `iup.flattabs`
  * `settings` — a `core.classes.SettingsManager` for persistence
  * `on_change` — invoked after any structural change (the host re-scopes menus)
  * `on_strip_created` — invoked with each new strip so the caller can install
    drag handlers on it (`core.classes.TabOrder:install`)
  * `on_new_group` — invoked as `fn(parent_strip)` when a strip's "+" button is
    pressed; omit to fall back to creating an auto-named group
  * `notify_tree_change` — theme hook for freshly created widgets
  * `height_cap` — base MAXSIZE height for a top-level page

**Parameters**

- `opts` `table`: construction options (see above)

### `core.classes.tabgroups:toolbarOf(widget)`

Toolbar placement is independent of group membership.

Missing values retain
the old top-toolbar arrangement; groups always keep horizontal child strips.

**Parameters**

- `widget`

### `core.classes.tabgroups:setToolbar(widget, toolbar, index)`

Place a tab or whole group on a toolbar, lifting it out of a nested group.

**Parameters**

- `widget`
- `toolbar`
- `index`

### `core.classes.tabgroups:setPanes(panes)`

Add the workspace's extra panes (`core.classes.PaneGrid`) as further roots.

A pane is a root in every way that matters: its tabs are walked, saved and restored
with the main strip's, and tabs drag in and out of it. The serialized form keeps
them apart (`panes`), so a layout read by a build without panes loses nothing but
the panes.

**Parameters**

- `panes` `table`: zone name -> `iup.flattabs`

### `core.classes.tabgroups:rootOf(widget)`

The root a page or strip sits under.

**Parameters**

- `widget`

### `core.classes.tabgroups:setActiveRoot(strip)`

Say which root the user is working in: `activeLeaf` answers from it, so an
extension's menus and shortcuts follow the pane that was last touched.

**Parameters**

- `strip`

### `core.classes.tabgroups:activeRoot()`

The root the user is working in.

### `core.classes.tabgroups:onActiveRoot(fn)`

Run `fn(strip)` when the root being worked in changes.

**Parameters**

- `fn`

### `core.classes.tabgroups:leaves()`

Every leaf page in every root, in display order.

**Returns**

- `{userdata,...}`

### `core.classes.tabgroups:groupOf(widget)`

Describe a group strip, or return `nil` for a leaf tab.

The returned table is a read-only snapshot built from the widget's own
attributes — there is no registry behind it, so it cannot go stale and mutating
it does nothing. Use `renameGroup` to change the name.

**Parameters**

- `widget` `userdata`: a page handle

**Returns**

- `table|nil`: `{ name, source, strip, active, collapsed }`

### `core.classes.tabgroups:isGroupStrip(widget)`

True when `widget` is a group strip.

Decided STRUCTURALLY, from the widget's class, not from an attribute this class
wrote. A group page is by construction an `iup.flattabs`; an extension page
never is (`HostAPI:addTab` hands over a box or a scroll host). Asking IUP what
the widget *is* cannot be thrown off by an attribute that was inherited, lost,
or never applied — three failure modes that have each produced a release-blocking
bug in this feature. The attributes now only carry a group's *data* (its name,
origin, last-active member), never its identity.

The root strip is excluded: it is a flattabs, but it is the container for
groups rather than one of them.

**Parameters**

- `widget` `userdata`: a page handle

**Returns**

- `boolean`

### `core.classes.tabgroups:keyOf(widget)`

The stable key of a leaf tab, or `nil` for group strips and untagged widgets.

**Parameters**

- `widget` `userdata`: a page handle

**Returns**

- `string|nil`

### `core.classes.tabgroups:stripOf(widget)`

The strip a page currently lives in (`nil` when detached).

**Parameters**

- `widget` `userdata`: a page handle

**Returns**

- `userdata|nil`

### `core.classes.tabgroups:depthOf(strip)`

How many strips deep a strip sits (root is 0).

**Parameters**

- `strip` `userdata`: a strip handle

**Returns**

- `number`

### `core.classes.tabgroups:stripsDeepestFirst()`

Every strip in the tree, ordered deepest first.

Drop targeting hit-tests in this order because a nested strip is physically
inside its parent's rectangle: testing the parent first would always win and
sub-tab bars would be unreachable.

**Returns**

- `{userdata,...}`: strip handles, deepest first

### `core.classes.tabgroups:rootStrip()`

The root (main) tab strip.

**Returns**

- `userdata`: the root `iup.flattabs`

### `core.classes.tabgroups:groupPaths()`

Every group in the tree as `{ strip = <handle>, path = "Parent / Child" }`.

Used to offer a flat "move to group" list in the tab context menu:
`core.ui.ContextMenu` has no submenus, so the full path stands in for the
nesting. The root is included first as the top-level destination.

**Returns**

- `{table,...}`: entries in depth-first display order

### `core.classes.tabgroups:isCollapsed(strip)`

Collapse only a group's strip; its selected page stays visible.

**Parameters**

- `strip`

### `core.classes.tabgroups:inSidebar(strip)`

Whether the sidebar lists a group's tabs in place of its own bar.

**Parameters**

- `strip`

### `core.classes.tabgroups:setSidebarTabs(on)`

Let the sidebar stand in for the bars of the top groups that hold only plain tabs.

A group
with groups in it keeps its bar: the sidebar lists one level.

**Parameters**

- `on` `boolean`

### `core.classes.tabgroups:listable(strip)`

Whether the sidebar can list a group's tabs: a top-toolbar group of plain tabs.

**Parameters**

- `strip`

### `core.classes.tabgroups:requestSidebarTabs(on)`

Ask for the bars back from the sidebar, or hand them to it (`opts.on_sidebar_tabs(on)`).

**Parameters**

- `on`

**Returns**

- `boolean`: whether anyone answers

### `core.classes.tabgroups:themeChanged()`

Draw every strip's own button (a group's collapse, a root's +) in the new theme's icon colour.

### `core.classes.tabgroups:createGroup([parent_strip[, name[, source="user"[, index]]]])`

Create a group and append (or insert) it into `parent_strip`.

**Parameters**

- `parent_strip` `userdata`: strip to create the group in; defaults to the root
- `name` `string`: display name; auto-numbered when omitted
- `source` `string`: `"user"` or `"manifest"` — empty manifest groups
  are pruned on restore, user-created ones are kept
- `index` `number`: 1-based insertion position; appends when omitted

**Returns**

- `userdata`: the new group's strip handle

### `core.classes.tabgroups:renameGroup(strip, name)`

Rename a group.

Writes the name to the widget AND re-syncs the parent strip's position-indexed
titles. Setting `TABTITLE` on an attached page is a no-op in IUP — the strip
owns the title, so without the re-sync the old label stays on screen.

**Parameters**

- `strip` `userdata`: the group strip
- `name` `string`: new display name

**Returns**

- `boolean`: true when the group existed and was renamed

### `core.classes.tabgroups:dissolveGroup(strip)`

Dissolve a group, lifting its members into the parent strip in its place.

The group strip itself is destroyed. Members keep their relative order.

**Parameters**

- `strip` `userdata`: the group strip

**Returns**

- `boolean`: true when the group existed and was dissolved

### `core.classes.tabgroups:moveInto(widget, target_strip[, index])`

Move a page into a strip at a position, physically and in the saved layout.

Refuses moves that would detach a subtree from the tree (a group into itself or
into one of its own descendants), which is the one way arbitrary nesting can go
wrong.

**Parameters**

- `widget` `userdata`: the page to move (a leaf tab or a whole group)
- `target_strip` `userdata`: destination strip
- `index` `number`: 1-based destination position; appends when omitted

**Returns**

- `boolean`: true when the move happened

### `core.classes.tabgroups:groupTogether(first, second[, name])`

Create a new group holding `first` and `second`, in place of `first`.

This is the drag-two-tabs-together gesture: the new group takes the position
`first` occupied, and both tabs become its members.

**Parameters**

- `first` `userdata`: the page that was dropped on (defines the group's slot)
- `second` `userdata`: the page that was dragged
- `name` `string`: group display name; auto-numbered when omitted

**Returns**

- `userdata|nil`: the new group's strip

### `core.classes.tabgroups:activeLeaf()`

The active leaf page, descending through nested group strips.

The host resolves "which extension owns the current view" from this, so it must
return the innermost real tab and never a group strip.

**Returns**

- `userdata|nil`: the active leaf page

### `core.classes.tabgroups:frontPages()`

The page at the front of each root: everything the user can see at once.

**Returns**

- `{userdata,...}`

### `core.classes.tabgroups:reveal(widget)`

Make `widget` the visible page, activating every group above it.

Ancestors are activated outermost-first so each strip is already on screen when
the next one down is switched. This is what makes `lunar://` routing work for a
tab that lives several groups deep.

**Parameters**

- `widget` `userdata`: the page to reveal

**Returns**

- `boolean`: true when the page was reachable from the root

### `core.classes.tabgroups:forget(widget)`

Forget a page that is about to be destroyed (extension unload or reload).

The page is left attached — `HostAPI:removeOwned` still detaches and destroys
it — but any group it emptied is cleaned up here. Groups the user made by hand
survive going empty; groups auto-created from a manifest hint do not, because
nothing would ever put a tab back into them.

**Parameters**

- `widget` `userdata`: the page being removed

### `core.classes.tabgroups:serialize()`

Serialize the current layout to a plain table.

**Returns**

- `table`: the layout tree (see the class description for the shape)

### `core.classes.tabgroups:save()`

Persist the current layout to settings.

No-op before `restore` has run, so a partially built tree (extensions still
loading) can never overwrite the user's saved arrangement.

### `core.classes.tabgroups:restore()`

Rebuild the saved layout, then file any unplaced tabs.

Called at startup after every extension has added its tabs and the host has
appended its own, ideally **before** `iup.Show` (pages are still unmapped then,
so the detach/reattach is cheap). It is also called again after
"Reload Extensions", which appends every reloaded tab back at the root — so
this is written to be safely repeatable: it first flattens the tree back to a
plain list of leaf pages and destroys the existing groups, then rebuilds.

Tabs the saved layout does not mention (a newly installed extension) are placed
from their manifest group hint when they have one, and otherwise appended at
the root in their existing order. Saved entries whose tab is no longer present
(an uninstalled extension) are dropped silently.

### `core.classes.tabgroups:applyHints(filter)`

Move tabs into the group their hint names, whatever the saved layout says.

For an org pack's tool group the first time it applies on a machine (a layout
saved before tool groups existed keeps the org's tabs wherever they were).
Groups the moves leave empty are removed.

**Parameters**

- `filter` `function`: `filter(widget, hint)`: true for tabs to move

**Returns**

- `number`: how many tabs matched (moved or already in place)

### `core.classes.tabgroups:markShown()`

Tell the manager the window is up, so later structural changes remap widgets.

### `core.classes.tabgroups:describe()`

A human-readable dump of the live tab tree.

Exists because three separate bugs in this feature were invisible from the
outside: the strip looked wrong but nothing said *why*. This reports, per page,
what the host believes it is (class, group-or-tab, key, name) next to the label
the user can actually see — so a single screenshot distinguishes "the tree is
wrong" from "the tree is right and the labels are wrong".

**Returns**

- `string`: one line per page, indented by depth


[← API Reference](API-Reference)
