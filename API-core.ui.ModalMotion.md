# core.ui.ModalMotion

Modal entrance and exit: the scrim, the arrival, and the two ways out.

One helper that every modal in the host routes through, so "how a dialog appears"
is decided once rather than re-decided (and re-decided differently) at each of the
seven `iup.Popup` call sites.

### Why a modal is expressive

Carbon names "opening a new page" and "clicking the primary action button" as
expressive moments, and a modal is both at once: it is occasional, it is
significant, and it takes the whole window. Almost everything else in this app is
productive -- tab switches, accordions, hover -- precisely so that the handful of
expressive moments still land as expressive. Carbon's own warning is that
expressive motion stops being expressive the moment it is everywhere.

### Intentional inconsistency: confirm and cancel do not look alike

The same dialog leaving the screen two different ways should not look identical,
because the two outcomes are not the same. Carbon calls this *intentional
inconsistency*: "forward motion in the direction of entrance signals affirmation,
while reversing entrance motion signals cancellation."

So a dialog dismissed by doing the thing it asked leaves on `modal_exit` --
expressive, completing the arc it entered on. A dialog dismissed by backing out
(Cancel, Escape, the close box) leaves on `modal_cancel` -- productive and about
half the length, so it reads as withdrawn rather than sent. The user gets
confirmation of *which* thing happened from the movement itself, before they have
read anything.

### Animating a native modal at all

`iup.Popup` blocks: it runs its own Win32 message loop until the dialog closes.
That looks fatal for an entrance animation, but it is not -- IUP timers dispatch
inside that nested loop just as they do in the main one, so the shared 16 ms
director timer keeps ticking and the animation runs normally. What does *not*
work is animating before `Popup`, because nothing is on screen yet. The entrance
is therefore kicked off from the dialog's own `SHOW_CB`, which fires once the
window exists and before the user can interact with it.

The exit is the harder half and is deliberately **not** attempted. Once a
dismissal is under way IUP is already tearing the dialog down, and animating a
window through its own destruction is how this kind of code earns access
violations. What is animated on the way out is the part that outlives the dialog:
the scrim. `modal_exit` and `modal_cancel` retime *that*, which is what carries
the affirm/cancel distinction to the user anyway -- the page coming back quickly
or unhurriedly.

### Failing closed

Every piece of this is decoration around an `iup.Popup` that works without it. If
the scrim is unavailable, or the platform can't move windows, or `SHOW_CB` never fires, the
dialog still opens and still closes; it simply does so instantly. No call site
needs to know which of those happened.

### `setScrim(s)`

Install the host's scrim.

**Parameters**

- `s` `table`: `core.ui.Scrim`, or `nil` to disable dimming entirely.

### `scrim()`

The installed scrim, if any.

**Returns**

- `table|nil`

### `popup(iup, dlg[, opts])`

Show a modal dialog with Carbon entrance motion and a dimmed page behind it.

A drop-in replacement for `iup.Popup(dlg, x, y)`. Blocks exactly as `iup.Popup`
does and returns only once the dialog has closed.

The dialog rises `rise` pixels into its resting position (from the `modal_enter`
role, 16 px by default). The travel is small on purpose: it is there to give the
arrival a direction, not to be a journey of its own -- a modal that flies in from
the edge of the screen is drawing attention to the animation rather than to the
decision it is asking for.

Any `SHOW_CB` already on the dialog is preserved and still called.

**Parameters**

- `iup` `userdata`: the IUP binding
- `dlg` `ihandle`: the dialog to show
- `opts` `table`: `{ x = ..., y = ..., dim = false }`; `x`/`y` default to
  `iup.CENTERPARENT`, and `dim = false` suppresses the scrim for a dialog that
  is not really a modal over the page.

### `result(iup, dlg, how)`

Note how a modal was dismissed, from inside its own button handler.

Call with `"confirm"` from the affirmative action and `"cancel"` from Cancel,
Escape or the close box. Anything else is treated as a cancel, because backing
out is the safe reading of an ambiguous dismissal.

Recorded on the dialog rather than returned, because the only code that knows
which way the user went is the button handler, and the only code that needs to
know is `popup` -- which by then is several stack frames away, blocked inside
`iup.Popup`.

**Parameters**

- `iup` `userdata`: the IUP binding
- `dlg` `ihandle`: the dialog being dismissed
- `how` `string`: `"confirm"` or `"cancel"`

### `dismiss([how="cancel"])`

Lower the scrim, timed by how the modal was dismissed.

Normally called for you by `popup`. Exposed for surfaces that raise the scrim
themselves around something that is not an `iup.Popup`.

**Parameters**

- `how` `string`: `"confirm"` or `"cancel"`


[← API Reference](API-Reference)
