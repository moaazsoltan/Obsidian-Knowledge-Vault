---
tags:
  - programming
  - nomenclature
aliases: b502d7b0-9691-4fb2-b937-fe915d2e3c7e
date: 2025-06-25
visit-later: 
created: 2025-08-05T21:17
updated: 2025-11-24T21:41
---
# Parameters vs. Arguments

Parameters are the names used for inputs when _defining_ a function. Arguments are the values of the inputs supplied when a function is _called_.

To reiterate, **arguments are the actual values** that go into the function, such as `42.0`, `"the dark knight"`, or `True`. **Parameters are the names** we use in the function definition to refer to those values, which at the time of writing the function, can be whatever we like.

That said, this is all semantics, and frankly developers are really lazy with these definitions. You'll often hear the words "arguments" and "parameters" used interchangeably.

```py
# a and b are parameters
def add(a, b):
    return a + b

# 5 and 6 are arguments
sum = add(5, 6)
```