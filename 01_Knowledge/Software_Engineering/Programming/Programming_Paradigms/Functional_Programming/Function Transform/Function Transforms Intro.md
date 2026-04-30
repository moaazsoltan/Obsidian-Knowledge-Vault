---
tags:
aliases: c9bb0e34-a2e0-4b06-989f-531b171ab9e5
created: 2025-08-02 00:26:33
modified: 2026-02-17 11:16:04
visit-later: true
parent:
---
# `= this.file.name`
# Function Transformations

"Function transformation" is just a more concise way to describe a specific type of [higher order function](https://en.wikipedia.org/wiki/Higher-order_function). It's when a function takes a function (or functions) as input and returns a _new_ function. Let's look at an example:

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/qnibqWE-1280x448.png)

```python
def multiply(x, y):
    return x * y

def add(x, y):
    return x + y

# self_math is a higher order function
# input: a function that takes two arguments and returns a value
# output: a new function that takes one argument and returns a value
def self_math(math_func):
    def inner_func(x):
        return math_func(x, x)
    return inner_func

square_func = self_math(multiply)
double_func = self_math(add)

print(square_func(5))
# prints 25

print(double_func(5))
# prints 10
```

The `self_math` function takes a function that operates on two _different_ parameters (e.g. `multiply` or `add`) and returns a new function that operates on _one_ parameter _twice_ (e.g. `square` or `double`).

## Assignment

Doc2Doc needs a good logging system so that users and developers alike can see what's going on under the hood. **Complete the `get_logger` function.**

It takes a `formatter` function as a parameter and returns _a new function_. Steps:

1. [ ] Define a new function, `logger`, inside `get_logger` (see `self_math` above as an example). It accepts two strings. You can just name them `first` and `second` if you like.
2. [ ] The `logger` function should _not_ return anything. It should simply `print` the result of calling the given `formatter` function with the `first` and `second` strings as arguments.
3. [ ] Return the new `logger` function for the test suite to use.

## Tip

The `colon_delimit` and `dash_delimit` functions are "formatters" that will be passed into our `get_logger` function by the tests. You don't need to touch them, but it's important to understand that when you call `formatter()` in the `get_logger` function, you're calling one of these functions.


## Transformations Review

Example of a function transformation:

```python
def multiply(x, y):
    return x * y

def add(x, y):
    return x + y

def self_math(math_func):
    # inner_func is defined inside self_math.
    # It can only be referenced directly
    # inside self_math's scope. However, it is then
    # returned and can be captured into a new variable
    # like square_func or double_func, and called that way
    def inner_func(x):
        return math_func(x, x)
    return inner_func

square_func = self_math(multiply)
double_func = self_math(add)

print(square_func(5))
# 25

print(double_func(5))
# 10
```


## More Transformations

Here's some example code for you to reference as you work through the assignment:

```py
def multiply(x, y):
    return x * y

def add(x, y):
    return x + y

def self_math(math_func):
    def inner_func(x):
        return math_func(x, x)
    return inner_func

square_func = self_math(multiply)
double_func = self_math(add)

print(square_func(5))
# prints 25

print(double_func(5))
# prints 10
```

## Assignment

Complete the `doc_format_checker_and_converter` function.

It takes a `conversion_function` and a list of `valid_formats` as parameters. It should return a _new_ function that takes two parameters of its own:

- `filename`: The name of the file to be converted
- `content`: The content (body text) of the file to be converted

1. [ ] If the file extension of the `filename` is in the `valid_formats` list, then it should return the result of calling the `conversion_function` on the `content`.
2. [ ] Otherwise, it should [raise](https://docs.python.org/3/tutorial/errors.html#raising-exceptions) a [ValueError](https://docs.python.org/3/library/exceptions.html#ValueError) with the message `invalid file format`.

## Tip

I used the [.split()](https://docs.python.org/3/library/stdtypes.html#str.split) method on the `filename` to get the file extension. You can use the `in` keyword to check if a value is in a list.

The `capitalize_content` and `reverse_content` are "conversion functions" that will be passed into our `doc_format_checker_and_converter` function by the tests.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Undercaffeinated and Overfed, can assist... _for a price_.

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

def doc_format_checker_and_converter(conversion_function, valid_formats):

pass

  

  

# Don't edit below this line

  

  

def capitalize_content(content):

return content.upper()

  

  

def reverse_content(content):

return content[::-1]

  

Submit

Run

Solution