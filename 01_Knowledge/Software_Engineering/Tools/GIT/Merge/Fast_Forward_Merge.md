---
tags:
  - git_merge
aliases: 04de860e-98ae-4702-b39b-05bcbab82cb9
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:54
---
# Fast Forward Merge

The simplest type of merge is a [fast-forward merge](https://git-scm.com/docs/git-merge#_fast_forward_merge). Let's say we start with this:

```
      C     delete_vscode
     /
A - B       main
```

And we run this while on `main`:

```bash
git merge delete_vscode
```

Because `delete_vscode` has _all the commits_ that `main` has, Git automatically does a fast-forward merge. It just moves the pointer of the "base" branch to the tip of the "feature" branch:

```
            delete_vscode
A - B - C   main
```

Notice that with a fast-forward merge, **no [merge commit](https://git-scm.com/docs/git-merge#_true_merge) is created**.

This is a common workflow when working with Git on a team of developers:

1. Create a branch for a new change
2. Make the change
3. Merge the branch back into `main` (or whatever branch your team dubs the "default" branch)
4. Remove the branch
5. Repeat

## Assignment

Because the `add_classics` branch has been merged into `main`, we don't need it anymore.

1. [ ] Delete the `add_classics` branch:

```bash
git branch -d add_classics
```

2. [ ] Create a new branch off `main` called `update_titles`. You can use [git switch -c](https://git-scm.com/docs/git-switch#Documentation/git-switch.txt--cltnew-branchgt).
3. [ ] Add a commit to that branch that updates the `titles.md` file and add "The Curious Case of Benjamin Button" as the final entry in the list of movies. Use `G:` to prefix the commit message.
4. [ ] Run `git log --oneline` to make sure the commit is there.

**Run and submit** the CLI tests from the **`update_titles` branch**.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Master of Mondays, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 9e41bec4-ca71-41a0-bcbd-9cdb5a08867c

Submit

bootdev run 9e41bec4-ca71-41a0-bcbd-9cdb5a08867c -s

Run the CLI commands to test your solution.

1. git --no-pager log --oneline
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - G:
        
2. git branch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - * update_titles
        
    - Expecting stdout to contain none of:
        
        - add_classics
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.