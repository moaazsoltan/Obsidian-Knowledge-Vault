---
tags:
aliases: 8a4b181a-d80a-491a-be5d-d79a5b51f6fb
created: 2025-08-01 23:54:25
modified: 2026-02-17 11:15:57
visit-later: true
parent:
---
# `= this.file.name`
# Recursion on a Tree

Recursion is often used in "tree-like" structures. For example:

- Nested dictionaries
- File systems
- HTML documents
- JSON objects

That's because trees can have _unknown_ depth. It's hard to write a series of loops because you don't know how many levels deep the tree goes.

```python
for entry_i in directory:
    if entry_i.is_dir:
        for entry_j in entry_i:
            if entry_j.is_dir:
                for entry_k in entry_j:
                    ...
```

## Assignment

You're responsible for a module in Doc2Doc that can scan a file system (represented in our code as nested dictionaries) and create a list of the filenames.

Complete the recursive `list_files` function. It accepts two arguments:

- `parent_directory`: A dictionary of dictionaries representing the current directory. A child directory's value is a dictionary and a file's value is `None`.
- `current_filepath`: A string representing the current path (e.g. `/dir1/dir2/filename.txt`)

It should return a list of all filepaths in the `parent_directory`.

## Steps

1. [ ] Create an empty list to store the file paths.
2. [ ] Use a `for-loop` to iterate through the keys of the `parent_directory` dictionary:
    1. [ ] Use the key to create a new file path by concatenating a slash `/` and the key to the end of the `current_filepath`.
    2. [ ] If the value is `None`, the key is a filename. `.append()` the new file path to the list of file paths.
    3. [ ] Otherwise, the value is a child directory dictionary. Recursively call `list_files` with the child directory dictionary and the new file path.
    4. [ ] Use [`.extend()`](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists) to add the results of the recursive call to the list of file paths.
3. [ ] Return the list of file paths.

Example `parent_directory`:

```py
{
    "Documents": {
        "Proposal.docx": None,
        "Receipts": {
            "January": {
                "receipt1.txt": None,
                "receipt2.txt": None
            },
            "February": {
                "receipt3.txt": None
            }
        }
    },
}
```

Resulting list of file paths:

```py
[
    "/Documents/Proposal.docx",
    "/Documents/Receipts/January/receipt1.txt",
    "/Documents/Receipts/January/receipt2.txt",
    "/Documents/Receipts/February/receipt3.txt"
]
```
## Tips

- What's the base case? It looks a bit different than before, but it's just when a nested node's value is `None` because in that case we don't have any more directories to explore.
- You might be wondering why we used a loop! Loops are nice when we know how many times we need to iterate (the number of keys in the dictionary). Recursion is nice when we don't know how many times we need to iterate (the number of nested dictionaries).
- Use `.extend()` to add a list's items to another list:

```py
items = ["six-string lute", "petrified dragon egg", "the only ring"]
items.extend(["philospher's stone", "invisibility cloak", "moistened scimitar"])
# ["six-string lute", "petrified dragon egg", "the only ring", "philospher's stone", "invisibility cloak", "moistened scimitar"]
```