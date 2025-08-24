Here we discuss the design of Docfd from several aspects relevant to determining if Docfd fits your workflows.

### Docfd is not all-encompassing

Docfd does not try to be a full blown document management system such as Paperless-ngx.
While there may be significant overlaps in terms of the search functionality, Docfd will fall short for almost any other kind of features, such as storage management, tagging, web interface, OCR, email ingestion.

### If your notes are consistently very short, and you only want to do simple search, there are better options

If you follow note taking methodologies such as Zettelkasten, where each note consists of very few lines, then using a combination of grep and file preview tool can yield a much faster search experience by skipping out on indexing and consideration of word proximity.

### Docfd does not "stream" its search results

One user feedback received was that it felt slow when nothing was happening as Docfd is still conducting the search, while fzf felt faster as results are immediately popping into the screen.

It is fundamentally more difficult to implement this nicely in Docfd, as Docfd operates with snapshots in mind (e.g. allowing you to undo/redo commands), while fzf does not. So while possible, it is unclear if the effort is worthwhile with the additional system complexity in mind.