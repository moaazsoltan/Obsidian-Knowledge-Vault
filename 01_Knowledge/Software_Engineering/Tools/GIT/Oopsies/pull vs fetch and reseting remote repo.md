---
aliases: d19f527d-7ed2-4f30-89f9-ed1de89bd4a6
modified: 2026-02-17 11:14:57
---
Using `fetch` followed by `reset` ensures that your local branch is exactly like the remote branch, discarding any local changes. Here's the step-by-step process:

1. **Discard local changes:**
    git reset --hard
2. **Fetch the latest changes from the remote repository:**
    git fetch origin
3. **Reset your local branch to match the remote branch:**
    git reset --hard origin/main

Using `pull` combines `fetch` and `merge`, which might not discard local changes if there are conflicts. The `fetch` and `reset` approach ensures a clean state.