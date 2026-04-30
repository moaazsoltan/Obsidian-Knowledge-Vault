---
tags:
  - python
  - OOP
  - Inheritance
aliases: 5300d5a5-72db-4fba-8210-ef87477f1b1d
created: 2025-07-13 18:15:21
modified: 2025-07-13 18:15:21
visit-later: true
---
# Inheritance

We've made it to the holy grail of object-oriented programming: [inheritance](https://en.wikipedia.org/wiki/Inheritance_\(object-oriented_programming\)).

Non-OOP languages like [Go](https://go.dev/) and [Rust](https://www.rust-lang.org/) support encapsulation and abstraction... almost _every_ language does. Inheritance, on the other hand, is typically unique to class-based languages like Python, Java, and Ruby.

## What Is Inheritance?

Inheritance allows a "child" class, to _inherit_ properties and methods from a "parent" class. It's a way to share code between classes. For example, say we have this `Aircraft` class:

```py
class Aircraft:
    def __init__(self, height, speed):
        self.height = height
        self.speed = speed

    def fly_up(self):
        self.height += self.speed
```

And say we want to also model more specific _kinds_ of aircraft. We could create a more specific `Helicopter` class like this:

```py
class Helicopter:
    def __init__(self, height, speed):
        self.height = height
        self.speed = speed
        self.direction = 0

    def fly_up(self):
        self.height += self.speed

    def rotate(self):
        self.direction += 90
```

Trouble is, we've rewritten a lot of the same code twice... wouldn't it be nice if a `Helicopter` could just take all the behavior from an `Aircraft`, and then just add its own unique behavior on top of that? Well, it can! We'll just make `Helicopter` a child class of `Aircraft`:

```py
class Helicopter(Aircraft):
    def __init__(self, height, speed):
        super().__init__(height, speed)
        self.direction = 0

    def rotate(self):
        self.direction += 90
```

By adding `Aircraft` in parentheses after `Helicopter`, we're saying "make `Helicopter` a child class of `Aircraft`". Now `Helicopter` inherits all the properties and methods of `Aircraft`!

The [super()](https://docs.python.org/3/library/functions.html#super) method returns a proxy of the parent class, meaning we can use it to call the parent class's constructor and other methods. So the `Helicopter`'s constructor says "first, call the `Aircraft` constructor, and then additionally set the `direction` property".

Now, say we want to create a `Jet` class. Again, because all jets are aircraft, we can inherit from `Aircraft` again. One parent class can have as many child classes as you want.

```py
class Jet(Aircraft):
    def __init__(self, speed):
        # Jets always start on the ground
        super().__init__(0, speed)

    def go_supersonic(self):
        self.speed *= 2
```

## Assignment

In Age of Dragons, all the archers are humans, but not all humans are necessarily archers. All humans have a `name`, but only archers have a `__num_arrows` property.

Complete the `Archer` class. It should inherit the `Human` class.

1. [ ] Its constructor should:
    - Call the parent constructor
    - Set the _private_ `__num_arrows` property based on the constructor parameter
2. [ ] Its `get_num_arrows()` method should return the number of arrows the archer has.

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

10

11

12

13

14

15

16

17

18

class Human:

def __init__(self, name):

self.__name = name

  

def get_name(self):

return self.__name

  

  

## don't touch above this line

  

  

class Archer:

def __init__(self, name, num_arrows):

pass

  

def get_num_arrows(self):

pass

  

Submit

Run

Solution# `= this.file.name`