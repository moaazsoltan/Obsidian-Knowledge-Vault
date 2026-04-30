---
tags:
aliases: d189b82d-b6fa-4225-b59e-3a9ec2ca0f1d
created: 2025-08-21 16:23:11
modified: 2026-02-17 11:15:55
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

## Assignment Answer
```python
def list_files(parent_directory, current_filepath=""):
    # base case
    if not isinstance(parent_directory, dict):
        # should return a list here for the base case to work correctly
        # otherwise it turns a string
        return [current_filepath] if current_filepath else ["/"]

    paths = []

    for name, sub_directory in parent_directory.items():
        next_path = f"{current_filepath}/{name}" if current_filepath else f"/{name}"
        paths.extend(list_files(sub_directory, next_path))
        
    return paths
```