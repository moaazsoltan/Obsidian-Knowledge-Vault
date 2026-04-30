---
aliases: 606e1519-b48b-483f-8c24-5708074449b9
modified: 2026-02-17 11:15:34
---
# Cat File

Luckily, Git has a built-in plumbing command, [cat-file](https://git-scm.com/docs/git-cat-file), that allows us to see the contents of a commit without needing to futz around with the object files directly.

```bash
git cat-file -p <hash>
```

## Assignment

1. [ ] Use the `cat-file` command to view the contents of your last commit.
2. [ ] For the CLI to be able to check your output, do it again, but redirect the output to a temporary file:

```bash
catfile-command-here > /tmp/catfileout.txt
```

**Run and submit** the CLI tests.

## Tip

Use `git log -1` to get the hash of your last commit.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Magnificent, am happy to help! Ask me anything about the lesson. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 7affbcbd-1455-43f3-868a-b10662921a91

Submit

bootdev run 7affbcbd-1455-43f3-868a-b10662921a91 -s

Check the output of your CLI command to see a results breakdown.

1. cat /tmp/catfileout.txt
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - tree
        - author
        - committer
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.