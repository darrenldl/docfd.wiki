## Handling a large collection of files

In this case, the default cache soft limit might not be enough
or you might want to keep a stable cache for this collection of files

The following script template may be handy in this situation for creating a
collection specific cache

```
#!/usr/bin/env bash

docfd --cache-dir /large/collection/.cache --cache-soft-limit 20000 /large/collection
```
