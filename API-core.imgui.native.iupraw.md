# core.imgui.native.iupraw

The `iupraw` module on the ImGui host: a port of the C module of the retired IUP host.

The C bridge stores each control's Lua callback table and installs C callbacks under the
names the fork's controls look up (CELLVALUE_CB, ROWBITS_CB, SEEK_CB...), each forwarding
to the Lua function with the arguments below. Here the control is an element, so the
forwarding functions become the element's callbacks under the same names, and a callback
set later on the element replaces one of them exactly as IupSetCallback would.

  value(pos, field) -> string|nil         CELLVALUE_CB / ROWVALUE_CB
  bits(pos, w, h) -> pixels, stride        CELLBITS_CB / ROWBITS_CB (ROWBITS_CB only when
                                           bits is given: it reserves the row's art slot)
  action(pos, "")                          CELL_ACTION_CB / ROW_ACTION_CB
  part(pos, part)                          ROW_PART_CB
  activate(pos, how) / context(pos, how)   CELL_/ROW_ACTIVATE_CB, CELL_/ROW_CONTEXT_CB
  changed(VALUE, "")                       VALUECHANGED_CB (rows, grid)
  header(column, "")                       HEADER_CB
  type_ahead(text) -> pos|nil              TYPEAHEAD_CB (-1 when it returns no number)
  seek(value, 0) / changing(value, 0) / hover(value, x)   SEEK_CB / VALUECHANGING_CB / HOVER_CB
  changed(VALUEPOS)                        VALUECHANGED_CB (segmented)

### `ptr(handle)`

iupraw.ptr: the handle itself stands for the Ihandle* here, nil for anything else.

**Parameters**

- `handle`


[← API Reference](API-Reference)
