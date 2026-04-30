---
tags:
aliases: d9100744-b312-480a-adff-e996bd7abd40
created: 2025-07-29 02:46:51
modified: 2026-02-17 11:15:59
visit-later: true
parent:
---
# `= this.file.name`
# Reduce

The built-in [functools.reduce()](https://docs.python.org/3/library/functools.html#functools.reduce) function takes a function and a list of values, and applies the function to each value in the list, _accumulating a single result_ as it goes.

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/YU2hRLU-733x628.png)

```python
# import functools from the standard library
import functools

def add(sum_so_far, x):
    print(f"sum_so_far: {sum_so_far}, x: {x}")
    return sum_so_far + x

numbers = [1, 2, 3, 4]
sum = functools.reduce(add, numbers)
# sum_so_far: 1, x: 2
# sum_so_far: 3, x: 3
# sum_so_far: 6, x: 4
# 10 doesn't print, it's just the final result
print(sum)
# 10
```

Notice that we are passing the function `add` without the `()`.

It means that `reduce` will take care of the execution and pass the parameters for you.

Think of passing `add` like handing someone a recipe (the instructions), instead  
of the finished dish (the result of the execution).

## Assignment

Complete the `join` and the `join_first_sentences` functions.

1. [ ] Complete the `join` function. It's a helper function we'll use in `join_first_sentences`.
    1. [ ] It takes two inputs:
        1. A `doc_so_far` accumulator string - similar to the `sum_so_far` variable in the example above.
        2. A `sentence` string - this is the next string we want to add to the accumulator.
    2. [ ] Returns the result of concatenating the "doc" and "sentence" strings together, with a period and a space in between. For example:

```py
doc = "This is the first sentence"
sentence = "This is the second sentence"
print(join(doc, sentence))
# This is the first sentence. This is the second sentence
```

2. [ ] Complete the `join_first_sentences` function.
    1. [ ] It accepts two arguments:
        1. A list of sentence strings
        2. An integer `n`
    2. [ ] Only use the first `n` sentences from the list. If `n` is zero, just return an empty string.
    3. [ ] Use [functools.reduce()](https://docs.python.org/3/library/functools.html#functools.reduce) with your `join` function to combine the sliced sentences into a single string, adding a final period without a trailing space.

Use [list slicing](https://docs.python.org/3/library/stdtypes.html#common-sequence-operations) to get the first `n` sentences.

Here's an example of the expected behavior:

```py
joined = join_first_sentences(
    ["This is the first sentence", "This is the second sentence", "This is the third sentence"],
    2
)
print(joined)
# This is the first sentence. This is the second sentence.
```


```python
import functools


def join(doc_so_far, sentence):
    return doc_so_far + ". " + sentence


def join_first_sentences(sentences, n):
    if n == 0:
        return ""
    return functools.reduce(join, sentences[:n])+ "."

```
Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Master of Mondays, can assist... _for a price_.

- main.py

- main_test.py

1

2

3

4

5

6

7

8

9

10

import functools

  

  

def join(doc_so_far, sentence):

pass

  

  

def join_first_sentences(sentences, n):

pass

  

Submit

Run

Solution