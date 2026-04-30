---
tags:
aliases: aea44b48-b6cc-4ede-ba7a-5cd02c0ec344
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:54
---
# Merge

"What's the point of having multiple branches?" you might ask. They're most often used to safely make changes without affecting your (or your _team's_) primary branch. However, once you're happy with your changes, you'll want to [merge](https://git-scm.com/docs/git-merge) them back into the main branch so that they make their way into the final product.

1.00

## Visual

Let's say you're in a state where you have two branches, each with their own unique commits:

```
A - B - C    main
   \
    D - E    other_branch
```

If you merge `other_branch` into `main`, Git combines both branches by creating a new commit that has _both_ histories as parents. In the diagram below, `F` is a [merge commit](https://git-scm.com/docs/git-merge#_true_merge) that has `C` and `E` as parents. `F` brings all the changes from `D` and `E` back into the `main` branch.

```
A - B - C - F    main
   \     /
    D - E        other_branch
```

## Assignment

1. [ ] Switch back to `main`. Next, our `contents.md` file is eerily empty... update it to contain:

```md
# contents

- titles.md: The movie titles in the WebFlyx collection
- classics.csv: A comma-separated list of classic movies
- quotes: A directory of files containing memorable quotes from movies
```

2. [ ] Commit the changes with a message starting with `E:`. We should now have a commit history that looks like this:

```
A - B - C - E    main
         \
           D     add_classics
```

Run `git log --oneline --graph --all` and you should see a nice ASCII art representation of your commit history.

- [git log --graph docs](https://git-scm.com/docs/git-log#Documentation/git-log.txt---graph)
- [git log --all docs](https://git-scm.com/docs/git-log#Documentation/git-log.txt---all)

**Run and submit** the CLI tests.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Gormless Glutton, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 5a03b470-0ae5-45be-83e2-dd548497214f

Submit

bootdev run 5a03b470-0ae5-45be-83e2-dd548497214f -s

Run the CLI commands to test your solution.

1. git --no-pager log --oneline --graph --all
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - A:
        - B:
        - C:
        - D:
        - E:
        - |/
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.