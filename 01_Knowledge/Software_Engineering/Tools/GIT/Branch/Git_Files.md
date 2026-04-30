---
tags:
aliases: b9525e2b-cce3-488a-8f58-a9332d90d438
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:06
---
# Git Files

KungFu? No, _Gitfu_.

Remember, Git stores all its information in files in the `.git` subdirectory at the root of your project, even information about branches. The "heads" (or "tips") of branches are stored in the `.git/refs/heads` directory. If you `cat` one of the files in that directory, you should be able to see the commit hash that the branch points to.

## Assignment

Use `find` and `cat` to find the commit hash that your `main` branch points to.

___

What is stored in the `.git/refs/heads` directory?
One directory for each commit, containing the branches that the commit belongs to