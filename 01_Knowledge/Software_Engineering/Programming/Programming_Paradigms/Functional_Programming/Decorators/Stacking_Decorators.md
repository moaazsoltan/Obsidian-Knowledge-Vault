---
tags:
aliases: 5726ae02-9f2c-45a4-a1f7-055479313673
created: 2025-08-19 15:00:50
modified: 2025-08-19 15:00:50
visit-later: true
parent:
---
# `= this.file.name`
# Decorators Practice

You can stack decorators, and you can use currying with decorators.

```python
def to_uppercase(func):
    def wrapper(document):
        return func(document.upper())

    return wrapper

def get_truncate(length):
    def truncate(func):
        def wrapper(document):
            return func(document[:length])

        return wrapper

    return truncate

@to_uppercase
@get_truncate(9) # currying
def print_input(input):
    print(input)

print_input("Keep Calm and Carry On")
# prints: "KEEP CALM"
```

Observe that `to_uppercase` wrapped `get_truncate(9)`, and `get_truncate(9)` returned `truncate` which wrapped `print_input`, then `print_input` printed "KEEP CALM" from "Keep Calm and Carry On".

## Assignment

Doc2Doc needs a feature that can take care of encoding characters as [escape sequences](https://www.w3.org/MarkUp/html-spec/html-spec_9.html#SEC9.7.1) in HTML documents.

You might not know anything about HTML. _That's fine_. This assignment isn't about HTML directly.

Just understand that it's a markup language like Markdown. Certain characters are interpreted as part of HTML syntax. In order to show these characters without interpreting them, they must be escaped, e.g., replace `"<"` with `"&lt;"`.

Complete the `replacer` function.

1. [ ] It takes as input two strings, `old` and `new`, and returns a function, `replace`.
2. [ ] `replace` takes an input function, `decorated_func`, and returns a `wrapper` function.
3. [ ] `wrapper` takes as input a string `text`. It uses `.replace()` string method to replace instances of `old` with `new` in the `text`. Then it returns the result of passing the modified `text` to the `decorated_func`.
4. [ ] Use a series of the `replacer` function to decorate `tag_pre`. Pass the following pairs of strings to these decorators to encode the escape sequences:
    1. [ ] Replace `"&"` with `"&amp;"`
    2. [ ] Replace `"<"` with `"&lt;"`
    3. [ ] Replace `">"` with `"&gt;"`
    4. [ ] Replace `'"'` with `"&quot;"`
    5. [ ] Replace `"'"` with `"&#x27;"`

```python
def replacer(old, new):
    def replace(decorated_func):
        def wrapper(text):
            modified_text = text.replace(old, new)
            return decorated_func(modified_text) 
        return wrapper
    return replace

@replacer("&", "&amp;")
@replacer("<", "&lt;")
@replacer(">", "&gt;")
@replacer('"', "&quot;")
@replacer("'","&#x27;")
def tag_pre(text):
    return f"<pre>{text}</pre>"
```