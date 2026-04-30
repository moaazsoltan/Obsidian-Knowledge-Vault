---
tags:
  - git_reset
aliases: 4c6def1e-18fb-4a89-9aef-20e0c93dd98e
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:16
---
# Git Reset Soft

The [git reset](https://git-scm.com/docs/git-reset) command can be used to undo the last commit(s) or any changes in the index (staged but not committed changes) and the worktree (unstaged and not committed changes).

```bash
git reset --soft COMMITHASH
```

The `--soft` option is useful if you just want to go back to a previous commit, but keep all of your changes. Committed changes will be uncommitted and staged, while uncommitted changes will remain staged or unstaged as before.

## Assignment

Your current branch, `update_dune`, should be at commit `J` with a changed `titles.md`.

1. [ ] Get the `I` commit hash from `git log`
2. [ ] Run `git reset --soft <hash>` to go back to the `I` commit while keeping the changed `titles.md` (staged but not commited). `J` should be gone from the commit log.

**Run and submit** the CLI tests from the **root of your `webflyx` directory**.