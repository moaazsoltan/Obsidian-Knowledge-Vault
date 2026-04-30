---
tags:
  - git_remote
aliases: 81eea3a3-83d6-4598-92cd-5199e50ff745
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:31
---
# Git Remote

Often our frenemies (read: coworkers) make code changes that we need to begrudgingly accept into our pristine bug-free repos. _/s_

This is where the "distributed" in "distributed version control system" comes from. We can have "remotes", which are just external repos with _mostly_ the same Git history as our local repo.

When it comes to Git (the CLI tool), there really isn't a "central" repo. GitHub is just someone else's repo. Only by convention and convenience have we, as developers, started to use GitHub as a "source of truth" for our code.

## Assignment

Create a second repo called "webflyx-local" as a sibling directory to our original "webflyx" repo.

Use [cd](https://linuxize.com/post/linux-cd-command/), [mkdir](https://linuxize.com/post/how-to-create-directories-in-linux-with-the-mkdir-command/), and [git init](https://git-scm.com/docs/git-init) to create the new empty repo.

When you're done, your directory structure should look like this:

```
webflyx/
  - stuff in the original repo
webflyx-local/
  - stuff we'll put in the new repo
```

**Run and submit** the CLI tests from inside the new **`webflyx-local` directory**.

## Tip
- The new repo's default branch should be `main` because that's what we set in our `init.defaultBranch` config.
- Capitalization matters for testing. Be sure the original directory is `webflyx` and the new directory is `webflyx-local`. Use `mv` to rename them if necessary.