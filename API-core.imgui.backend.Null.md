# core.imgui.backend.Null

A backend with no window: the same calls as the native one, recorded in memory.

The busted suite drives the whole ImGui host through this: it queues input frames,
advances a fake clock, and reads back the draw calls a frame produced. Text metrics
are deterministic: every character is `px / 2` wide and a line is `ceil(px * 1.25)`
tall, so layouts can be asserted to the pixel.

### `B.queue(input)`

Queue an input frame: { mx, my, press = 1, release = 1, wheel = -1, keys = {...},
chars = {...}, w, h, close_requested }.

Unset fields keep the last state.

**Parameters**

- `input`

### `B.lastFrame()`

The calls of the frame that was last ended.

### `B.font_name_tables()`

Name tables of fake font files: B.font_name_tables[path] = { [1]=family, [2]=sub, [4]=full }

### `B.texts()`

Every text string drawn in the last frame, in order (handy in tests).


[← API Reference](API-Reference)
