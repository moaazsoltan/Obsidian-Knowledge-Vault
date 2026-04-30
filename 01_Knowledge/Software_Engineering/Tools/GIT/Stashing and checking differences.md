---
tags:
aliases:
created: 2025-12-30 10:18:33
modified: 2026-02-17 11:15:03
visit-later: true
parent:
uid:
---
## Git: latest remote vs keeping my current work (cheat sheet)

### 1) See the latest remote “snapshot” without changing my files
```bash
git fetch origin
git diff HEAD..origin/main
```
- `fetch` downloads updates only (no merge/rebase, no file changes).

### 2) Update my branch while I have local uncommitted edits
```bash
git pull --rebase --autostash origin main
```
- Temporarily stashes local edits, updates from remote, then restores edits.

### Key idea
- `git fetch` = safe download only (no working tree changes)
- `git pull`  = fetch + merge/rebase (will update your code)
