# core.lib.Diff

Line and intraline comparisons without UI or platform dependencies.

Patience anchors partition the input before recursion. Regions without a
unique common line become replacements; this bounds work even for entirely
different generated files, where a quadratic edit matrix is impractical.

### `split(text)`

Split text, ignoring CRLF spelling but preserving a final newline as an
empty final line.

An empty document has no lines.

**Parameters**

- `text`

### `lines(a, b)`

Return ordered hunks with kind equal/delete/insert/change and inclusive
one-based a_from/a_to and b_from/b_to.

An absent side has to < from.

**Parameters**

- `a`
- `b`

### `words(a, b)`

Changed word spans, zero-based byte offsets and lengths, separately per
side.

Token boundaries preserve whitespace and punctuation for exact painting.

**Parameters**

- `a`
- `b`


[← API Reference](API-Reference)
