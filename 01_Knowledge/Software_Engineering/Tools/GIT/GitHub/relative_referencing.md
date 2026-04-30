---
aliases: 0d247203-abd3-4c87-8192-17276029d2cd
modified: 2026-02-17 11:15:20
---
The caret symbol indicates moving up one parent
```bash
git switch HEAD^^^ to go back 3 commits or git checkout HEAD~3
git branch -f main HEAD~3  // moves back 3 commits back
git branch -f main C5 to make c5 main
```
### Options:

#### 1. **Go back to a branch** (e.g., `main` or any other branch):

- If you want to continue on your previous branch (or another branch), you can simply check it out:
    `git checkout main`
    Replace `main` with the name of the branch you want to go back to.
#### 2. **Create a new branch from this commit**:
- If you want to save your work from this detached commit and continue working on it:
    `git checkout -b new-branch-name`
    This creates a new branch at the current commit, so you can continue working without being in a detached HEAD state.
#### 3. **Stay in detached HEAD**:
- You can stay in the detached HEAD state if you're just browsing the history or trying something temporarily. Just remember, if you make commits, they won't be associated with a branch unless you create one afterward.