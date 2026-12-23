# core.imgui.motion

Motion inside widgets: values that ease toward their target, frame by frame.

IUP's flat controls changed state in one repaint, so Lunar's Carbon motion
(`core.lib.MotionTokens`, `core.classes.MotionDirector`) could only animate what
it could picture from outside: whole pages, overlays, carets. Hover, a selection
moving from one tab to the next and colour changes were left instant
(docs/motion.md, "two moments deliberately left un-animated"), because tweening
them meant fighting each control's own drawing.

On the ImGui host every widget draws itself every frame, so the widget can ease the
value it draws instead: a widget asks for the value it wants this frame and gets
the one on the way there. Nothing else changes about the control (its attributes,
callbacks and state switch at once, as on IUP); only the picture moves.

    local x = motion.number(st, "indicator_x", target_x, "tab_indicator")
    local fill = motion.color(st, "fill" .. pos, target_fill, "hover")

Durations and curves are the Carbon tokens, by role (MotionTokens.ROLES), with the
active theme's overrides and the user's motion settings when the host's
MotionDirector is attached (it attaches itself on the ImGui host): with motion off or
the OS asking for reduced motion, every value lands on its target at once.

### `attach(d)`

Take motion settings and theme roles from the host's MotionDirector.

**Parameters**

- `d`

### `setEnabled(on)`

Turn widget motion off or on when no director is attached (a director decides
itself, from the user's settings and the OS).

**Parameters**

- `on`

### `enabled()`

Is widget motion on?

### `snap()`

A theme change: every colour eases no further, it is drawn at its new value at once
(a hover or selection ease across a theme change would cross the contrast of both).

### `number(st, key, target, spec[, opts])`

A number easing toward `target`.

The first value a key is asked for is drawn as is: nothing animates into place when
a widget first appears. With `opts.ident`, the value eases only when the ident
changes (the selected tab became another one); while it stays, the value follows
its target at once (the same tab moved because the window was resized).

**Parameters**

- `st` `table`: the element's state
- `key` `string`: what is animated, unique within the element
- `target` `number`: where the value is going
- `spec` `string|table`: a MotionTokens role name, or a spec (`duration`, `curve`, `style`)
- `opts` `table`: `{ ident = any }`

**Returns**

- `number`: the value to draw this frame

### `pair(st, key, a_to, b_to, spec, opts)`

Two numbers easing together on one clock (a position and a length: an indicator
that slides and stretches between tabs of different widths).

The duration follows
the distance the first one travels. Same rules as `number`.

**Parameters**

- `st`
- `key`
- `a_to`
- `b_to`
- `spec`
- `opts`

**Returns**

- `number,`: number

### `color(st, key, target, spec)`

A colour easing toward `target` (a colour string, a packed colour or nil for none).

To and from nothing, it fades through the other colour made transparent; the result
is nil once it has faded out, so the caller draws nothing, as before.

**Parameters**

- `st`
- `key`
- `target`
- `spec`

**Returns**

- `number|nil`: the packed colour to draw this frame

### `pageTransition()`

The tab page transition to play (core.lib.PageTransitions): kind, spec and name,
from the director (the user's choice, then the theme's), or the default kind.

### `timing(spec, distance)`

The easing function and the duration in seconds of a spec (or role name), for a
widget that runs its own progress (a page transition).

**Parameters**

- `spec`
- `distance`

### `busy(st)`

Is anything of this element still on the way?

**Parameters**

- `st`

### `reset(st)`

Forget an element's values (it was rebuilt, or a test starts over).

**Parameters**

- `st`


[← API Reference](API-Reference)
