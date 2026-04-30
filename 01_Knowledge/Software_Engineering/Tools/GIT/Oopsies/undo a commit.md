---
aliases: aee8eeb1-3405-4628-9294-5c5cbc0c1f18
modified: 2026-02-17 11:15:59
---
To undo the most recent commit, you can use the `git reset` command. Here's how you can do it:

`git reset --soft HEAD~1`

This command will move the HEAD pointer to the commit before the most recent one (that's what `HEAD~1` means), and it will leave your working directory and staging area (index) as they were before the `git reset`, allowing you to make changes or new commits as needed.

If you want to completely discard the changes from the last commit, you can use the `--hard` option:

`git reset --hard HEAD~1`

This will discard the changes from the last commit and move the HEAD pointer to the previous commit.

Please be careful when using `git reset --hard` as it discards changes permanently. It's a good idea to make sure your work is backed up somewhere else before running this command.

---

Yes, the `git reset` command can modify your local files depending on the option you use:

- `git reset --soft HEAD~1`: This command will undo the last commit, but it will leave your files and the changes in your staging area (index) intact. This means you can immediately make a new commit with the same changes.
- `git reset --mixed HEAD~1` or `git reset HEAD~1`: This command will undo the last commit and unstage the changes, but it will leave your files intact. This means your changes are still there, but they're not staged for commit.
- `git reset --hard HEAD~1`: This command will undo the last commit and discard the changes, modifying your files to match the state of the previous commit. This means your changes from the last commit will be lost.

Please be careful when using `git reset`, especially with the `--hard` option, as it can permanently delete your work. It's a good idea to make sure your work is backed up somewhere else before running this command.


Ah, the ol' **"oops, didn't mean to commit that"**—Git's got your back. Here's how to undo a commit depending on **how far gone** it is.

---

## 🧭 What do you want to undo exactly?

### ✅ 1. **Undo the commit, keep the changes (soft reset)**

You want to un-commit, but keep your work in the staging area:

```bash
git reset --soft HEAD~1
```

- Removes the last commit
    
- Your files stay **staged**, ready to recommit
    

---

### ✅ 2. **Undo the commit, AND unstage the files (mixed reset)**

```bash
git reset HEAD~1
```

- Removes the last commit
    
- Changes are kept, **but not staged**
    
- Great for cleaning up or redoing a commit properly
    

---

### ❌ 3. **Undo the commit and discard the changes (hard reset)**

```bash
git reset --hard HEAD~1
```

- 💣 DANGER ZONE: This deletes the commit **and the changes**
    
- Good if you committed garbage and don’t want any trace
    

---

## 🧠 Bonus: What if you already pushed it?

### 🧼 Safe option: Revert it

```bash
git revert <commit_hash>
```

- Makes a new commit that undoes the changes
    
- Good for shared branches
    
- Doesn't rewrite history
    

---

## TL;DR Cheat Sheet

|Action|Command|
|---|---|
|Undo commit, keep changes staged|`git reset --soft HEAD~1`|
|Undo commit, keep changes unstaged|`git reset HEAD~1`|
|Undo commit, nuke everything|`git reset --hard HEAD~1`|
|Undo a pushed commit safely|`git revert <hash>`|

---

Tell me what your situation is (pushed? committed garbage? want to redo?), and I’ll give you the surgical command.