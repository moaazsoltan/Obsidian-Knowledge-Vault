---
tags:
  - git_branch
aliases: 48d8186b-c1d5-4af8-8f7a-1eb60e900d3c
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:46
---
# Default Branch

We've been using [Git's](https://git-scm.com/) default `master` branch. Interestingly, [GitHub](https://github.com/) (a website where you can remotely store Git projects) recently changed its default branch from `master` to `main`. As a general rule, I recommend using `main` as your default branch if you work primarily with `GitHub`, as we will.

## How to Rename a Branch

```bash
git branch -m oldname newname
```

## Assignment

1. [ ] Change your global [Git configuration](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration) to use `main` as the default branch. Change the `init.defaultBranch` key to `main`.

Git config keys are **case-insensitive**, so `defaultBranch` and `defaultbranch` work the same. Git just prefers lowercase when displaying them.

2. [ ] Check your current branch:

```bash
git branch
```

You should notice that you're still on `master`! That's because all you did was change the default branch for new repositories.

3. [ ] To make _this repo_ use `main`, rename the `master` branch to `main`.
4. [ ] Run `git branch` again to make sure you're on the `main` branch.

**Run and submit** the CLI tests.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Bane of End-Users, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 34d03c25-be7c-4f27-84a4-2c98f2a752ed

Submit

bootdev run 34d03c25-be7c-4f27-84a4-2c98f2a752ed -s

Run the CLI commands to test your solution.

1. git config --global --get init.defaultBranch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - main
        
2. git branch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - * main
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.