---
tags:
aliases: 0a8328ff-606b-4dbf-a360-7b1c9f46dc50
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:29
---
# Upleveling Our Abilities

We'll use the `add_classics` branch to add a commit to the project without affecting the `main` branch. We'll be creating the following branch structure:

```
          D    add_classics
         /
A - B - C      main
```

The `add_classics` branch will have all the commits from the `main` branch, plus a new commit.

## Assignment

1. [ ] Switch to the `add_classics` branch if you're not already on it.
2. [ ] Create a new file called `classics.csv` at the root of the project and copy/paste the following content into it:

```csv
title, director, year
One Crazy Summer, Savage Steve Holland, 1986
The Princess Bride, Rob Reiner, 1987
The Goonies, Richard Donner, 1985
The Breakfast Club, John Hughes, 1985
Monty Python and the Holy Grail, Terry Gilliam, 1975
```

3. [ ] Stage and commit the new file. The commit message should start with `D:`, in the same format as the previous exercises.
4. [ ] Run `git log` to make sure everything looks as you'd expect.

**Run and submit** the CLI tests from the **branch you're on** (should be `add_classics`).

_You should be able to see which commits each branch tip points to in the `log` output. The `main` branch should point to commit "C" which should be right before your most recent commit "D" that `add_classics` points to._


