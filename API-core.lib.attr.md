# core.lib.attr

Reading IUP's `_IUP`-prefixed (internal) attributes from Lua.

### The trap

IUP treats any attribute whose name begins with `_IUP` as *internal*. The host
uses that prefix deliberately, because internal attributes are **local to the
widget**: ordinary unregistered attributes are inherited by every descendant, and
a tab's layout key or a group's name showing up on every widget inside the page
makes the tree impossible to read back (see `core.classes.TabGroups`).

Writing them works exactly as expected. **Reading them from Lua does not.** The
`iuplua` binding filters them out on the way back:

    /* srclua5/iuplua_api.c, iuplua_pushvalue */
    if (!value || iupATTRIB_ISINTERNAL(name))
      lua_pushnil(L);

So `iup.GetAttribute(w, "_IUPLUNAR_TABKEY")` returns `nil` **always**, no matter
what was stored. There is no error and no warning; the value is simply invisible.

### What that cost

Every consumer of these attributes silently behaved as if the value had never
been set:

  * `core.lib.handle` handed out a fresh id on every call, so `handle.same()`
    answered "different widget" for two handles to the *same* widget -- defeating
    the very identity checks that module exists to provide.
  * `core.classes.TabGroups` read no layout key for any tab, so `serialize()`
    dropped every tab from the saved arrangement. Groups persisted; their
    contents did not. On the next launch every plugin tab was "unplaced" and got
    appended at the root -- tabs falling out of their groups on restart.

### The fix

Read through the C entry point directly (`core.classes.IupFFI`, which calls
`IupGetAttribute` via the FFI), bypassing the binding's filter. The value comes
back exactly as stored.

The plain `iup.GetAttribute` path is kept as a fallback for hosts without the
FFI -- and for the busted suite, whose fake `iup` table has no such filter, so
the tests exercise the same code without needing the real toolkit.

### `available()`

Is the direct C read path available?

When false, `get` falls back to `iup.GetAttribute`, which cannot see `_IUP`
attributes on a real IUP build.

**Returns**

- `boolean`

### `get(iup, widget, name)`

Read an attribute, including `_IUP`-prefixed internal ones.

**Parameters**

- `iup` `table`: the IUP binding
- `widget` `userdata`: the widget to read from
- `name` `string`: attribute name

**Returns**

- `string|nil`: the stored value, or `nil` when unset

### `set(iup, widget, name, value)`

Write an attribute.

A thin pass-through: `iup.SetAttribute` maps to `IupStoreAttribute`, which
copies the string even for internal names, so writing never needed a workaround.
It exists so call sites read symmetrically with `get` and nobody has to remember
which half of the pair was the broken one.

**Parameters**

- `iup` `table`: the IUP binding
- `widget` `userdata`: the widget to write to
- `name` `string`: attribute name
- `value` `string|nil`: the value to store


[← API Reference](API-Reference)
