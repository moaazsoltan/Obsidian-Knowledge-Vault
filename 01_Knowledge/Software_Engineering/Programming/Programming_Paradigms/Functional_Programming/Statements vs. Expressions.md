---
tags:
aliases: bca4cd5e-1e6f-42d6-be8b-cadaac411057
created: 2025-11-24 11:49:02
modified: 2026-02-17 11:15:56
visit-later: true
parent:
uid: afda364c-a94d-40a4-b422-457347137e22
updated: 2025-11-25T01:02
---
# Statements vs. Expressions

Studying functional programming is really about returning to the most basic aspects of programming and looking at them in a new way. [Statements](https://en.wikipedia.org/wiki/Statement_\(computer_science\)) and [expressions](https://en.wikipedia.org/wiki/Expression_\(computer_science\)) are a great example of that.

## Statements

"Statements" are _actions to be carried out_. For example:

- "Set `n` to `7`"
- "Define a function named `greet`"
- "If `x > 10`, `print` a greeting to Alice"

In Python, such statements look like this:

```py
n = 7  # Variable assignment statement

def greet(name):  # Function definition statement
    return f"Hello, {name}!"

if x > 10:  # `if` statement
    print(greet("Alice"))

for i in range(n):  # `for` loop statement
    print(i)
```

**Every complete instruction is a statement.**

## Expressions

_Expressions_ are a _subset_ of statements that _produce values_. _Evaluating an expression_ results in a _value_ that can be used in whatever way is needed. It can be assigned to a variable, returned from a function, etc.

```py
result = 2 + 2  # Arithmetic expression
length = len("hello")  # Function call expression
total_cost = len(items) * cost  # Multiple expressions combined into one
```

One thing that may surprise you is that, in most languages (including Python), _every function call is an expression_. When you call a function, it returns a value – whether or not you realize it or do anything with that value. Even if a Python function doesn't have a `return` statement, it still implicitly returns `None`. You can test this by assigning a `print` call to a variable:

```py
x = print("hello")  # hello
print(x)            # None
```

Sure enough: `print` – the first function that we all learn – technically returns a value.

## Expressions Over Statements

Because expressions always produce values, they're _reusable_ and _declarative_. You can compose expressions and nest them within each other – but you can't always do that with other kinds of statements. **Functional programming encourages the use of expressions over statements where possible.** because expressions tend to minimize side effects, and make the code easier to reason about. For example, a function that returns a sum is an expression:

```py
total = sum([1, 2, 3, 4])
```

We can get the same result with a loop, but that involves a series of statements:

```python
total = 0
for n in [1, 2, 3, 4]:
    total += n
```

Again, it's simple to combine expressions:

```python
print(sum([1, 2, 3, 4]) * 2)  # 20
```

But we can't really do the same thing with our series of statements:

```python
# This doesn't work!
print((
total = 0
for n in [1, 2, 3, 4]:
    total += n
) * 4)
```

Expressions tend to be _concise_ and _logically pure_. Some languages that are designed for functional programming, such as Haskell, actually treat _everything_ as an expression. In these languages, even control flow constructs like `if` and `case` are expressions that return values.
