---
tags:
aliases: 5631929f-20e2-4c3c-b81c-72353b37d897
created: 2025-08-28 11:24:30
modified: 2025-12-10 11:10:21
visit-later: true
parent:
---
# `= this.file.name`

## Standard library functions for directory management
Here are some standard library functions you'll find helpful:

- [`os.path.abspath()`](https://docs.python.org/3/library/os.path.html#os.path.abspath): Get an absolute path from a relative path
- [`os.path.join()`](https://docs.python.org/3/library/os.path.html#os.path.join): Join two paths together safely (handles slashes)
- [`.startswith()`](https://docs.python.org/3/library/stdtypes.html#str.startswith): Check if a string starts with a substring
- [`os.path.isdir()`](https://docs.python.org/3/library/os.path.html#os.path.isdir): Check if a path is a directory
- [`os.listdir()`](https://docs.python.org/3/library/os.html#os.listdir): List the contents of a directory
- [`os.path.getsize()`](https://docs.python.org/3/library/os.path.html#os.path.getsize): Get the size of a file
- [`os.path.isfile()`](https://docs.python.org/3/library/os.path.html#os.path.isfile): Check if a path is a file
- [`.join()`](https://docs.python.org/3/library/stdtypes.html#str.join): Join a list of strings together with a separator
- [`os.path.abspath`](https://docs.python.org/3/library/os.path.html#os.path.abspath): Get an absolute path from a relative path
- [`os.path.join`](https://docs.python.org/3/library/os.path.html#os.path.join): Join two paths together safely (handles slashes)
- [`.startswith`](https://docs.python.org/3/library/stdtypes.html#str.startswith): Check if a string starts with a specific substring
- [`os.path.isfile`](https://docs.python.org/3/library/os.path.html#os.path.isfile): Check if a path is a file
- [`os.path.exists`](https://docs.python.org/3/library/os.path.html#os.path.exists): Check if a path exists
- [`os.makedirs`](https://docs.python.org/3/library/os.html#os.makedirs): Create a directory and all its parents
- [`os.path.dirname`](https://docs.python.org/3/library/os.path.html#os.path.dirname): Return the directory name

## Realpath VS Abspath

When using python there is real path and absolute path. Absolute path

> **`abspath`** → “where this path lives relative to me, without following links.”
> **`realpath`** → “follow symlinks all the way to the real target.”

## Guard Rail Testing
> [!Warning] Guard Railing
> For guardrails to set limitations I should be using realpath. It is safer. 

```bash
# make a "secret" folder outside your project
mkdir -p /tmp/outside_secret
echo "hacked!" > /tmp/outside_secret/escape.txt

# inside functions/, make a symlink that *looks* safe
ln -s /tmp/outside_secret functions/innocent_link

```

```python
import os

# pretend "functions" is our safe working directory
wd = os.path.realpath("functions")

# path under functions/
p = "functions/innocent_link"

ap = os.path.abspath(p)   # absolute path to symlink
rp = os.path.realpath(p)  # real target of symlink

print("Working dir (wd):", wd)
print("abspath:", ap)
print("realpath:", rp)

print("\nGuardrail check:")
print("commonpath([wd, ap]) == wd :", os.path.commonpath([wd, ap]) == wd)
print("commonpath([wd, rp]) == wd :", os.path.commonpath([wd, rp]) == wd)
```