---
tags:
aliases: f90b14db-1dbd-4731-9e0d-41d4be8b4fab
created: 2025-08-04 01:22:00
modified: 2025-08-04 01:22:00
visit-later: true
parent:
---
# `= this.file.name`

# Args and Kwargs

In Python, [`*args` and `**kwargs`](https://book.pythontips.com/en/latest/args_and_kwargs.html) allow a function to accept and deal with a _variable_ number of arguments.

- `*args` collects positional arguments into a _tuple_
- `**kwargs` collects keyword (named) arguments into a _dictionary_

```py
def print_arguments(*args, **kwargs):
    print(f"Positional arguments: {args}")
    print(f"Keyword arguments: {kwargs}")

print_arguments("hello", "world", a=1, b=2)
# Positional arguments: ('hello', 'world')
# Keyword arguments: {'a': 1, 'b': 2}
```

## Positional Arguments

Positional arguments are the ones you're already familiar with, where the order of the arguments matters. Like this:

```py
def sub(a, b):
    return a - b

# a=3, b=2
res = sub(3, 2)
# res = 1
```
## Keyword Arguments

[Keyword arguments](https://docs.python.org/3/tutorial/controlflow.html#keyword-arguments) are passed in by name. _Order does not matter_. Like this:

```py
def sub(a, b):
    return a - b

res = sub(b=3, a=2)
# res = -1
res = sub(a=3, b=2)
# res = 1
```
## A Note on Ordering

Any positional arguments _must come before_ keyword arguments. This will _not_ work:

```py
sub(b=3, 2)
```

## Assignment

At Doc2Doc, we need better internal debugging tools. **Complete the `args_logger` function.** It takes a variable number of positional and keyword arguments and prints them to the console.

1. [ ] Print each positional argument _sequentially_ using numbers and periods as the prefixes, starting with `1.` . For example:

```py
args_logger("what's", "up", "doc")
```

prints to the console:

```
1. what's
2. up
3. doc
```

2. [ ] Print each keyword argument _alphabetically by key_ using asterisks (`*`) as the prefix with a colon (`:`) in between. For example:

```py
args_logger("hi", "there", age=17, date="July 4 1776")
```

prints to the console:

```
1. hi
2. there
* age: 17
* date: July 4 1776
```

_Use the [`sorted()`](https://docs.python.org/3/library/functions.html#sorted) function to get the order right._

## Tips

- Don't feel guilty about using loops.
- `kwargs` is a dictionary, not a list. My recommendation is to use the [`.items()`](https://docs.python.org/3/library/stdtypes.html#dict.items) method to get its key-value pairs as a list of tuples, then sort that list before printing.


```py
def args_logger(*args, **kwargs):
    # print position arguments
    for order, arg in enumerate(args, 1):
        print(f"{order}. {arg}")
        
    # print keyword arguments
    ordered_keys = sorted(kwargs.keys())

    for key in ordered_keys:
        print(f"* {key}: {kwargs[key]}")

```
# Args and Kwargs Practice Upacing

Doc2Doc should be extensible to allow for third-party plugins. These plugins will be configurable.

## Assignment

Complete the `configure_plugin_decorator` function. It decorates a `func` that takes keyword arguments `**kwargs`, but the wrapper function it returns takes positional arguments `*args`. The arguments passed to the wrapper will be a series of tuples, each a key/value pair.

1. [ ] Create a wrapper function that takes positional arguments `*args`:
    1. [ ] Within the wrapper function, convert the `args` into a dictionary with the [`dict`](https://docs.python.org/3/library/stdtypes.html#dict) function.
    2. [ ] Return the result of passing this dictionary into `func` as keyword arguments unpacked with the [`**`](https://www.bitecode.dev/i/140708565/unpacking-arguments) operator.
2. [ ] Return the wrapper function.

```py
plugin_config = configure_backups(("path", "~/duplicates"), ("prefix", "duplicate_"), ("extension", ".rtf"))

# plugin_config:
# {
#   "path": "~/duplicates",
#   "prefix": "duplicate_",
#   "extension": ".rtf",
# }
```

```python
def configure_plugin_decorator(func):

    def wrapper(*args):
        config_dict = dict(args)
        return func(**config_dict)
    return wrapper
```

