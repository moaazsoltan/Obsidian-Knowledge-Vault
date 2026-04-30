---
tags:
  - git_configuration
aliases: 7f73d5b8-b6bc-435f-ae29-9dfc6f1143bc
modified: 2026-02-17 11:15:52
---
# Git Config

Git stores author information so that when you're making a commit it can track _who_ made the change. Here's how you might update your global [Git configuration](https://git-scm.com/docs/git-config) (don't do this yet):

```bash
git config --add --global user.name "ThePrimeagen"
git config --add --global user.email "the.primeagen@aol.com"
```

Let's take the command apart:

- `git config`: The command to interact with your Git configuration.
- `--add`: Flag stating you want to _add_ a configuration.
- `--global`: Flag stating you want this configuration to be stored globally in your `~/.gitconfig`. The opposite is "local", which stores the configuration in the current repository only.
- `user`: The section.
- `name`: The key within the section.
- `"ThePrimeagen"`: The value you want to set for the key.

## Assignment

You can actually store any old data in your Git configuration. Granted, only certain keys are _used_ by Git, but you can store whatever you want.

Set the following useless key/value pairs in your _local_ Git configuration for the Webflyx repository (omit the `--global` flag to set them locally):

- `webflyx.ceo` `"ThePrimeagen"`
- `webflyx.cto` `"TheLaneagen"`
- `webflyx.valuation` `"mid"`

Git has a command to view the contents of your config:

```bash
git config --list --local
```

You can also just view the contents of your local config file directly:

```bash
cat .git/config
```

**Run and submit** the CLI tests.

## Tip

Git version 2.46.0 added `git config list` to replace `git config --list`, though both still work.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Incredibly Fluffy, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 8c3b66a7-a454-480b-a0db-9cd34a721cef

Submit

bootdev run 8c3b66a7-a454-480b-a0db-9cd34a721cef -s

Run the CLI commands to test your solution.

1. git config --list --local
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - ceo=ThePrimeagen
        - cto=TheLaneagen
        - valuation=mid
        - webflyx
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.