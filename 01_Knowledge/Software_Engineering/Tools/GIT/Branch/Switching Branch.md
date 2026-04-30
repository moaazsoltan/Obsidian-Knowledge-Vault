---
tags:
aliases: 2429b722-fe00-4c1d-908b-f3c3fe6a01a7
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:37
---
# Switching Branches

We talked about using [git switch](https://git-scm.com/docs/git-switch) to change branches. There's another command that you'll certainly run into because it's been around for a long time and older developers are used to it: [git checkout](https://git-scm.com/docs/git-checkout). `git switch` is a newer command that is meant to be more intuitive and user-friendly. It's recommended to use `git switch` over `git checkout` for simply switching branches.

To switch to a branch called `prime`:

```bash
git switch prime

# or, the old way:
git checkout prime
```

For this course, we will stick to `git switch`.

## Assignment

1. [ ] Switch to `main`.
2. [ ] Run `git branch` to make sure it worked (the branch you are "on" has an asterisk next to it).
3. [ ] Switch back to `add_classics`
4. [ ] Run `git branch` to make sure it worked.

**Run and submit** the CLI tests.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Bear with a Back-End, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 7b1f541b-a333-4ac0-8317-8165530c0998

Submit

bootdev run 7b1f541b-a333-4ac0-8317-8165530c0998 -s

Run the CLI commands to test your solution.

1. git branch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - * add_classics
        - main
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.