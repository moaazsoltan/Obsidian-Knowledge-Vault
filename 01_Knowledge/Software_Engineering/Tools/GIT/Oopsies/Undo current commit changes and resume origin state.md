---
aliases: bedf2598-0b34-4f4c-8140-cb34da886b3b
modified: 2026-02-17 11:14:42
---
To discard all uncommitted changes in your Git repository, you can use the following commands:

1. **Discard changes in tracked files:**
    
    git checkout -- .
    
2. **Remove untracked files and directories:**
    
    git clean -fd
    

Be cautious, as these commands will permanently remove your uncommitted changes and untracked files.