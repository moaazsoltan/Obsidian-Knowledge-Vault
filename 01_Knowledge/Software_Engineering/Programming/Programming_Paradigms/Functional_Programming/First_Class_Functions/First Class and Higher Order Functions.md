---
tags:
  - functional_programming
  - python
aliases: 0303d3bc-c64a-424d-8f87-4bf05d59d76d
created: 2025-07-27 22:41:18
modified: 2026-02-17 11:15:28
visit-later: true
parent:
---
# `= this.file.name`
# First Class and Higher Order Functions

A programming language "supports first-class functions" when functions are treated like any other variable. That means functions can be passed as arguments to other functions, can be returned by other functions, and can be assigned to variables.

- **First-class function:** A function that is treated like any other value
- **Higher-order function:** A function that accepts another function as an argument or returns a function

Python supports first-class and higher-order functions.

## First-Class Example

```py
def square(x):
    return x * x

# Assign function to a variable
f = square

print(f(5))
# 25
```
## Higher-Order Example

```py
def square(x):
    return x * x

def my_map(func, arg_list):
    result = []
    for i in arg_list:
        result.append(func(i))
    return result

squares = my_map(square, [1, 2, 3, 4, 5])
print(squares)
# [1, 4, 9, 16, 25]
```

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Gormless Glutton, can assist... _for a price_.

What is a function that returns another function?

Pure

Higher order function

First class function

Based