---
tags:
aliases: fee983e2-d4be-43df-8f0a-41479df3c490
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:26
---
# Danger

I want to stress how **dangerous** this command can be. If you were to simply delete a _committed_ file, it would be trivially easy to recover because it is tracked in Git. However, if you used `git reset --hard` to undo committing that file, it would be deleted for good.

Always be careful when using `git reset --hard`. It's a powerful tool, but it's also a dangerous one.

## Reset to a Specific Commit

If you want to reset back to a specific commit, you can use the [git reset --hard](https://git-scm.com/docs/git-reset) command and provide a commit hash. For example:

```bash
git reset --hard a1b2c3d
```

This will reset your working directory and index to the state of that commit, and all the changes made after that commit are lost forever.

Be _super careful_ with this. In part 2 of this course, we'll cover more advanced (read: safer) ways to undo changes.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Magnificent, can assist... _for a price_.

Git reset --hard `____`

undoes uncommitted changes, but keeps the changes stashed for safekeeping

undoes all changes, deleting the changes forever