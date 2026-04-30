---
tags:
  - git_log
  - git_remote
  - git_fetch
aliases: 762f7956-098c-476c-b17b-d7ea04f4e60a
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:09
---
# Log Remote

The `git log` command isn't only useful for your _local_ repo. You can log the commits of a _remote_ repo as well!

```bash
git log remote/branch
```

For example, if you wanted to see the commits of a branch named `primeagen` from a remote named `origin` you would run:

```bash
git log origin/primeagen
```

## Assignment

Run `git log` on the remote `webflyx` repo's `update_dune` branch using the `--oneline` flag. Do it from within the `webflyx-local` repo. You should see commits "A" through "I".

The remote should be named `origin` from a previous lesson.

**Run and submit** the CLI tests from inside the new **`webflyx-local` directory**.