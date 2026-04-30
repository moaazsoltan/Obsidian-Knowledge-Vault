---
tags:
aliases: 6537f763-756e-47ca-9372-9829f8f14f85
created: 2025-07-31 16:11:03
modified: 2025-07-31 16:11:03
visit-later: true
parent:
---
# `= this.file.name`
# No-Op

A [no-op](https://en.wikipedia.org/wiki/NOP_\(code\)) is an operation that does... nothing.

If a function doesn't return anything, it's probably impure. If it doesn't return anything, the only reason for it to exist is to perform a side effect.

## Example No-Op

This function performs a useless computation because it doesn't return anything or perform a side effect. It's a no-op.

```python
def square(x):
    x * x
```

## Example Side Effect

This function performs a side effect. It changes the value of the `y` variable that is outside of its scope. It's impure.

```python
y = 5
def add_to_y(x):
    global y
    y += x

add_to_y(3)
# y = 8
```

The [`global`](https://docs.python.org/3/reference/simple_stmts.html#global) keyword just tells Python to allow modification of the outer-scoped `y` variable.

## print()

Even the `print()` function (technically) has an impure side effect! It doesn't return anything, but it does print text to the console, which is a form of I/O.

## Assignment

Complete the `remove_emphasis`, `remove_emphasis_from_line`, and `remove_emphasis_from_word` functions.

`remove_emphasis` is the parent function. It takes a full document with any number of lines and removes any amount of `*` characters that are at the start or end of a word. ([Emphasis](https://www.markdownguide.org/basic-syntax/#emphasis) in Markdown)

For example, this:

```
I *love* markdown.
I **really love** markdown.
I ***really really love*** markdown
```

Should become:

```
I love markdown.
I really love markdown.
I really really love markdown
```

Write the helper functions, they will make the `remove_emphasis` function much easier to write:

- The `remove_emphasis_from_word` function should remove emphasis from a single word.
- The `remove_emphasis_from_line` function should split a given line into words and use the function we just created to remove emphasis from each word.

Don't forget to handle newline characters (`\n`) appropriately at the end of lines.

## Tips

For the sake of practice, try it without the `.replace()` string method. I used some of these built-ins:

- [str.split](https://docs.python.org/3/library/stdtypes.html#str.split)
- [str.strip](https://docs.python.org/3/library/stdtypes.html#str.strip)
- [map](https://docs.python.org/3/library/functions.html#map)
- [join](https://docs.python.org/3/library/stdtypes.html#str.join)


```python
def remove_emphasis_from_word(word):
    return word.strip("*")


def remove_emphasis_from_line(line):
    return " ".join(list(map(remove_emphasis_from_word, line.split(" "))))


def remove_emphasis(doc_content):
    return "\n".join(list(map(remove_emphasis_from_line, doc_content.split("\n"))))
```
Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Incredibly Fluffy, can assist... _for a price_.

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

11

def remove_emphasis_from_word(word):

pass

  

  

def remove_emphasis_from_line(line):

pass

  

  

def remove_emphasis(doc_content):

pass

  

Submit

Run

Solution