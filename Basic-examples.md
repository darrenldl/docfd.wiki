## Restrict file extensions

The set of files for multiline search mode and single line search mode are separate

For example,
the following restricts multiline search mode files to just markdown files.
But since we have not reset the single line mode files, if there are any, say, csv files present,
they would also be captured:

```
$ docfd --exts md
```

To really restrict to just markdown files, do:

```
$ docfd --exts md --single-line-exts ""
```

## Include additional file extensions

```
$ docfd --add-exts sql --single-line-add-exts debug-log
```

## Filter based on file path with builtin regex

Press `fr` to enter Filter regex mode

## Filter with fzf

Press `ff` to pipe currently listed documents to fzf for selection.

Docfd launches fzf with multi-select enabled, where you can press `Tab` or `Shift`+`Tab`
to select multiple items before pressing `Enter`.

Exiting fzf with `Ctrl`+`C`, etc, cancels the operation and sends you back to the main UI.

## Redo/undo command

In Docfd, most UI interactions are mapped to a command. This includes search and filter.

To undo the last command, press `u`, `Ctrl`+`Z` or Left arrow

To redo the command, press `Ctrl`+`R`, `Ctrl`+`Y` or Right arrow