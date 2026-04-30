---
tags:
aliases: 63e80079-7d93-4e1d-8b0f-a5ffc847fc1f
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:55
---
# Class Variables vs. Instance Variables

We've already worked with both class variables and instance variables, but we haven't really talked about the difference.

## Instance Variables

Instance variables vary from object to object and are **declared in the constructor.** They're more common:

```python
class Wall:
    def __init__(self):
        self.height = 10

south_wall = Wall()
south_wall.height = 20 # only updates this instance of a wall
print(south_wall.height)
# prints "20"

north_wall = Wall()
print(north_wall.height)
# prints "10"
```

## Class Variables

Class variables are shared between instances of the same class and are **declared at the top level of a class definition**. They're less common:

```python
class Wall:
    height = 10

south_wall = Wall()
print(south_wall.height)
# prints "10"

Wall.height = 20 # updates all instances of a Wall

print(south_wall.height)
# prints "20"
```

In other languages these types of variables are often called [static variables](https://en.wikipedia.org/wiki/Static_variable).

## Which Should I Use?

Generally speaking, _stay away from class variables_. Just like global variables, class variables are usually a bad idea because they make it hard to keep track of which parts of your program are making updates. However, it is important to understand how they work because you may see them in the wild.

## Assignment

Some lazy class variable code written by another dev team at Age of Dragons Studios is causing bugs in our team's `Dragon` class.

In the `main()` function (that our team isn't responsible for) the line:

```py
Dragon.element = "fire"
```

should _not_ affect our existing `Dragon` instances! The `Dragon` class should be safe to use in other parts of the codebase, even if silly developers are out there changing class-level variables.

**Fix the `Dragon` class**.

1. [ ] Remove the `element` _class_ variable.
2. [ ] Use an _instance_ variable for `element`, and allow it to be set in the constructor.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Incredibly Fluffy, can assist... _for a price_.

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

19

20

21

22

23

24

25

26

27

28

29

30

31

32

class Dragon:

element = "ice"

  

def __init__(self, element):

return

  

def get_breath_damage(self):

if self.element == "fire":

return 300

if self.element == "ice":

return 150

return 0

  

  

# don't touch below this line

  

  

def main():

first_dragon = Dragon("fire")

print(

f"{first_dragon.element} dragon does {first_dragon.get_breath_damage()} damage"

)

  

second_dragon = Dragon("ice")

Dragon.element = "fire"

print(

f"{second_dragon.element} dragon does {second_dragon.get_breath_damage()} damage"

)

  

  

main()

  

Submit

Run

Solution