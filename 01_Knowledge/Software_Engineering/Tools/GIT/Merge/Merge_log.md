---
tags:
  - git_merge
  - git_log
  - git_cli
aliases: 2219c149-2368-4dc1-9e7b-8c0261f76820
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:35
---
# Merge Log

1.00

Your output from `git log --oneline --decorate --graph --parents` (aside from the hashes) should look _something_ like:

```
*   89629a9 d234104 b8dfd64 (HEAD -> main) F: Merge branch 'add_classics'
|\
| * b8dfd64 fba0999 (tag: 5.8, add_classics) D: add classics
* | d234104 fba0999 (tag: 6.1) E: update contents
|/
* fba0999 1381199 (tag: 3.8, origin/master, origin/main, master) C: add quotes
* 1381199 a21228f (tag: 3.7) B: add titles.md
* a21228f A: add contents.md
```

Each asterisk `*` represents a commit in the repository. There are multiple commit hashes on each line because the `--parents` flag logs the parent hash(es) as well.

- The first line, with these three hashes: `89629a9 d234104 b8dfd64` is our recent merge commit. The first hash, `89629a9` is the merge commit's hash, and the other two are the parent commits.
- The next section is a visual representation of the branch structure. It shows the commits on the `add_classics` branch and the `main` branch before the merge. Notice that they both share a common parent.
- The next two lines are just "normal" commits, each pointing to their parent.
- The last line is the initial commit and therefore has no parent.
```bash
adam@monsterlaptop:~/Repos/webflyx$ git log --oneline --decorate --graph --parents
*   9e533ba f094a95 1a4f586 (HEAD -> main) F: Merge branch 'add_classics'
|\  
| * 1a4f586 5e52b8f (add_classics) D: adds classics.
* | f094a95 5e52b8f E: updates contents.md
|/  
* 5e52b8f 2261663 C: add quotes.
* 2261663 da58508 B: add titles
* da58508 A: add contents.md
adam@monsterlaptop:~/Repos/webflyx$ 

```
