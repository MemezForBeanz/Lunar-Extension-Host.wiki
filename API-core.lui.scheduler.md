# core.lui.scheduler

The commit queue: state updates mark roots dirty; a flush renders and commits them.

**One pending flush.** The first update outside a batch arms the driver's timer (an
`iup.timer` with IUP's minimum of 1 ms: it fires on the next pass of the main loop,
it is not a microtask). Later updates join the queue without re-arming it. The timer
stops itself before it flushes, so it never repeats.

**Batches.** Inside `batch(fn)` (every event handler a primitive installs runs in one,
and so does `ui.flushSync`) nothing is armed; the queue is flushed synchronously when
the outermost batch *of the current main-loop level* ends. A handler that opens a
modal loop (`iup.Popup`) is still inside its batch, but the modal's own handlers run
one loop level deeper and flush their own updates when they end, so a dialog opened
from a click still updates while it is up.

**Reentrancy.** A flush requested while a flush runs at the same loop level (an effect
that sets state) does not recurse: the running flush takes it in its next round. A
flush started from a nested modal loop runs, but skips a root that is mid-flush
further out: that root goes back in the queue and the outer flush renders it when it
continues. Nothing is lost and no root ever renders inside its own commit.

### `flushAll()`

Flush every queued root, again while flushing queues more (effects that set state).

Gives up with an error after `MAX_PASSES` rounds: an update loop.

### `timerState(driver)`

The scheduling state for a driver, for tests: `{ armed, handle }` or nil.

**Parameters**

- `driver`

### `schedule(root)`

Queue `root`; arm the timer unless a batch or a flush at this level will take it.

**Parameters**

- `root`

### `cancel(root)`

Take a root out of the queue (it is being flushed directly, or unmounted).

**Parameters**

- `root`

### `flushRoot(root)`

Flush one root now, then whatever its effects queued.

For a root already in the
middle of a flush (its own effect asked), this queues it for that flush instead.

**Parameters**

- `root`

### `batch(fn, ...)`

Run `fn(...)` with updates batched, then flush synchronously when this is the
outermost batch of the current main-loop level.

**Parameters**

- `fn`
- `...`

**Returns**

- what `fn` returned


[← API Reference](API-Reference)
