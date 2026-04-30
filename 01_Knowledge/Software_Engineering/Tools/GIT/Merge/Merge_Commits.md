---
tags:
  - git_merge
aliases: 94d92412-8e92-4e29-85a3-a801d631f56c
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:58
---
# Merge Commits

A merge commit is the result of merging two branches together.

1.00

Let's say we start with this:

```
A - B - C    main
   \
    D - E    vimchadsonly
```

And we merge `vimchadsonly` into `main` by running this while on `main`:

```bash
git merge vimchadsonly
```

The merge will:

1. Find the "merge base" commit, or "best common ancestor" of the two branches. In this case, `A`.
2. Replay the changes from `main`, starting from the best common ancestor, into a new commit.
3. Replay the changes from `vimchadsonly` onto `main`, starting from the best common ancestor.
4. Records the result as a new commit, in our case, `F`.
5. `F` is special because it has _two parents_, `C` and `E`.

**After:**

```
A - B - C - F    main
   \     /
    D - E        vimchadsonly
```

## Assignment

Your current `webflyx` commit history should look like this:

```
A - B - C - E    main
         \
           D     add_classics
```

1. [ ] Merge the changes from the `add_classics` branch into the `main` branch. _You will be presented with a code editor to change the commit message. Update the message to start with `F:`. Aside from that, use the default message. E.g. `F: Merge branch 'add_classics'`_.
2. [ ] Save the file, and close the editor. _See the tips below if you don't know how to exit the editor._
3. [ ] From the `main` branch run `git log --oneline --decorate --graph --parents`. This should give you a nice visual representation of the merge commit.

**Run and submit** the CLI tests **while still on `main`**.

## Tips

Remember, if you mess up a commit message, you can change it with the `--amend` flag. For example:

```bash
git commit --amend -m "F: Merge branch 'add_classics'"
```

To save and exit the editor:

- If [Nano](https://www.nano-editor.org/) was opened, press `ctrl+x`, then `y` to confirm, and `Enter` to save.
- If [Vim](https://www.vim.org/) was opened, press `esc`, then `:` to enter command mode, then `wq` to write and quit.
- If [VSCode](https://code.visualstudio.com/) was opened, press `ctrl+s` or `cmd+s` to save, then click the `x` button to close.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Master of Mondays, can assist _without penalty_!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 41af0d0d-9805-4dd0-b7f8-6526a6d42ec8

Submit

bootdev run 41af0d0d-9805-4dd0-b7f8-6526a6d42ec8 -s

Check the output of your CLI command to see a results breakdown.

1. git --no-pager log --oneline --decorate --graph --parents
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - F:
        - |\
        
2. git branch
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - * main
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.