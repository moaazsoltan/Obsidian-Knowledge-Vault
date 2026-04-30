---
tags:
  - python
  - functional_programming
aliases: fd86e9a9-9d50-4588-aab8-9e12dd3927e9
created: 2025-07-28 23:24:22
modified: 2026-02-17 11:15:58
visit-later: true
parent:
---
# `= this.file.name`
# Map

"Map", "filter", and "reduce" are three commonly used [higher-order functions](https://en.wikipedia.org/wiki/Higher-order_function) in functional programming.

In Python, the built-in [map](https://docs.python.org/3/library/functions.html#map) function takes a function and an [iterable](https://docs.python.org/3/glossary.html#term-iterable) (in this case a list) as inputs. It returns an iterator that applies the function to every item, yielding the results.

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/J5hKgxZ-885x300.png)

With `map`, we can operate on lists without using loops and nasty stateful variables. For example, given this code:

```python
def square(x):
    return x * x

nums = [1, 2, 3, 4, 5]
squared_nums = []
for num in nums:
    num_squared = square(num)
    squared_nums.append(num_squared)

print(squared_nums)
# [1, 4, 9, 16, 25]
```

We could use `map` instead, like this:

```python
def square(x):
    return x * x

nums = [1, 2, 3, 4, 5]
squared_nums = map(square, nums)

print(list(squared_nums))
# [1, 4, 9, 16, 25]
```

`map()` returns a "map object", so the [`list()` type constructor](https://docs.python.org/3/library/stdtypes.html#list) is needed to convert it back into a standard list.

## Assignment

[Markdown](https://www.markdownguide.org/cheat-sheet/) supports two different styles of bullet points, `-` and `*`. We prefer `*`, so, we need a function to convert any `-` bullet points to `*` bullet points.

Complete the `change_bullet_style` function. It takes a document (a string) as input, and returns a single string as output. The returned string should have any lines that start with a `-` character replaced with a `*` character.

For example, this:

```
- This is a bullet
- This is a bullet
```

Becomes:

```
* This is a bullet
* This is a bullet
```

Use the built-in [map](https://docs.python.org/3/library/functions.html#map) function to apply the provided `convert_line` function to each line of the input string. Use [.split()](https://docs.python.org/3/library/stdtypes.html#str.split) and [.join()](https://docs.python.org/3/library/stdtypes.html#str.join) to split the document into a list of lines, and then join the lines back together. This should preserve the original line breaks. Don't use the `.replace()` string method.

Examples of split and join:

```python
# my_document is a string with newlines
lines_list = my_document.split("\n")

rejoined_doc = "\n".join(lines_list)
```


```python
def change_bullet_style(document):
    return "\n".join(list(map(convert_line, document.split("\n"))))

```
Boots

Spellbook

Community

Next tab: ctrl+g

Prev tab: ctrl+shift+g

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Fearless Friday Deployer, can assist... _for a price_.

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

12

13

14

def change_bullet_style(document):

pass

  

  

# Don't edit below this line

  

  

def convert_line(line):

old_bullet = "-"

new_bullet = "*"

if len(line) > 0 and line[0] == old_bullet:

return new_bullet + line[1:]

return line

  

Submit

Run

Solution