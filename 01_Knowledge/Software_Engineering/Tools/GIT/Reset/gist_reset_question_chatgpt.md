---
aliases: 9b14bcac-9d8a-4a93-a40c-fdab86aad87d
modified: 2026-02-17 11:15:28
---
`git reset --hard <commit hash>`
`git reset -- hard origin/master`

___
To remove any files that aren't in the original remote repository, follow these steps:

1. **Fetch and Compare Files:**
    - Fetch the list of files from the original remote repository at [githubname/DAaA](vscode-file://vscode-app/c:/Users/smoaa/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.esm.html).
    - Compare this list with the files in your local repository.
2. **Identify and Remove Extra Files:**
    - Identify files in your local repository that are not present in the remote repository.
    - Remove these identified files from your local repository.
3. **Check the Status:**
    - Ensure your local repository matches the remote repository after the removals.
    - Commit and push changes to the local repository if necessary.

Here's a series of commands you can use to achieve this:
```Bash
# Fetch the latest changes from the remote repository

git fetch origin

# Reset the local repository to match the remote repository

git reset --hard origin/main

# Remove any untracked files and directories

git clean -fd
```

Please make sure you have committed any necessary changes before running these commands, as they will remove untracked files and directories.