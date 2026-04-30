---
tags:
  - python
  - Errors
  - Error_handling
aliases: 4ea6bed0-eec7-40a0-9cb4-7a9c7a3dc756
created: 2025-07-09 15:47:36
modified: 2025-07-09 15:47:36
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`
# Raising Your Own Exceptions

Errors are _not_ something to be scared of. Every program that runs in production is expected to manage errors on a constant basis. Our job as developers is to handle the errors gracefully and in a way that aligns with our user's expectations.

## Errors Are NOT Bugs

When something in our own code happens that isn't the "happy path", we should raise our own exceptions. For example, if someone passes some bad inputs to a function we write, we should not be afraid to raise an exception to let them know they did something wrong.

An _error_ or _exception_ is raised when something bad happens, but as long as our code handles it as users expect it to, it's _not_ a bug. A bug is when code behaves in ways our users don't expect it to.

For example, if a player tries to forge a sword out of a metal bar, we might raise an exception if the game doesn't support crafting a sword from that metal type.

bugs are fixed but errors are handled

```py
def craft_sword(metal_bar):
    if metal_bar == "bronze":
        return "bronze sword"
    if metal_bar == "iron":
        return "iron sword"
    if metal_bar == "steel":
        return "steel sword"
    raise Exception("invalid metal bar")
```

However, that's the expected behavior of the game, so it's not a bug. If a player can forge a sword out of gold, that may be considered a bug because that's against the rules of the game.

## Don't Catch Your Own Exceptions

As a rule of thumb, you do not want to catch exceptions you raise within the same function block, for example:

```py
# don't do this
def craft_sword(metal_bar):
    try:
        if metal_bar == "bronze":
            return "bronze sword"
        if metal_bar == "iron":
            return "iron sword"
        if metal_bar == "steel":
            return "steel sword"
        raise Exception("invalid metal bar")
    except Exception as e:
        print(f"An error occurred: {e}")
```

Instead, the caller should handle any potential error by wrapping the function call within a try/except block.

```py
# do this
try:
    craft_sword("gold bar")
except Exception as e:
    print(e)
```

## Assignment

If a `player_id` that doesn't exist is passed into the `get_player_record` function, we need to raise (but not handle) our own error to alert the caller of our function that the player they are looking for doesn't exist. The exception should say `player id not found`.

The tests will call the `get_player_record` function, and will handle the exception you raise.

```python
def get_player_record(player_id):
    if player_id == 1:
        return {"name": "Slayer", "level": 128}
    if player_id == 2:
        return {"name": "Dorgoth", "level": 300}
    if player_id == 3:
        return {"name": "Saruman", "level": 4000}
    raise Exception("player id not found")

```


Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Magnificent, can assist... _for a price_.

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

def get_player_record(player_id):

if player_id == 1:

return {"name": "Slayer", "level": 128}

if player_id == 2:

return {"name": "Dorgoth", "level": 300}

if player_id == 3:

return {"name": "Saruman", "level": 4000}

pass

  

Submit

Run

Solution