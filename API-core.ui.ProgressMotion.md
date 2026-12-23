# core.ui.ProgressMotion

Eased progress: a bar that moves rather than teleports.

A progress bar driven straight from its data jumps: a queue of eight items moves
in eight 12.5% steps, each one instantaneous. That reads as a series of unrelated
states rather than as one thing advancing, and it is worse the coarser the data
is -- the fewer the steps, the larger and more startling each jump.

Carbon's standard easing is the right curve here because the bar is present at
both ends of the motion: it is not appearing or leaving, it is moving. Productive,
because progress is something the user glances at while concentrating on
something else, and `moderate_01` because the movement is short.

### Why this is not just `animate`

Two things make a progress bar a special case rather than a call to the director:

  * **It is driven repeatedly.** Progress updates arrive whenever work completes,
    which can be faster than the animation that shows the last one. Every update
    therefore has to supersede the one in flight and start from wherever the bar
    actually is, not from where the previous update was heading -- otherwise the
    bar visibly snaps backwards before resuming.
  * **It must never go backwards on its own.** A reset to zero is a real event
    (a new queue) and should be instant; an *eased* return to zero looks like
    work being undone.

### `valueOf(iup, gauge)`

Read a gauge's present value, preferring what we last drove it to.

`VALUE` is read back from the widget only when this module has not driven it
before, because IUP round-trips the attribute through a string and the parse
costs more precision than it is worth mid-animation.

**Parameters**

- `iup` `userdata`: the IUP binding
- `gauge` `ihandle`: the gauge

**Returns**

- `number`: 0..1

### `set(iup, gauge, to[, director[, owner]])`

Drive a gauge to `to`, easing the movement.

Falls back to setting the value directly when there is no director, so a caller
never needs to branch on whether motion is available. With motion switched off
the director delivers the final value synchronously, which lands the bar exactly
where this call asked for it before it returns.

`owner` files the animation under an extension so that unloading or reloading it
cancels anything still in flight. That is not optional politeness: `HostAPI`
cancels `{ owner = owner }` **before** it destroys an extension's widgets,
precisely so no frame writes to a freed handle. An animation with no owner
survives that sweep and keeps setting `VALUE` on a gauge whose tab has already
been destroyed -- which is exactly what happens if the queue is advancing when
the plugin is reloaded.

**Parameters**

- `iup` `userdata`: the IUP binding
- `gauge` `ihandle`: the gauge to drive
- `to` `number`: target value, 0..1
- `director` `table`: `core.classes.MotionDirector`
- `owner` `any`: cancellation scope, normally the calling extension


[← API Reference](API-Reference)
