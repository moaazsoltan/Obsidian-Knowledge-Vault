---
tags:
  - python_scope
aliases:
  - python_encapsulation
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:16:03
---
# Encapsulation

[Encapsulation](https://en.wikipedia.org/wiki/Encapsulation_\(computer_programming\)) is the practice of hiding complexity inside a ["black box"](https://en.wikipedia.org/wiki/Black_box) so that it's easier to focus on the problem at hand.

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/8gu3Y0s-964x544.png)

The simplest example of encapsulation is a function. The caller of a function doesn't need to worry too much about what happens inside, they just need to understand the inputs and outputs.

```py
# who even knows how this function works???
# I sure don't, I just call it and assume
# it calculates the acceleration correctly
acceleration = calc_acceleration(initial_speed, final_speed, time)
```

To _use_ the `calc_acceleration` function, we don't need to think about each line of code inside the function definition. We just need to know that if we give it the inputs:

- `initial_speed`
- `final_speed`
- `time`

It will produce the correct `acceleration` as an output.

## Public and Private

By default, all properties and methods in a class are _public_. That means that you can access them with the `.` operator:

```python
wall.height = 10
print(wall.height)
# 10
```

[Private](https://docs.python.org/3/tutorial/classes.html#tut-private) data members are a way to encapsulate logic and data _within a class definition_. To make a property or method private just prefix it with two underscores:

```python
class Wall:
    def __init__(self, armor, magic_resistance):
        self.__armor = armor
        self.__magic_resistance = magic_resistance

    def get_defense(self):
        return self.__armor + self.__magic_resistance

front_wall = Wall(10, 20)

# This results in an error
print(front_wall.__armor)

# This works
print(front_wall.get_defense())
# 30
```

We do this to make it _easier to use our class_. Now when another developer (or even ourselves) use the `Wall` class, they don't need to think about how `armor` and `magic_resistance` affect the `defense` of a `Wall`. In fact, we don't even allow them to access `armor` and `magic_resistance` directly by making them private with `__`.

They simply call the public `get_defense()` method and know that the correct value will be returned.

## Assignment

Complete the `Wizard` class's constructor.

1. [ ] Set 2 **private** properties (be sure to include the private `__` prefix):
    1. [ ] `stamina`
    2. [ ] `intelligence`
2. [ ] Set 3 public properties:
    1. [ ] `name`: Use the value passed into the constructor
    2. [ ] `health`: 100x the value of "stamina"
    3. [ ] `mana`: 10x the value of "intelligence"

## Not Security

Encapsulation is all about making code easy to work with by "hiding" complicated code within a ["black box"](https://en.wikipedia.org/wiki/Black_box). It makes it so that we don't have to worry about details of how a function or method works... we just _use_ it.

It's kinda like how the inner workings of your car's power steering are hidden from you. You don't need to be an expert on hydraulic systems to turn the wheel from side to side.

Let me say this next part loud and clear:

_Encapsulation and the concepts of private and public members have **NOTHING** to do with security_. This really confused me as a new developer. Just as the casing on your computer hides its inner workings but doesn't _stop_ you from opening the case and looking inside, encapsulation doesn't stop anyone from knowing how your code works, it just puts it all in one easy to find place.

**Encapsulation is about organization, not security.**

Encapsulation is like storing folders in an _unlocked_ filing cabinet. The cabinet doesn't stop anyone from peeking inside, but it does keep everything tidy and easy to find.

## Encapsulation in Python

Python is a very dynamic language, which makes it difficult for the interpreter to enforce some of the safeguards that languages like [Go](https://go.dev/) do. That's why encapsulation in Python is achieved mostly by [convention](https://en.wikipedia.org/wiki/Coding_conventions) rather than by _force_.

Prefixing methods and properties with a double underscore is a _strong_ suggestion to the users of your class that they shouldn't be touching that stuff. If a developer wants to break convention, [there are ways to get around](https://stackoverflow.com/questions/3385317/private-variables-and-methods-in-python) the double underscore rule.

```python
class Wall:
    def __init__(self, height):
        # the double underscore makes this a private property
        # but it's not strictly enforced, there are hacks to get around it
        self.__height = height

    def get_height(self):
        return self.__height
```