---
tags:
  - git_remote
aliases: 77143217-6d4f-4699-942a-a4c5f2adba4b
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:35
---
# Adding a Remote

In git, another repo is called a "remote." The standard convention is that when you're treating the remote as the "authoritative source of truth" (such as GitHub) you would name it the "origin".

By "authoritative source of truth" we mean that it's the one you and your team treat as the "true" repo. It's the one that contains the most up-to-date version of the accepted code.

# Command Syntax

```bash
git remote add <name> <uri>
```

## Assignment

Inside our new repo, add `webflyx` as a remote. Give it the name `origin`. The `uri` should just be a relative path to the `webflyx` directory, in our case, `../webflyx`.

**Run and submit** the CLI tests from inside the new **`webflyx-local` directory**.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Bear with a Back-End, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run ad1ac5e6-8ce7-4fc8-b603-6a359ba9c715

Submit

bootdev run ad1ac5e6-8ce7-4fc8-b603-6a359ba9c715 -s

Run the CLI commands to test your solution.

1. git remote get-url origin
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - ../webflyx
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.