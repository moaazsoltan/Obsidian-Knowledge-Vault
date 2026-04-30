---
aliases: 91a749c8-33f1-4fd7-8e23-a1cee7295858
modified: 2026-02-17 11:15:29
---
## 🔧 If You Haven’t Pushed Yet

You can **rename the file** and **amend the commit** like it never happened.
### 1. Rename the file:

```bash
git mv wrongfilename.txt correctfilename.txt
```
### 2. Amend the last commit (reuse the same message or change it):

```bash
git commit --amend --no-edit
```

> `--no-edit` keeps the same commit message. Remove it if you want to update the message.

---
## 🔨 If You _Have_ Pushed Already

Still doable, but a bit more careful. You’ll need to make a follow-up commit to rename the file, unless you want to force-push (risky in team settings).
### 1. Rename the file:

```bash
git mv wrongfilename.txt correctfilename.txt
git commit -m "Fix: Rename misnamed file"
git push
```

> ✅ Safe and clean. Adds a fix commit on top of history.

---
## 🧨 Optional: Fix the pushed commit (if you're _really sure_)

⚠️ Only do this if **you're the only one working on the branch**, or you coordinate with teammates:

```bash
git mv wrongfilename.txt correctfilename.txt
git commit --amend --no-edit
git push --force
```
---
## 🧼 TL;DR

If **not pushed**:

```bash
git mv wrong.txt right.txt
git commit --amend --no-edit
```

If **already pushed**:

```bash
git mv wrong.txt right.txt
git commit -m "Fix: Rename file"
git push
```

Let me know if you want to change the filename _in multiple commits_ or _across history_—that’s a deeper rebase surgery.