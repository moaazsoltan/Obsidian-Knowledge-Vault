---
tags:
aliases: 2376d663-3ee1-40c9-88f5-f9fd0d06d9a8
created: 2025-09-17 16:39:11
modified: 2025-09-17 16:39:11
visit-later: true
parent:
---
# `= this.file.name`

# Constants Don't Matter

Big-O notation only describes the _theoretical growth rate_ of algorithms. It doesn't deal with the actual time an algorithm takes to run on a given machine. As such, when doing Big O analysis, we don't let ourselves get bogged down in details.

For example, take a look at the following functions:

```python
def print_names_once(names):
    for name in names:
        print(name)
```

```python
def print_names_twice(names):
    for name in names:
        print(name)
    for name in names:
        print(name)
```

As you would expect, `print_names_once` will take half the time to run as `print_names_twice`. And in the real world of software engineering, cutting speed in half is _awesome_. The funny thing about Big O analysis is that **we don't care**. We're academics™.

Both of the functions above have the same rate of growth, `O(n)`. You might be tempted to say, "`print_names_twice` should be `O(2 * n)`" but you would be missing the whole point of Big O.

In Big O analysis we drop all constants because while they affect the runtime, they don't affect the _change_ in the runtime.

- `O(2 * n)` -> `O(n)`
- `O(10 * n^2)` -> `O(n^2)`