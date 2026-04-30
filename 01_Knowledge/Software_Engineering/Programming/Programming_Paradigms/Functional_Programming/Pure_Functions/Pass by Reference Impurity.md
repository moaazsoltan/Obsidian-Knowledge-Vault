---
tags:
aliases: 45f1eae0-6a2a-433b-8046-93299eed7e8c
created: 2025-07-31 13:40:04
modified: 2026-02-17 11:15:33
visit-later: true
parent:
---
# `= this.file.name`
# Pass by Reference Impurity

Because certain types in Python are passed by reference, we can mutate values that we didn't intend to. This is a form of function impurity.

Remember, a pure function should have _no side effects_. It shouldn't modify anything outside of its scope, _including its inputs_. It should return new copies of inputs instead of changing them.

## Pure Function

```python
def remove_format(default_formats, old_format):
    new_formats = default_formats.copy()
    new_formats[old_format] = False
    return new_formats
```
## Impure Function

```python
def remove_format(default_formats, old_format):
    default_formats[old_format] = False
    return default_formats
```

## Why Do We Care?

One of the biggest differences between good and great developers is how often they incorporate pure functions into their code. Pure functions are easier to read, easier to reason about, easier to test, and easier to combine. Even if you're working in an imperative language like Python, you can (and should) write pure functions whenever reasonable.

There's nothing worse than trying to debug a program where the order of function calls needs to be _juuuuust right_ because they all read and modify the same global variable.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Coffee Connoisseur, can assist... _for a price_.

A pure function can...

Mutate its local variables

Mutate its inputs

Mutate global variables

Call functions that mutate global variables