---
aliases: 4fa91f71-07d2-4b77-909d-6a91f4944510
modified: 2026-02-17 11:15:39
---
# The Object File

Let's take a look at what's inside this suspicious commit object file.

## Assignment

1. [ ] Try to [cat](https://man7.org/linux/man-pages/man1/cat.1.html) the contents of the commit object file (which will interpret the contents as text).

```bash
cat path/to/file/from-before
```

Nope... it's a mess. The contents have been compressed to raw bytes!

2. [ ] Try again with the [xxd](https://linux.die.net/man/1/xxd) command to print the contents of the file in hexadecimal format:

```bash
xxd path/to/file/from-before
```

You may need to install [xxd](https://linux.die.net/man/1/xxd).

3. [ ] Do that again, but redirect the output to a temporary file so the tests can read it:

```bash
xxd path/to/file/from-before > /tmp/commit_object_hex.txt
```

**Run and submit** the CLI tests.

## Hint

It's the file you used to answer the previous question...

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Bane of End-Users, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 4efdf7b5-dd51-40ea-99e3-4e221e24bd0f

Submit

bootdev run 4efdf7b5-dd51-40ea-99e3-4e221e24bd0f -s

Run the CLI commands to test your solution.

1. cat /tmp/commit_object_hex.txt
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - 0000000:
        - 0000010:
        - 0000020:
        - 0000030:
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.
