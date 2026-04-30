---
tags:
  - git_rebase
aliases: 31c8a005-f3fd-453b-a390-b6148a8b1a86
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:51
---
# Run Rebase

To use [rebase](https://git-scm.com/docs/git-rebase) to bring changes from `main` onto a current branch (let's pretend we're on one called `jdsl`), we would run this while on the `jdsl` branch:

```bash
git rebase main
```

This will do the following:

1. Identify the latest commit from `main` and use it as the temporary new base for the rebase process
2. Replay each commit from `jdsl` one at a time onto this temporary location
3. Update the `jdsl` branch to point to the last replayed commit in the temporary location, making this the new permanent `jdsl`.
4. The rebase does _not_ affect the `main` branch; `jdsl` now includes all changes from `main`.

## Assignment

1. [ ] Add two commits to the `update_dune` branch. Add the following quotes to the `quotes/dune.md` file's list:
    1. [ ] `- "The spice must flow."` (Use a commit message starting with `H:`)
    2. [ ] `- "Fear is the mind-killer."` (Use a commit message starting with `I:`)
2. [ ] While still on the `update_dune` branch, rebase your changes onto `main`. _`main` is the base, and we want `update_dune`'s changes on top of it_.
3. [ ] Run `git log --oneline`. _Even though we originally branched off the `D` commit from `main`, we should see a nice linear history from `A` to `I`._

**Run and submit** the CLI tests from the **`update_dune` branch**.

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/tCgqhtr-464x720.png)

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Efficient Bubble Sorter, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 64c4ccc9-1f14-4b70-83fc-829d91efe335

Submit

bootdev run 64c4ccc9-1f14-4b70-83fc-829d91efe335 -s

Run the CLI commands to test your solution.

1. git --no-pager log --oneline
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - A:
        - B:
        - C:
        - D:
        - E:
        - F:
        - G:
        - H:
        - I:
        
2. git branch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - * update_dune
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.