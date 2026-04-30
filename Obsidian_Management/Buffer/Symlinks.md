---
tags: 
aliases: 3b7415d5-56a5-41a0-905f-fcac54b1362d
created: 2025-08-28 11:41:38
modified: 2025-08-28 11:41:38
visit-later: true
parent: 
updated: 2025-11-24T21:41
---
# `= this.file.name`
### What is a symlink?

A **symbolic link** (or _symlink_) is basically a _shortcut_ or _alias_ to another file or folder.

- On Linux/macOS, you make one with:
    
    ```bash
    ln -s /actual/target/path shortcut_name
    ```
    
- Now `shortcut_name` looks like a file/folder, but when you use it, the OS quietly redirects you to `/actual/target/path`.
    

---
### Analogy
Think of it like:
- **Real folder**: Your house.
- **Symlink**: A signpost in the street that says _“This way → Adam’s House”_.
    
If you open the signpost, you’re not really in a new house — you’ve just been redirected to the real one.

---
### Why it matters

Suppose your project tree is:

```
AiAgentProject/
└── functions/
    ├── get_files_info.py
    └── test_directory/   <-- real folder
```

If `test_directory` is a **real folder**, then:

```py
abspath("test_directory")  -> /.../AiAgentProject/functions/test_directory
realpath("test_directory") -> /.../AiAgentProject/functions/test_directory
```

They’re identical. ✅

But if `test_directory` were a **symlink** to `/etc`:

```py
abspath("test_directory")  -> /.../AiAgentProject/functions/test_directory
realpath("test_directory") -> /etc
```

So `realpath` shows you _where the signpost points_, while `abspath` only shows you the signpost itself.

---

### Why developers care

- **abspath** is fine for normal path cleanup.
    
- **realpath** is safer when you’re trying to make sure a file really lives _inside_ a directory (e.g. sandboxing, security). Without it, someone could drop a symlink in your project folder that secretly points outside.
    