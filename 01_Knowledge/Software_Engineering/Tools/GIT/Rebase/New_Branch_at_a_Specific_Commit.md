---
tags:
  - git_rebase
  - git_branch
aliases: 8b19a79e-2fde-4ddb-8be6-3e974ca9bc3d
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:41
---
# New Branch

We need a new feature branch, but to be able to practice a [rebase](https://git-scm.com/docs/git-rebase), we want it to _not_ include some of the recent commits on `main`.

## Assignment

1. [ ] Use the [git switch](https://git-scm.com/docs/git-switch) command to create and switch to a new branch called `update_dune`, but branch off of the `D` commit. You can supply the commit hash directly to the `git switch` command:

```bash
git switch -c update_dune COMMITHASH
```

Replace `COMMITHASH` with the hash of the `D` commit, which you can get with a [git log](https://git-scm.com/docs/git-log) command.

2. [ ] Verify with `git log --oneline -n 1` that you are on the new branch and that `D` is the last commit.

**Run and submit** the CLI tests from the **`update_dune` branch**.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Fearless Friday Deployer, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 079797b4-66f7-4b95-a5fd-a1163dba32d9

Submit

bootdev run 079797b4-66f7-4b95-a5fd-a1163dba32d9 -s

Run the CLI commands to test your solution.

1. git --no-pager log --oneline -n 1
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - D:
        
    - Expecting stdout to contain none of:
        
        - E:
        
2. git branch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - * update_dune
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.