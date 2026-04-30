---
tags: 
aliases: 4acb54dc-b98a-4470-8d0c-374fd4d85c49
date: 2025-06-25
visit-later: 
created: 2025-08-05T21:17
updated: 2025-11-24T21:41
---
# Abstraction vs. Encapsulation Quiz

Academics love to split hairs about definitions... but in practice, we're basically talking about the same thing here.

The terms "abstraction" and "encapsulation" mostly just emphasize different aspects of the same concept:

- Abstraction focuses on exposing essential features while hiding complexity
- Encapsulation focuses on bundling data with methods and restricting direct access to implementation details

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/WOSsjXl-364x400.png)

Creating good abstractions is particularly crucial when you're developing libraries for other developers to use. For example, the built-in [`pow`](https://docs.python.org/3/library/functions.html#pow) function in Python is an abstraction that hides the complexity of calculating [exponents](http://www.mclph.umn.edu/mathrefresh/exponents.html).

`pow` isn't magic. Somewhere, code that does _something like this_ exists and is called when you use `pow`:

```py
def pow(base, exponent):
    result = 1
    for _ in range(exponent):
        result *= base
    return result
```
