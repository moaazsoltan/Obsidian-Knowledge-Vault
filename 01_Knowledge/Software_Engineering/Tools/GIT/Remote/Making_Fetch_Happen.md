---
tags:
  - git_fetch
  - git_remote
aliases: add7adde-e017-413a-908d-f4137cbc80fd
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:31
---
# Making Fetch Happen

Now, to bring the remote `webflyx` repo's info into our `webflyx-local` repo, we have to [fetch](https://git-scm.com/docs/git-fetch) it.

## Command

```bash
git fetch
```

This downloads copies of all the contents of the `.git/objects` directory (and other bookkeeping information) from the remote repository into your current one.

## Assignment

1. [ ] Run `git fetch` inside the `webflyx-local` repo.
2. [ ] Run `find .git/objects` to see all the new objects that were fetched!

**Run and submit** the CLI tests from the root of the **`webflyx-local` directory**.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Primeval 10x Developer, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 874bc151-49f5-4e84-b7b4-a20d4260871d

Submit

bootdev run 874bc151-49f5-4e84-b7b4-a20d4260871d -s

Run the CLI commands to test your solution.

1. find .git/objects | head -n 20
    - Expecting exit code: 0
    - Expecting to have more than 10 lines

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.