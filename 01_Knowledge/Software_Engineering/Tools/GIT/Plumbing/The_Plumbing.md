---
aliases: a171c371-c42b-4943-b665-a1e898aa9115
modified: 2026-02-17 11:15:30
---
# The Plumbing

So far we've been using Git in a "porcelain" manner. But to sate our insatiable curiosity, let's take a look at some of the "plumbing".

## It's Just Files All the Way Down

All the data in a Git repository is stored directly in the (hidden) `.git` directory. That includes all the commits, branches, tags, and other objects we'll learn about later.

Git is made up of [objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) that are stored in the `.git/objects` directory. A commit is just a type of object.

## Assignment

1. Use `git log -n 10` to find your commit hash again.
2. Use `ls -al` to list the contents of the `.git/objects` directory.
3. Look for a directory that suspiciously matches the first two characters of your commit hash.
4. Use `ls -al` to list the contents of that directory and answer the question.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Master of Mondays, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Which of these most closely matches the format of the path to the file?

.git/objects/65cf0768bef00a6df9c52d156625675e1045a504

.git/objects/65/cf0768bef00a6df9c52d156625675e1045a504

.git/objects/65/cf0768b

.git/commits/65cf0768bef00a6df9c52d156625675e1045a504