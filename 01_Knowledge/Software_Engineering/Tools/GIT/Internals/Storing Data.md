---
aliases: 019c2aa1-4fdf-4cba-8d03-01743aa16839
modified: 2026-02-17 11:16:00
---
# Storing Data

Git stores an entire _snapshot_ of files on a _per-commit_ level. This was a surprise to me! I always assumed each commit only stored the _changes_ made in that commit.

## Optimization

While it's true that Git stores entire snapshots, it _does_ have some performance optimizations so that your `.git` directory doesn't get too unbearably large.

- Git [compresses and packs](https://git-scm.com/book/en/v2/Git-Internals-Packfiles) files to store them more efficiently.
- Git deduplicates files that are the same across different commits. If a file doesn't change between commits, Git will only store it once.

## Assignment

1. [ ] Use `git cat-file -p` to view the hash of the `blob` for the `titles.md` file in your last commit. Save that hash somewhere in your notes.
2. [ ] Add a new directory to your project called `quotes`. Inside, add two files:

`starwars.md`:

```md
- "May the Force be with you"
- "I find your lack of faith disturbing"
- "I am your father"
- "Do or do not. There is no try"
- "I've got a bad feeling about this"
```

`dune.md`:

```md
- "May thy knife chip and shatter"
- "A Great Man Doesn't Seek To Lead. He's Called To It."
- "An Animal Caught In A Trap Will Gnaw Off Its Own Leg To Escape. What Will You Do?"
- "When Is A Gift Not A Gift?"
```

3. [ ] Stage and commit both files in a _single commit_ with a message starting with `C:`
    - For example, `C: add quotes`.
4. [ ] Use the command `cat-file` to view the hash of the `blob` for the `titles.md` file _again_ in the latest commit. You should notice that it still has the same hash _because the file hasn't changed_.

**Run and submit** the CLI tests from the **root of your repo**.

## Tip

You can stage each file separately:

```bash
git add quotes/starwars.md
git add quotes/dune.md
```

Or you can stage all the changes in your repo at once:

```bash
git add .
```

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Gormless Glutton, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 1e2eb318-2a6f-44a0-bc93-e9cdd9510ebe

Submit

bootdev run 1e2eb318-2a6f-44a0-bc93-e9cdd9510ebe -s

Check the output of your CLI command to see a results breakdown.

1. git --no-pager log -n 1
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - C:
        
2. cat ./quotes/starwars.md
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - May the Force be with you
        - I find your lack of faith disturbing
        - I am your father
        - Do or do not. There is no try
        - I've got a bad feeling about this
        
3. cat ./quotes/dune.md
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - May thy knife chip and shatter
        - A Great Man Doesn't Seek To Lead. He's Called To It.
        - An Animal Caught In A Trap Will Gnaw Off Its Own Leg To Escape. What Will You Do?
        - When Is A Gift Not A Gift?
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.