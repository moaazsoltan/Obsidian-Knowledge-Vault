---
tags:
  - git_remote
  - git_merge
aliases: 99eaabbd-38c2-43c5-9c58-bfe9b95744bd
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:41
---
# Merge

Just as we merged branches within a single local repo, we can also merge branches between local and remote repos.

## Syntax

```bash
git merge remote/branch
```

For example, if you wanted to merge the `primeagen` branch of the remote `origin` into your local `main` branch, you would run this inside the local repo while on the `main` branch:

```bash
git merge origin/primeagen
```

## Assignment

1. [ ] Merge the remote `origin/main` into the local repo's `main` branch. Because we are on an empty branch, we should get a nice clean [fast-forward](https://git-scm.com/docs/git-merge#_fast_forward_merge) merge.
2. [ ] Make sure it worked with `git log`. You should see all the same commits on your local `main` branch as you do on the remote `origin/main` branch.

**Run and submit** the CLI tests from inside the new **`webflyx-local` directory**.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Magnificent, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run eb6e6c58-4948-4438-af6e-daff6eaa10e7

Submit

bootdev run eb6e6c58-4948-4438-af6e-daff6eaa10e7 -s

Run the CLI commands to test your solution.

1. pwd
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - webflyx-local
        
2. git --no-pager log --oneline
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - A
        - B
        - C
        - D
        - E
        - F
        - G
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.