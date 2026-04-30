---
tags:
aliases: 56ff4000-c09b-47fc-a461-038e72eaa857
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:39
---
# Fast Forward Commit

Here's a diagram of a [fast-forward merge](https://git-scm.com/docs/git-merge#_fast_forward_merge). Before:

```
      C     other_branch
     /
A - B       main
```

After `git merge other_branch`:

```
            other_branch
A - B - C   main
```

No [merge commit](https://git-scm.com/docs/git-merge#_true_merge) is created.

## Assignment

1. [ ] Switch back to the `main` branch.
2. [ ] Make sure it doesn't have that last `G` commit with a quick `git log`.
3. [ ] Merge the `update_titles` branch into `main`. You should see a fast-forward merge happen automatically because `main` doesn't have any commits that aren't already in `update_titles`.
4. [ ] Delete the `update_titles` branch.

**Run and submit** the CLI tests.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Lover of Salmon, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run e15fb7d6-7bbb-4185-bd12-f46613207d1c

Submit

bootdev run e15fb7d6-7bbb-4185-bd12-f46613207d1c -s

Run the CLI commands to test your solution.

1. git --no-pager log --oneline
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - G:
        
2. git branch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - * main
        
    - Expecting stdout to contain none of:
        
        - update_titles
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.