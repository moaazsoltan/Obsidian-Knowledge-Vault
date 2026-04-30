---
tags:
  - GitHub
  - git_configuration
aliases: d9d7fdef-6c49-4715-a4ed-4fb33f5d4a4d
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:37
---
# GitHub Repo

Just like we created a `webflyx-local` repo and used `webflyx` as a remote, GitHub makes it easy to create "remote" repos that are hosted on their servers.

## Assignment

1. [ ] Create a [new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository) on GitHub called `webflyx`. Leave it completely blank, and make sure it's public (for now, you can always change it later).
2. [ ] Authenticate your local Git configuration with your GitHub account. [Install](https://github.com/cli/cli#installation) the [GitHub CLI](https://cli.github.com/). One quick and easy installation method is to use [Webi](https://webinstall.dev/gh) by simply running:

```bash
curl -sS https://webi.sh/gh | sh
```

3. [ ] Make sure you're authenticated by running this command to [login through your browser](https://docs.github.com/en/github-cli/github-cli/quickstart#prerequisites):

```bash
gh auth login
```

If for some reason your browser fails to open automatically, paste the code at `https://github.com/login/device`.

4. [ ] Navigate back into your `webflyx` repo locally, it's going to be our "local" repo, you can forget about or delete `webflyx-local` if you want.
5. [ ] [Add a remote](https://git-scm.com/docs/git-remote) to your `webflyx` repo that points to the GitHub repo you just created. That command should look something like this:

```bash
git remote add origin https://github.com/your-username/webflyx.git
```

_Be sure to replace `your-username` with your actual GitHub username!_

6. [ ] Run `git ls-remote` to make sure the remote was added correctly.

**Run and submit** the CLI tests from inside your **`webflyx` directory**.
