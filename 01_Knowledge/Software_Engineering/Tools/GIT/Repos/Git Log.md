---
aliases: 9dbf8feb-01b2-4837-bc83-b1d0c73bb914
modified: 2026-02-17 11:15:47
---
# Git Log

A Git repo is a (potentially very long) list of commits, where each commit represents the _full state of the repository_ at a given point in time.

The [git log](https://git-scm.com/docs/git-log) command shows a history of the commits in a repository. This is what makes Git a version control system. You can see:

- Who made a commit
- When the commit was made
- What was changed

## A Commit Hash

Each commit has a unique identifier called a "commit hash". This is a long string of characters that uniquely identifies the commit. Here's an example of mine:

```
5ba786fcc93e8092831c01e71444b9baa2228a4f
```

For convenience, you can refer to any commit or change within Git by using the first `7` characters of its hash. For mine, that's `5ba786f`.

## Assignment

Run the `git log` command. You should see your commit. Notice that `git log` (assuming the log is long enough) starts an interactive pager. You can scroll through the log with the arrow keys, and exit by pressing `q`.

Next, run `git log` again, but this time use the `-n` and `--no-pager` options to limit the maximum number of commits shown, and more importantly, to run it without the interactive pager. E.g.:

```bash
git --no-pager log -n 10
```

**Run and submit** the CLI tests.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Bear with a Back-End, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 865b32b2-1493-48aa-b32e-a1e7418bc609

Submit

bootdev run 865b32b2-1493-48aa-b32e-a1e7418bc609 -s

Run the CLI commands to test your solution.

1. git --no-pager log -n 1
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - Author
        - Date
        - commit
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.