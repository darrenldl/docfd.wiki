Here we discuss the design of Docfd from several aspects relevant to determining if Docfd fits your workflows.

### Docfd is not all-encompassing

### If your notes are consistently very short, there are better options

### Docfd does not "stream" its search results

One user feedback I got was that it felt slow when nothing was happening as Docfd is still conducting the search, while fzf felt faster as results are immediately popping into the screen.

It is fundamentally more difficult to implement this nicely in Docfd, as Docfd operates with snapshots in mind (e.g. allowing you to undo/redo commands), while fzf does not. So while possible, I am not sure if the effort is worthwhile with the additional system complexity in mind.