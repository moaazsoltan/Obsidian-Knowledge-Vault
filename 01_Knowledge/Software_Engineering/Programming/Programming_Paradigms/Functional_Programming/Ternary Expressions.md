---
tags:
  - functional_programming
aliases: 67c5cdfe-3675-476a-b7e1-11f5928b806c
created: 2025-11-24 11:50:44
modified: 2025-11-25 01:01:54
visit-later: true
parent:
uid: d4309f2c-a64c-4d4e-84ce-5db3026b18f7
updated: 2025-11-25T01:01
---
# Ternary Expressions

[Ternaries](https://book.pythontips.com/en/latest/ternary_operators.html) are a great way to reduce a series of statements, like an `if`/`else` block, to a single expression.

When you first learned how to use conditional logic in Python, it probably looked like this:

```python
result = 0
if number % 2 == 0:
    result = number / 2
else:
    result = (number * 3) + 1
```

This code sets `result` to a dummy value like `0` (`None` would also work), then overwrites it with its "real" value based on the condition.

A ternary lets us do all that in one expression:

```python
result = number / 2 if number % 2 == 0 else (number * 3) + 1
```

Note that we also avoided mutating the `result` variable. Ternary expressions are good for maintaining immutability.

The syntax for a ternary in Python is:

```python
value_a if condition else value_b
```

This qualifies as an _expression_ because it's a single statement that _evaluates to a value_ – one of two values, depending on the condition.

## When to Use Ternaries

Ternary expressions are cool, but _don't overdo it_. If you're dealing with complex conditional logic, it's often easier to work with full `if`/`else` blocks than to try to nest ternaries inside each other.

```python
msg = (
    "Access granted"
    if (
        user.is_authenticated
        and (user.role == "admin" or (user.role == "editor" and not user.suspended))
    )
    else ("Access limited" if user.is_authenticated else "Access denied")
)
```

## Assignment

Our Doc2Doc utility is designed to accept input documents in a variety of formats. It chooses the appropriate parser for a document based on the extension of the file name. Currently, only Markdown and plain-text parsers are supported.

**Fix the `choose_parser` function.** The logic is correct, but we want to simplify the conditional block to a one-line ternary expression.
