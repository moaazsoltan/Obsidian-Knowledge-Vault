---
tags:
aliases: 6b847d2d-c933-4db9-af66-5c03cd52b0df
created: 2025-08-03 01:22:44
modified: 2025-08-03 01:22:44
visit-later: true
parent:
---
# `= this.file.name`
# Currying

Function [currying](https://en.wikipedia.org/wiki/Currying) is a specific _kind_ of function transformation where we translate a single function that accepts multiple arguments into _multiple_ functions that each accept a _single_ argument.

This is a "normal" 3-argument function:

```py
box_volume(3, 4, 5)
```

This is a "curried" _series of functions_ that does the same thing:

```py
box_volume(3)(4)(5)
```

Here's another example that includes the implementations:

```py
def sum(a, b):
  return a + b

print(sum(1, 2))
# prints 3
```

And the same thing curried:

```py
def sum(a):
  def inner_sum(b):
    return a + b
  return inner_sum

print(sum(1)(2))
# prints 3
```

The `sum` function only takes a _single_ input, `a`. It returns a _new_ function that takes a single input, `b`. This new function when called with a value for `b` will return the sum of `a` and `b`. _We'll talk later about why this is useful._

## Assignment

In Doc2Doc, for some types of text files, we need to transform the font size of the text when rendering it onscreen.

Fix the `converted_font_size` function. We are using a 3rd party code library that expects our function to be a curried series of functions that each take a single argument.

- `converted_font_size` should just take a single argument, `font_size` and return a function that takes a single argument, `doc_type`. That function should return the `font_size` multiplied by the appropriate value for the given `doc_type`.

## Tip

You can always `Reset` the code to see the proper `font_size` multipliers if you accidentally change them.

# Why Curry?

It's fairly obvious that:

```python
def sum(a, b):
  return a + b
```

is simpler than:

```python
def sum(a):
  def inner_sum(b):
    return a + b
  return inner_sum
```

So why would we _ever_ want to do the more complicated thing? Well, currying is often used to **change a function's signature** to make it conform to a specific shape. For example:

```python
def colorize(converter, doc):
  # ...
  converter(doc)
  # ...
```

The `colorize` function accepts a function called `converter` as input, and at some point during its execution, it calls `converter` with a single argument. That means that it expects `converter` to accept exactly one argument. So, if I have a conversion function like this:

```python
def markdown_to_html(doc, asterisk_style):
  # ...
```

I can't pass `markdown_to_html` to `colorize` because `markdown_to_html` wants _two_ arguments. To solve this problem, I can curry `markdown_to_html` into a function that takes a single argument:

```python
def markdown_to_html(asterisk_style):
  def asterisk_md_to_html(doc):
    # do stuff with doc and asterisk_style...

  return asterisk_md_to_html

markdown_to_html_italic = markdown_to_html('italic')
colorize(markdown_to_html_italic, doc)
```

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Bear with a Back-End, can assist... _for a price_.

- main.py

- main_test.py

Selection deleted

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

def converted_font_size(font_size):

def sub_function(doc_type):

if doc_type == "txt":

return font_size

if doc_type == "md":

return font_size * 2

if doc_type == "docx":

return font_size * 3

raise ValueError("invalid doc type")

return sub_function

  

Submit

Run

Solution

--------------------------------- Inputs: * font_size: 12 * doc_type: txt Expecting: 12 Actual: 12 Pass --------------------------------- Inputs: * font_size: 16 * doc_type: md Expecting: 32 Actual: 32 Pass ============= PASS ============== 2 passed, 0 failed, 3 skipped