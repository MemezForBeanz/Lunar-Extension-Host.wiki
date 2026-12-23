# core.lib.PageTransitions

Tab page transitions: what the outgoing and incoming pages do as one replaces the other.

A transition **kind** is pure geometry: given the eased progress (0..1) it says where
each page sits and how opaque it is. It draws nothing, so the same kinds drive both
hosts: the IUP build moves snapshots of the pages (core.ui.TabTransition), the ImGui
host moves the live pages themselves (core.imgui.widgets.flattabs). A theme picks one
with its `tab_transition` motion role (`{ kind = "rise" }`), the user can override
that in Appearance settings, and an extension adds its own with `register` (through
`ctx:registerPageTransition`, which removes it again when the extension unloads).

### What Carbon says, and how each kind reads it

Carbon's motion guidance has no tab-specific rule. It asks for **productive** motion
(quick, out of the way) for repeated tasks and reserves **expressive** motion for
significant moments such as opening a new page; it asks for **continuity** through
elements shared across the change (here the tab strip, whose indicator slides to the
new tab, core.imgui.motion); it scales duration with distance, sub-linearly; and it
keeps exit easing for things that leave for good. The built-in kinds:

* `push` (default): the pages are peers on one layer, so they move together the way
  the new tab's position implies, the outgoing a little, the incoming further, with
  the incoming page fading in over the outgoing. Productive, 240 ms, standard.
* `fade`: no movement at all, only the incoming page fading in over the outgoing one
  at Carbon's fade token (110 ms). The calmest; suits dense, frequently switched views.
* `rise`: the incoming page rises 16 px into place and fades in while the outgoing
  fades away in place. Carbon's expressive "opening a new page": entrance curve,
  expressive style, 240 ms, nothing moving sideways.
* `slide`: the incoming page slides in over the outgoing one, which stays put and
  dims, as a higher layer arrives over a lower one. Use it where tabs read as a stack
  rather than a row.
* `none`: the switch is instant.

### A kind

    PageTransitions.register("zoom", {
        label = "Zoom",
        role  = { duration = 150, curve = "entrance", style = "productive" },
        frame = function(t, ctx)
            -- ctx: dir (-1 forward, 1 back), w, h, travel (px), lead, fade, fade_span
            return { dx = 0, dy = 0, alpha = 1 },          -- the outgoing page
                   { dx = 0, dy = 8 * (1 - t), alpha = t }  -- the incoming page
        end,
    })

A page's table may also carry `dim` (0..1, a darkening laid over that page). The
incoming page is drawn over the outgoing one, both clipped to the page's rectangle,
over the page background when `backdrop` is true (the default). `role` gives the
kind's own duration, curve and style; a theme's `tab_transition` fields win over it.

### `register(name, def)`

Add or replace a kind.

Returns true, or nil and why.

**Parameters**

- `name`
- `def`

### `unregister(name)`

Remove a kind (an extension unloading).

Built-in kinds stay: one an extension
registered over is restored, in its place in the list.

**Parameters**

- `name`

### `get(name)`

The kind called `name`, or nil.

**Parameters**

- `name`

### `list()`

Every kind, in registration order: `{ { name = , label = }, ...

}`.

### `resolve(override, choice)`

The transition to play: the kind and its spec (duration, curve, style, travel...).

`override` is the theme's `tab_transition` role table (fields win over the kind's
own role); `choice` is the user's setting ("theme" or nil: the theme's or default).

**Parameters**

- `override`
- `choice`

**Returns**

- `table`: def, table spec, string name

### `geometry(spec, w)`

Geometry common to every kind, for a page `w` wide under `spec`: how far a page
travels (the role's `travel` fraction, capped at `max_travel` px below full travel,
at least MIN_TRAVEL), whether the incoming page fades, and the outgoing lead.

**Parameters**

- `spec`
- `w`

### `context(spec, w, h, forward)`

The context a kind's frame gets: direction (-1: the new tab is further along the
strip, so content moves left/up; 1: back) and the page size, plus the geometry.

**Parameters**

- `spec`
- `w`
- `h`
- `forward`

### `at(def, ctx, ease, p, dur)`

Both pages at progress `p` (0..1 of the duration `dur` seconds) of `def` with easing
`ease`: the outgoing and the incoming page's tables, and the eased value (the kind's
curve at `p`).

The built-in push's incoming page settles as SETTLE_SPAN says.

**Parameters**

- `def`
- `ctx`
- `ease`
- `p`
- `dur`


[← API Reference](API-Reference)
