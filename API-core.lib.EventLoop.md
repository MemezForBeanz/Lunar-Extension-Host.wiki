# core.lib.EventLoop

The headless host's event loop: timers, process jobs and the copas scheduler
on one thread, without IUP.

The GUI host drives the same pieces from IUP timers (`ctx:addTimer`, the async
pump, `ProcessJob`'s shared timer). Headless, `core.headless` creates one loop
and passes it to `HostAPI`, which then hands out loop timers and lets the loop
pump jobs and copas. Each turn:

  1. fire the timers that are due (a callback that raises disarms its timer and
     is reported once, the way the GUI isolates a failing timer, unless the
     timer was made with `keep_on_error`);
  2. pump every running `ProcessJob`;
  3. step copas, waiting for socket activity until the next timer is due (at
     most `max_wait`), or just sleep when copas has nothing to do.

`run()` returns after `stop()`, or when `until_idle` is set and no timer, job
or copas task is left (tests and one-shot commands use that).

### `Timer:start()`

Arm the timer (its first tick is one interval from now).

### `Timer:stop()`

Disarm the timer.

It can be started again.

### `Timer:close()`

Stop the timer for good and drop it from the loop.

### `new([opts])`

Create a loop.

**Parameters**

- `opts` `table`: `{ max_wait = seconds (0.25), job_wait = seconds while
  jobs run (0.05), on_error = function(msg), now = clock, sleep = fn, async = module,
  jobs = ProcessJob-like module, should_stop = function }`. `should_stop` is polled
  every turn (the C launcher's SIGTERM/SIGINT flag); `now`, `sleep`, `async` and
  `jobs` are for tests.

**Returns**

- `EventLoop`

### `every(interval_ms, fn[, run=true[, opts]])`

A repeating timer.

**Parameters**

- `interval_ms` `number`: milliseconds between ticks
- `fn` `function`: callback
- `run` `boolean`: start it now
- `opts` `table`: `{ keep_on_error = boolean }`: report a raising callback
  and keep the timer armed instead of disarming it

**Returns**

- `table`: timer with `start()`, `stop()`, `close()` and a `running` flag

### `after(delay_ms, fn)`

A one-shot timer.

**Parameters**

- `delay_ms` `number`: milliseconds from now
- `fn` `function`: callback

**Returns**

- `table`: timer (see `every`)

### `busy()`

Is there anything left to do (a running timer, a job, a copas task)?

### `turn()`

One turn of the loop (exposed for tests).

**Returns**

- `boolean`: whether any work is left

### `run([opts])`

Run until `stop()` (or, with `until_idle`, until nothing is left to do).

**Parameters**

- `opts` `table`: `{ until_idle = boolean, deadline = seconds }`

**Returns**

- `string`: why it returned: `"stopped"`, `"idle"` or `"deadline"`

### `drain(seconds[, pending])`

Let running jobs finish: disarm every timer (no new work starts from one),
then keep pumping jobs and copas until no job is left or `seconds` pass.

Copas tasks alone (an idle HTTP server) don't hold it open.

**Parameters**

- `seconds` `number`: grace period
- `pending` `function`: additional native work to drain

**Returns**

- `boolean`: true when every job finished in time

### `stop()`

Ask `run()` to return after the current turn.

### `close()`

Stop every timer and refuse new ones (on shutdown).


[← API Reference](API-Reference)
