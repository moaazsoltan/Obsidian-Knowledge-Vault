---
tags:
  - git_reset
aliases: 8ce08ee0-5ecb-400d-99fe-44a6d80812b9
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:37
---
# Git Reset Hard

In the last lesson, we undid a commit but kept the changes. We don't want to keep the changes to `titles.md`, here's how to reset those changes.

```bash
git reset --hard COMMITHASH
```

This is useful if you just want to go back to a previous commit and discard all the changes.

## Assignment

1. [x] Run `git status` to confirm a staged change that modified the `titles.md` file. ✅ 2025-06-28
2. [x] Run `git reset --hard <I commit hash>` to undo the change. ✅ 2025-06-28
3. [x] Check to make sure the `titles.md` file is reset: ✅ 2025-06-28

```bash
git status
```

**Run and submit** the CLI tests from the **root of your `webflyx` directory**.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Magnificent, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run eb5c6d9f-6203-4174-8e32-e261a707d7fe

Submit

bootdev run eb5c6d9f-6203-4174-8e32-e261a707d7fe -s

Run the CLI commands to test your solution.

1. git status
    - Expecting exit code: 0
    - Expecting stdout to contain none of:
        
        - modified:
        - titles.md
        
2. cat titles.md
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - # Titles
        
    - Expecting stdout to contain none of:
        
        - * The Internship
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.