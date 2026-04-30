---
tags:
  - git_reset
aliases: 27120ce8-873a-45fe-9086-c55806a6ed57
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:45
---
# Undoing Changes

One of the major benefits of using Git is the ability to undo changes. There are _a lot_ of different ways to do this, but first, we'll start by going back in the commit history without discarding changes.

## Assignment

The new intern at Webflyx tried to add his favorite movie to the `titles.md` file, but overwrote the entire file by mistake!

1. [ ] To simulate that on the `update_dune` branch, go ahead and overwrite `titles.md` with this line: `* The Internship`

```bash
echo "* The Internship" > titles.md
```

2. [ ] Make sure the file is changed by running `git status`, then commit the changes. (Use a commit message starting with `J:`)

**Run and submit** the CLI tests.

If you have disabled [clobbering](https://en.wikipedia.org/wiki/Clobbering) and get an error saying the file already exists, use the `>|` operator instead of `>` to forcibly truncate the file.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Sleepy Spellcaster, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run bb5f3005-894f-4d2f-80d1-75f4f143dd0d

Submit

bootdev run bb5f3005-894f-4d2f-80d1-75f4f143dd0d -s

Run the CLI commands to test your solution.

1. cat titles.md
    - Expecting exit code: 0
    - Expecting stdout to contain none of:
        
        - # Titles
        
    - Expecting stdout to contain all of:
        
        - * The Internship
        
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
        - H
        - I
        - J
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.