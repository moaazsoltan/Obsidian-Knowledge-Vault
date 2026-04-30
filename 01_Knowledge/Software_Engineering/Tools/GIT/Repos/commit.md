---
aliases: 29949a73-1c2a-4fa9-9a42-226cf7f487f1
modified: 2026-02-17 11:15:46
---
# Commit

After staging a file, we can [commit](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits) it.

A commit is a snapshot of the repository at a given point in time. It's a way to save the state of the repository, and it's how Git keeps track of changes to the project. A commit comes with a message that describes the changes made in the commit.

Here's how to [commit](https://git-scm.com/docs/git-commit) all of your staged files:

```bash
git commit -m "your message here"
```

## Assignment

1. [ ] Commit the `contents.md` file with the message `A: add contents.md`. _You wouldn't normally start a commit message with "A:", you'd just write the message, but we're going to use letters to help us easily identify commits in this course._
2. [ ] Run `git status` again, and you should see that the file is no longer staged.

**Run and submit** the CLI tests from **inside the `webflyx` directory**.

## Tip

If you screw up a commit message, you can change it with the `--amend` flag. For example:

```bash
# Change the last commit message
git commit --amend -m "A: add contents.md"
```

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Fearless Friday Deployer, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 321d7b2d-60b8-433c-9123-210bbf49c758

Submit

bootdev run 321d7b2d-60b8-433c-9123-210bbf49c758 -s

Run the CLI commands to test your solution.

1. git --no-pager log -n 1
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - A:
        - add contents.md
        - commit
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.