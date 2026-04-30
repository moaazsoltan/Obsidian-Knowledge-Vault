---
tags:
aliases: 629dd1b0-9d24-4f53-884a-25faac0024fc
created: 2025-07-30 22:03:30
modified: 2026-02-17 11:15:45
visit-later: true
parent:
---
# `= this.file.name`
# Pure Functions

If you take nothing else away from this course, _please_ take this: **[Pure functions](https://en.wikipedia.org/wiki/Pure_function) are fantastic.** They have two properties:

- They _always_ return the same value given the same arguments.
- Running them causes no side effects

In short: **pure functions don't do anything with anything that exists outside of their scope.**

## Example of a Pure Function

```python
def find_max(nums):
    max_val = float("-inf")
    for num in nums:
        if max_val < num:
            max_val = num
    return max_val
```
## Example of an Impure Function

```python
# instead of returning a value
# this function modifies a global variable
global_max = float("-inf")

def find_max(nums):
    global global_max
    for num in nums:
        if global_max < num:
            global_max = num
```

## Assignment

There's a bug in the `convert_file_format` function! Right now, it relies on data outside its own scope. These global values can be changed by other parts of the code, so they are not guaranteed to be the same every time `convert_file_format` is called.

Fix the bug by making `convert_file_format` a pure function. It should only depend on data that is scoped inside of the function.

Boots

Spellbook

Community

Next tab: ctrl+g

Prev tab: ctrl+shift+g

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Lover of Salmon, can assist... _for a price_.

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

15

16

17

18

19

20

valid_extensions = ["docx", "pdf", "txt", "pptx", "ppt", "md"]

valid_conversions = {

"docx": ["pdf", "txt", "md"],

"pdf": ["docx", "txt", "md"],

"txt": ["docx", "pdf", "md"],

"pptx": ["ppt", "pdf"],

"ppt": ["pptx", "pdf"],

"md": ["docx", "pdf", "txt"],

}

  

  

def convert_file_format(filename, target_format):

current_format = filename.split(".")[-1]

if (

current_format in valid_extensions

and target_format in valid_conversions[current_format]

):

return filename.replace(current_format, target_format)

return None

  

Submit

Run

Solution