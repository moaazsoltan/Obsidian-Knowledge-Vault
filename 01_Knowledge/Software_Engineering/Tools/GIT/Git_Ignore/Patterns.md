---
tags:
  - git_ignore
aliases: 2b53da02-d5f5-4602-9780-4ae2441e4937
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:37
---
# Patterns

It would be _rough_ if `.gitignore` files only accepted exact filepath section names. Luckily, they don't!

Let's go over some of the most common patterns.

## Wildcards

The `*` character matches any number of characters except for a slash (`/`). For example, to ignore _all_ `.txt` files, you could use the following pattern:

```
*.txt
```
## Rooted Patterns

Patterns starting with a `/` are anchored to the directory containing the `.gitignore` file. For example, this would ignore a `main.py` in the root directory, but not in any subdirectories:

```
/main.py
```
## Negation

You can negate a pattern by prefixing it with an exclamation mark (`!`). For example, to ignore all `.txt` files _except_ for `important.txt`, you could use the following pattern:

```
*.txt
!important.txt
```
## Comments

You can add comments to your `.gitignore` file by starting a line with a `#`. For example:

```
# Ignore all .txt files
*.txt
```

## Order Matters

The order of patterns in a `.gitignore` file determines their effect, and patterns can override each other. For example:

```
temp/*
!temp/instructions.md
```

Everything in the `temp/` directory would be ignored _except_ for `instructions.md`. If the order were reversed, `instructions.md` would be ignored.

You can read more about the patterns that are available in the [official documentation](https://git-scm.com/docs/gitignore#_pattern_format).

## Assignment

Use this `.gitignore` file to answer the question:

```
# *.js

*.txt
!names.txt

/src/main.py

content.md
```

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the King of the Keyboard, can assist... _for a price_.

/src/content.md

is not ignored

is ignored