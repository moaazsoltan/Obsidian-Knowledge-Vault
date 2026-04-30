---
tags:
aliases: f6ca03b6-03c2-406f-ab14-d8e7b42afac2
created: 2025-08-03 00:33:19
modified: 2026-02-17 11:16:06
visit-later: true
parent:
---
# `= this.file.name`
# Closures

A [closure](https://en.wikipedia.org/wiki/Closure_\(computer_programming\)) is a function that references variables from outside its own function body. The function definition _and its environment_ are bundled together into a single entity.

Put simply, a closure is just a function that **keeps track of some values** from the place where it was _defined_, no matter where it is executed later on.

## Example

The `concatter()` function returns a function called `doc_builder` (yay higher-order functions!) that has a reference to an _enclosed_ `doc` value.

```python
def concatter():
	doc = ""
	def doc_builder(word):
		# "nonlocal" tells Python to use the 'doc'
		# variable from the enclosing scope
		nonlocal doc
		doc += word + " "
		return doc
	return doc_builder

# save the returned 'doc_builder' function
# to the new function 'harry_potter_aggregator'
harry_potter_aggregator = concatter()
harry_potter_aggregator("Mr.")
harry_potter_aggregator("and")
harry_potter_aggregator("Mrs.")
harry_potter_aggregator("Dursley")
harry_potter_aggregator("of")
harry_potter_aggregator("number")
harry_potter_aggregator("four,")
harry_potter_aggregator("Privet")

print(harry_potter_aggregator("Drive"))
# Mr. and Mrs. Dursley of number four, Privet Drive
```

When `concatter()` is called, it creates a new "stateful" function that _remembers_ the value of its internal `doc` variable. Each successive call to `harry_potter_aggregator` appends to that same `doc`.

## nonlocal

Python has a keyword called [nonlocal](https://docs.python.org/3/reference/simple_stmts.html#nonlocal) that's required to modify a variable from an enclosing scope. Most programming languages don't require this keyword, but Python does.

## Assignment

Doc2Doc keeps track of how many words are in a collection of documents.

1. [ ] Complete the `word_count_aggregator` function.
    1. [ ] It should return a function that calculates the number of words in its input (`doc`, a string).
    2. [ ] It should then add that number to an _enclosed_ `count` value and return the new `count`.

In other words, it keeps a running total of the `count` variable within a closure.

## Tip

I used [.split()](https://docs.python.org/3/library/stdtypes.html#str.split) to count the number of words in the `doc` string.


```python
def word_count_aggregator():
    count = 0
    def counting_function(doc):
        nonlocal count
        count += len(doc.split(" "))
        return count
    return counting_function
```

## Closure Review

The whole point of a closure is that it's _stateful_. It's a function that "remembers" the values from the enclosing scope even after the enclosing scope has finished executing.

It's as if you're saving the state of a function at a particular point in time, and then you can use and update that state later on.

```python
def concatter():
	doc = ""
	def inner_func(word):
		# "nonlocal" tells Python to use the doc
		# variable from the enclosing scope
		nonlocal doc
		doc += word + " "
		return doc
	return inner_func

harry_potter_aggregator = concatter()
harry_potter_aggregator("Mr.")
harry_potter_aggregator("and")
harry_potter_aggregator("Mrs.")
harry_potter_aggregator("Dursley")
harry_potter_aggregator("of")
harry_potter_aggregator("number")
harry_potter_aggregator("four,")
harry_potter_aggregator("Privet")

print(harry_potter_aggregator("Drive"))
# Mr. and Mrs. Dursley of number four, Privet Drive
```

That means that in many cases, closures are _not_ pure functions. They can mutate state outside of their scope and have side effects.


## Closure Practice

Remember, a [closure](https://en.wikipedia.org/wiki/Closure_\(computer_programming\)) is a function that retains the state of its environment. That makes it useful for tracking data as it changes over time, but it can come at the cost of understandability.

When not to use the `nonlocal` keyword: when the variable is mutable (such as a list, dictionary or set), and you are modifying its contents rather than reassigning the variable. You only need the `nonlocal` keyword if you are reassigning a variable instead of modifying its contents (which you must do to change immutable values such as strings and integers).

Let's try a closure without the `nonlocal` keyword.

## Assignment

Complete the `new_collection` function. It takes as input:

- `initial_docs`: a list of strings.

It returns a function that:

1. [ ] Accepts a string
2. [ ] _Closes over_ a **copy** of `initial_docs`.
3. [ ] Appends the input to the closed-over list
4. [ ] Returns the updated list.

**Do not** modify the original `initial_docs` list!

## Example Usage

```py
my_collection = new_collection(["doc1", "doc2", "doc3"])
print(my_collection("doc4"))
# ['doc1', 'doc2', 'doc3', 'doc4']
print(my_collection("doc5"))
# ['doc1', 'doc2', 'doc3', 'doc4', 'doc5']
```


```python
def new_collection(initial_docs):
    new_list = initial_docs.copy()
    def sub_function(input):
        new_list.append(input)
        return new_list
    return sub_function
```

## Closure Practice

Doc2Doc should be able to add CSS styling to an HTML file. CSS uses selectors to identify the HTML element to add the style property. Essentially, styles are a chain of keys and values.

Complete the `css_styles` function. It accepts a nested dictionary as input, `initial_styles`, and returns a function, `add_style`.

1. [ ] Copies `initial_styles` to avoid modifying the original dictionary.

Because we're dealing with nested dictionaries here, the `.copy()` method will produce a _shallow copy_: the outer dict is a new object, but mutating inner dicts will still affect the original one. So, you should use [`copy.deepcopy()`](https://docs.python.org/3/library/copy.html) instead.

2. [ ] Returns an `add_style` function that:
    1. [ ] Takes three string arguments: `selector`, `property`, and `value`. `selector` is a key in the `initial_styles` dictionary and its value should be a dictionary.
    2. [ ] Checks if the `selector` exists in the dictionary. If not, creates a new dictionary for the `selector` value.
    3. [ ] Then adds or updates the `property` with the given `value` for the selector.
    4. [ ] Returns the updated dictionary.


```python
import copy

def css_styles(initial_styles):
    initial_styles_copy = copy.deepcopy(initial_styles)
    
    def add_styles(selector, property, value):
        if selector in initial_styles_copy:
            initial_styles_copy[selector][property] = value
        else:
            initial_styles_copy[selector] = {property:value}
        return initial_styles_copy
    return add_styleshttps://www.boot.dev/lessons/81b765a8-59dd-4728-96a0-b647f6bbddf1
    
```
For example:

```py
initial_styles = {
    "body": {
        "background-color": "white",
        "color": "black"
    },
    "h1": {
        "font-size": "16px",
        "padding": "10px"
    }
}

add_style = css_styles(initial_styles)

new_styles = add_style("p", "color", "grey")
# {
#    "body": {
#        "background-color": "white",
#        "color": "black"
#    },
#    "h1": {
#        "font-size": "16px",
#        "padding": "10px"
#    },
#    "p": {
#        "color": "grey",
#    }
# }
```

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Incredibly Fluffy, can assist _without penalty_!

- main.py

- main_test.py

1

2

3

4

5

6

7

def new_collection(initial_docs):

new_list = initial_docs.copy()

def sub_function(input):

new_list.append(input)

return new_list

return sub_function

  

d

Submit

Run

Solution

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Fearless Friday Deployer, can assist... _for a price_.

- main.py

- main_test.py

1

2

3

def word_count_aggregator():

pass

  

Submit

Run

Solution