---
tags:
aliases: d0f0533d-34f4-47e5-8ee8-ba199c71b13f
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:46
---
# New Branch

You should already be on the `main` branch: your "default" branch. You can always check with `git branch`.

## Two Ways to Create a Branch

```bash
git branch my_new_branch
```

This creates a new branch called `my_new_branch`. The thing is, I rarely use this command because usually I want to create a branch and switch to it immediately. So I use this command instead:

```bash
git switch -c my_new_branch
```

The [switch](https://git-scm.com/docs/git-switch) command allows you to switch branches, and the `-c` flag tells Git to create a new branch if it doesn't already exist.

When you create a new branch, it uses the _current commit_ you are on as the branch base. For example, if you're on your `main` branch with 3 commits, `A`, `B`, and `C`, and then you run `git switch -c my_new_branch`, your new branch will look like this:

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/oah2FRD-1228x682.png)

## Assignment

1. [ ] Create and switch to a new branch called `add_classics`, it should have the same commits as the `main` branch.
2. [ ] Run `git branch` to verify that you are on the new branch.

**Run and submit** the CLI tests.

## Troubleshooting

The switch command was introduced in Git version 2.23.0, so you might not have it if you're using an older version of Git.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Gormless Glutton, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 02f31255-f521-4317-946a-a8a9ca67e7cf

Submit

bootdev run 02f31255-f521-4317-946a-a8a9ca67e7cf -s

Run the CLI commands to test your solution.

1. git branch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - * add_classics
        - main
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.