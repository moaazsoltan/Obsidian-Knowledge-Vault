---
tags:
  - git_remote
  - git_fetch
aliases: 695b7ade-9d9d-4015-9457-bf3c9796e18e
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:14:56
---
# Fetch

Adding a remote to our Git repo does _not_ mean that we automagically have all the contents of the remote. First, we need to fetch the contents.

## Assignment

Before fetching the data itself, let's take a look at the new empty repo's `.git/objects` directory with `find`.

```bash
find .git/objects
```

_It should be eerily empty with only 3 entries because we haven't fetched anything yet._

**Run and submit** the CLI tests from the **root of the `webflyx-local` directory**.