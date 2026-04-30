---
tags:
  - "#git_log"
aliases: 79aaa299-71f9-444c-854a-17d266ff6759
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:48
---
# Log Flags

As you know, `git log` shows you the history of commits in your repo. There are a few flags I like to use from time to time to make the output easier to read.

The first is [`--decorate`](https://git-scm.com/docs/git-log#Documentation/git-log.txt---decorateshortfullautono). It can be one of:

- `short` (the default)
- `full` (shows the full ref name)
- `no` (no decoration)

`--decorate` is now automatically applied as of version `2.12.2`. Here are more options you should know:

Run `git log --decorate=full`. You should see that instead of just using your branch name, it will show the full ref name. A [ref](https://git-scm.com/book/en/v2/Git-Internals-Git-References) is just a pointer to a commit. All branches are refs, but not all refs are branches.

Run `git log --decorate=no`. You should see that the branch names are no longer shown at all.

The second is [`--oneline`](https://git-scm.com/docs/git-log#Documentation/git-log.txt---oneline). This flag will show you a more compact view of the log. I use this one all the time, it just makes it so much easier to see what's going on.

```bash
git log --oneline
```

## Assignment

Run `git log` with full decoration and the oneline flag.

**Run and submit** the CLI tests.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Gormless Glutton, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 4c6ecd20-8510-4b37-918a-763fbade5e05

Submit

bootdev run 4c6ecd20-8510-4b37-918a-763fbade5e05 -s

Run the CLI commands to test your solution.

1. git --no-pager log --decorate=full --oneline
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - refs/heads/main
        - refs/heads/add_classics
        
    - Expecting stdout to contain none of:
        
        - Author:
        - Date:
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.