# core.classes.TaskRunner

Tasks: named commands the command bar can run, like a code editor's.

A task is a label and a command line. They come from two places:

  * `tasks.json` in the user's config folder, for the user's own commands
  * `HostAPI:addTask`, for an extension's

`tasks.json` is `{ "tasks": [ { "label": "Build", "command": ["make", "all"],
"cwd": "C:\\src" } ] }`. `command` is an argv array, never a shell string: there is
no quoting to get wrong, and nothing in a task's text is interpreted by a shell.

Typing `task ` in the bar lists them; running one reports through the status line and
Activity, and a second run of a task still going is refused rather than started twice.

### `core.classes.taskrunner:parse(text, decode)`

Read and validate a tasks.json document.

**Parameters**

- `text` `string`: the file's contents
- `decode` `function`: a JSON decoder

**Returns**

- `{table,...}`: the valid tasks
- `{string,...}`: one message per task that was skipped

### `core.classes.taskrunner:initialize(opts)`

**Parameters**

- `opts` `table`
  - `opts.spawn` `function`: `fn({ argv, cwd }) -> process | nil, message`
  - `opts.status` `function`: `fn(message)`: reports progress and results
  - `opts.after` `function`: `fn(ms, fn)`: runs `fn` once, later
  - `opts.load` `function`: `fn() -> { task, ... }`: the user's tasks
  - `opts.activity` `function`: `fn(spec, owner) -> handle`: records a running task
  (`HostAPI:activity`)

### `core.classes.taskrunner:add(spec[, owner])`

Add a task on behalf of an extension.

**Parameters**

- `spec` `table`: `label`, `argv`, optional `cwd`
- `owner`: who to remove it with

**Returns**

- `table|nil`: the stored task

### `core.classes.taskrunner:removeOwned(owner)`

Remove what an extension added.

**Parameters**

- `owner`

### `core.classes.taskrunner:list()`

Every task, the user's first.

tasks.json is read each time, so an edit shows at once.

**Returns**

- `{table,...}`

### `core.classes.taskrunner:isRunning(label)`

Is this task running?

**Parameters**

- `label`

### `core.classes.taskrunner:run(task)`

Start a task.

**Parameters**

- `task` `table`

**Returns**

- `boolean`: started
- `string`: why not


[← API Reference](API-Reference)
