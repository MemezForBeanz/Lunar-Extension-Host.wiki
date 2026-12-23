# core.ui.SettingsView

The host-owned, centralized Settings surface.

A single instance is created by the host and shown as the "Settings" tab.
Extensions do NOT build their own settings tabs -- they register sections here
via `HostAPI:addSettings`, and the view lays every section out identically:

    [ Search: ____________________ ]
    +-- (scrollable) --------------------------------------+
    | v  Appearance                                        |  <- collapsible
    | ---------------------------------------------------- |
    |    Theme                      [ Carbon / Gray 100 v ]  |  <- fixed control column
    |    Interface motion                            [x]   |
    |    > Motion speed                              [x]   |  <- expandable row
    | >  Hello Extension                                   |  <- collapsed section
    +------------------------------------------------------+

### Why sections collapse

Settings is the one surface whose length is decided by how many extensions
happen to be installed, and it grows without anyone designing for it. Past
three or four extensions the thing a user came for is reliably off-screen, and
scrolling past unrelated categories to reach it is the whole cost. Collapsing a
category to a single row makes the list of categories itself navigable, which
is what Carbon's accordion is for: progressive disclosure of a set whose size
is not known in advance.

Collapse state is persisted per category, so the shape a user arranges survives
a restart -- a setting that resets itself is worse than not having it.

### Why rows are not full width

Rows used to be `label .. fill .. widget` across the full width of the window,
which put a text field on a maximised display several thousand pixels from its
own label. Two things go wrong: the eye cannot reliably associate a label with
a control that far away, and a field sized to the window implies its content
should be that long. Carbon sizes fields to their expected content and aligns
them into a column, so the controls form a vertical line the eye can follow and
the label-to-control distance stays constant. `CONTROL_COLUMN` is that column.

### Section opts

Passed to `addSection` / `HostAPI:addSettings`:

    opts.entries = { { label =, description = (opt), widget = (opt) }, ... }
    opts.widget  = <a single pre-built iup widget>   -- alternative to entries
    opts.icon    = <Carbon icon name>                -- beside the category in the list

An entry with a `description` becomes individually expandable; the description
is hidden until the row is opened, so a dense list stays scannable and the
explanation is one click away rather than permanently in the way.

### `core.ui.settingsview:initialize(opts)`

Create the settings surface.

`opts` fields:

  * `iup` -- the IUP binding (required)
  * `settings` -- optional `core.classes.SettingsManager`, for persisting which
    sections are collapsed
  * `motion` -- optional `core.classes.MotionDirector`, for the expand/collapse
    animation; without it sections still open and close, instantly
  * `icon_dir` -- optional directory holding the Carbon SVG icon set

Also accepts the IUP binding directly as the sole argument, which is how this
was originally constructed.

**Parameters**

- `opts` `table|userdata`: construction options, or the IUP binding

### `core.ui.settingsview:widget()`

The tab widget to append to the host tab strip.

**Returns**

- `ihandle`

### `core.ui.settingsview:fitWidth(width)`

Fit the page to the width it has: centre list and column together, and give up the
list when both won't fit.

The scroll area keeps running to the page's edge, so the
scrollbar stays there too.

**Parameters**

- `width` `number`

### `core.ui.settingsview:setThemeWidget(fn)`

How to re-theme one widget after its role changes.

**Parameters**

- `fn`

### `core.ui.settingsview:setMotion(director)`

Attach the shared `core.classes.MotionDirector`.

Separate from construction because the director is built after this view in
the host's startup order. Without one, sections still open and close -- just
instantly, which is the same thing the director itself does when the user has
motion switched off.

**Parameters**

- `director` `MotionDirector`: the shared director

### `core.ui.settingsview:addSection(category[, opts[, mapped]])`

Add a category section.

**Parameters**

- `category` `string`: Section title, shown in the header.
- `opts` `table`: `entries` and/or `widget` (see the module header).
- `mapped` `boolean`: True when the view is already on screen, so newly
  created widgets must be mapped now; when false, `IupShow` maps them later.

**Returns**

- `table`: A section record, to be handed back to `removeSection`.

### `core.ui.settingsview:removeSection(section)`

Remove a previously added section (used on extension unload/reload).

**Parameters**

- `section` `table`: The record returned by `addSection`.

### `core.ui.settingsview:_setOpen(section, open[, instant])`

Open or close a section.

The body is shown or hidden in a single layout pass; only the chevron
animates. See the RELAYOUT block for why a height animation is not viable on
this surface.

**Parameters**

- `section` `table`: Section record.
- `open` `boolean`: True to expand.
- `instant` `boolean`: Skip the chevron animation and land immediately.

### `core.ui.settingsview:toggleSection(section)`

Toggle a section open or closed, persisting the new state.

**Parameters**

- `section` `table`: Section record.

### `core.ui.settingsview:filter(query)`

Live filter by label, description and category.

An empty query restores every section to the collapse state the user chose. A
non-empty one force-expands any section holding a match and hides the rest --
a search that leaves its results collapsed has not found anything as far as
the user is concerned.

**Parameters**

- `query` `string`: Search text; empty or whitespace clears the filter.


[← API Reference](API-Reference)
