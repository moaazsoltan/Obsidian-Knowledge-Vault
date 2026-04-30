---
tags:
aliases: 8603e59b-c2c3-45aa-b456-50125002bab3
created: 2025-07-31 13:23:00
modified: 2026-02-17 11:15:30
visit-later: true
parent:
---
# `= this.file.name`
# Pure Function Review

Pure functions have a _lot_ of benefits. Whenever possible, good developers try to use pure functions instead of impure functions. Remember, pure functions:

- Return the same result if given the same arguments. They are [deterministic](https://en.wikipedia.org/wiki/Deterministic_system).
- Do not change the external state of the program. For example, they do not change any variables outside of their scope.
- Do not perform any [I/O operations](https://en.wikipedia.org/wiki/Input/output) (like reading from disk, accessing the internet, or writing to the console).

These properties result in pure functions being easier to test, debug, and think about.

Refer to the following examples and answer the questions.

## Example 1

```py
def multiply_by2(nums):
    products = []
    for num in nums:
        products.append(num*2)
    return products
```
## Example 2

```py
balance = 1000
cars = []

def buy_car(new_car):
    global balance
    cars.append(new_car)
    balance -= 69
```
## Example 3

```py
import random

def roll_die(num_sides):
    return random.randint(1, num_sides)
```

Boots

Spellbook

Community

Next tab: ctrl+g

Prev tab: ctrl+shift+g

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Sleepy Spellcaster, can assist _without penalty_!

Example 1 is...

Pure

Impure

Explain