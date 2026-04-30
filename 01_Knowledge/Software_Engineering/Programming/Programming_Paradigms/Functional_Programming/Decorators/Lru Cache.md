---
tags:
aliases: 0dc66a5d-05a5-4a5d-b0ff-a83185583010
created: 2025-08-05 21:13:04
modified: 2026-02-17 11:15:48
visit-later: true
parent:
---
# `= this.file.name`
# lru_cache

[`lru_cache` from the `functools` module](https://docs.python.org/3/library/functools.html#functools.lru_cache) is an example of a decorator and an example of memoization.

`lru_cache` memoizes the inputs and outputs of the decorated function in a size-restricted dictionary. It speeds up repeated calls to a slow function with the same inputs. For instance, if the function reads from disk, makes network requests, or requires a lot of computation AND it is used repeatedly with the same inputs.

Here's an example from the Python documentation that perfectly illustrates how and why to use the `lru_cache` decorator:

```py
from functools import lru_cache

@lru_cache()
def factorial_r(x):
    if x == 0:
        return 1
    else:
        return x * factorial_r(x - 1)

factorial_r(10) # no previously cached result, makes 11 recursive calls
# 3628800
factorial_r(5)  # just looks up cached value result
# 120
factorial_r(12) # makes two new recursive calls, the other 11 are cached
# 479001600
```

Since the `factorial` function is recursive and the inputs are sequential numbers, it's called repeatedly with the same inputs. Without the cache, the function would be called 30 times. With `lru_cache`, the function is only called 13 times. While you don't often need to compute factorials, this example ties together how to use a decorator _and_ memoization _and_ recursion.

## Assignment

The creator of Doc2Doc is a huge fan of [palindromes](https://en.wikipedia.org/wiki/Palindrome) for some nerdy reason. Add a feature to check if a word is a palindrome.

1. [ ] Import the `lru_cache` function from the `functools` module and use it to decorate the incomplete `is_palindrome` function.
2. [ ] Complete the `is_palindrome` function. It takes as input a `word` string and returns `True` if the word is a palindrome (such as "racecar"), or `False` otherwise.

Try to use recursion. Check the outer characters first, then move inwards until you reach the base case or find the word is not a palindrome.


```python
from functools import lru_cache

@lru_cache()
def is_palindrome(word):
    if len(word) < 2:
        return True
    first = word[0]
    last = word[-1]
    if first != last:
        return False
    trimmed_word = word[1:-1]
    return is_palindrome(trimmed_word)
```