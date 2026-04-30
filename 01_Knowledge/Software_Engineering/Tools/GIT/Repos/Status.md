---
aliases: 4db1d900-2f19-482f-b3a0-69290cb6edf3
modified: 2026-02-17 11:15:48
---
# Status

A file can be in one of [several states](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository#_the_very_basics) in a Git repository. Here are a few important ones:

- `untracked`: Not being tracked by Git
- `staged`: Marked for inclusion in the next commit
- `committed`: Saved to the repository's history

The `git status` command shows you the current state of your repo. It will tell you which files are untracked, staged, and committed.

## Assignment

Every good content management system needs a table of contents.

1. [ ] Create a file in the root of your `webflyx` directory called `contents.md` and add the following text to the file:

```markdown
# contents
```

2. [ ] Save the file, then run:

```bash
git status
```

**Run and submit** the CLI tests from within the **`webflyx` directory**.

## Troubleshooting

This course expects Git's output to be in English. If it is not, you can temporarily set your terminal to English.

```sh
export LANG=en_US.UTF-8
```

You might need to install the [language pack](https://askubuntu.com/questions/149876/how-can-i-install-one-language-by-command-line) for your system, e.g. `sudo apt-get install language-pack-en` for Ubuntu.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Hump Day Holdout, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Copy/paste one of the following commands into your terminal:

Run

bootdev run f330368c-734c-4708-971b-2ad33b4b7f52

Submit

bootdev run f330368c-734c-4708-971b-2ad33b4b7f52 -s

Run the CLI commands to test your solution.

1. git status
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - Untracked files
        - contents.md
        
2. cat contents.md
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - # contents
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.