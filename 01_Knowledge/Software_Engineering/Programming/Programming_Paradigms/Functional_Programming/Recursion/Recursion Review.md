---
tags:
aliases: 74fd3583-d9e0-4ccf-9269-2a1d2a08033d
created: 2025-08-01 22:36:09
modified: 2026-02-17 11:15:22
visit-later: true
parent:
---
# `= this.file.name`
# Recursion Review

![](https://imgs.xkcd.com/comics/tabletop_roleplaying.png)

-- [xkcd](https://xkcd.com/244/)

_I hate explaining jokes, but in case you don't get the comic:_ The joke is that the characters within the Dungeons and Dragons game are _also_ playing their own Dungeons and Dragons game. Maybe _their_ character's game of DnD also has characters playing DnD, and so on, recursively forever.

## Another Example

```python
def print_chars(word, i):
    if i == len(word):
        return
    print(word[i])
    print_chars(word, i + 1)

print_chars("Hello", 0)
# H
# e
# l
# l
# o
```

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Master of Mondays, can assist _without penalty_!

What happens if a recursive function has no base case?

It's no longer considered recursive

It will keep calling itself forever, resulting in an infinite loop

Alan Turing comes back from the dead to haunt the author

Explain