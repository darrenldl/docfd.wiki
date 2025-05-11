## Query expression

Document filter field accepts a query expression, which is designed around narrowing the set of documents listed,
but does not impact the fine-grained search results otherwise.

A query expression is one of:
- `path-date:>2025-05-01` (WIP)
- `path-fuzzy:search_phrase`, e.g. `path-fuzzy:"meeting notes 2025"`, `path-fuzzy:changelog`
- `path-glob:/**/*.md`
- `ext:txt`
- `dir:abcd/efg` (WIP)
- `content:hello`, `content:"hello world"` (might skip)
- `expression OR expression` or `expression || expression` (`OR` is case-insensitive)
- `expression AND expression` or `expression && expression` (`AND` is case-insensitive)
- `NOT expression` or `! expression` (`NOT` is case-insensitive)
- `(expression)`

All arguments after the colon may be quoted via either single quotation marks (`'`) or double quotation mark (`"`).

Note that the handling of quoted strings is relaxed in one situation to allow for more immediate user feedback of the filtering.
If the expression using a quoted string is in the rightmost position, then the closing quotation mark is optional, e.g.

```
ext:md AND path-fuzzy:"meeting notes
```

is the same as

```
ext:md AND path-fuzzy:"meeting notes"
```

This allows for the results of filtering to be updated in the UI as one types even when the quoted string is, strictly speaking, incomplete.