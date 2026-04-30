---
aliases: 48ecf8c8-431f-4202-9b82-251b01fe6ae7
modified: 2026-02-09 20:58:09
---
# Flags

As you've already seen in this course, some commands accept [flags](https://www.ibm.com/docs/en/aix/7.3?topic=names-command-flags). Flags are options that you can pass to a command to change its behavior.

For example, the `ls` command can take a `-l` flag to show a "long" listing of files:

```bash
ls -l
```

Or the `-a` flag to show "all" files, including hidden files:

```bash
ls -a
```

You can also combine flags:

```bash
ls -al
```

## Conventions

Whether or not a command takes flags, and what those flags are, is up to the developer of the command. That said there are some common conventions:

- Single-character flags are prefixed with a single dash (.e.g `-a`)
- Multi-character flags are prefixed with two dashes (e.g. `--help`)
- Sometimes the same flag can be used with a single dash or two dashes (e.g. `-h` or `--help`)

## Assignment

You've found that some files have been tampered with! To figure out which one it is, you need to know the number of bytes contained in each file.

1. [ ] Use the ["word count" command](https://www.ibm.com/docs/en/aix/7.3?topic=af-counting-words-lines-bytes-in-files-wc-command), `wc`, to count the number of bytes in the `worldbanc/public/pr_ideas.txt` file. Use the `man` command to figure out which flag you need to use.

Paste the number of bytes into the input field and submit your answer.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Incredibly Fluffy, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Submit

Show Checks