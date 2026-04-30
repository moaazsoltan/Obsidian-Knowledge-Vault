---
tags:
aliases: 44837c0f-5042-4d61-9b06-15648064e6b5
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:10
---
# Nested Gitignore

Your `.gitignore` file does _not_ necessarily need to be at the root of your project.

It's fairly common to have multiple `.gitignore` files in different directories throughout a project. A nested `.gitignore` file only applies to the directory it's in and its subdirectories.

Let's say you have the following setup:

```
src/
├── assets/
│   ├── .gitignore
|   ├── cover_art.jpg
│   └── onlydevs.png
├── main.py
├── tests.py
├── venv/
│   └── bin/
|       ├── activate
│       └── python
.gitignore
```

Here are the contents of `src/assets/.gitignore`:

```
onlydevs.png
main.py
```

Here are the contents of the root `.gitignore`:

```
venv/bin/activate
```