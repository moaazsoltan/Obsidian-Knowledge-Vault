---
aliases: f50ed699-41e9-461c-b266-82aac35f7d76
modified: 2026-02-17 11:15:07
---
The `git branch -r` command shows remote branches that your local Git repository knows about. If you've deleted a branch from your remote repository (like GitHub), your local repository might not know about that change yet.

To update the list of remote branches that your local repository knows about, you can use the `git fetch` command with the `--prune` option. This command fetches the latest branches from the remote repository and removes any remote tracking branches which no longer exist on the remote repository.

**Here's the command:**
```bash
git fetch --prune
```


After running this command, `git branch -r` should no longer show the branches that you've deleted from your remote repository.