## Restrict file extensions

Only search for markdown files

```
$ docfd --exts md
```

Only search for csv, but use single line search mode so Docfd only searches within a line for a given search phrase

```
$ docfd --single-line-exts csv
```

## Include additional file extensions

```
$ docfd --add-exts md
```

## Filter based on file path with builtin regex

Press `fr` to enter Filter regex mode

## Filter with fzf

Press `ff` to pipe currently listed documents to fzf for selection.

Exiting fzf with `Ctrl`+`C`, etc, cancels the operation and sends you back to the main UI.

## Redo/undo command

In Docfd, most UI interactions are mapped to a command. This includes search and filter.

To undo the last command, press `u`, `Ctrl`+`Z` or Left arrow

To redo the command, press `Ctrl`+`R`, `Ctrl`+`Y` or Right arrow