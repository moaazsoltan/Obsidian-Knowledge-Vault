---
tags:
  - python
  - OOP
  - polymorphism
aliases: 65cfa620-433e-4c1b-ba79-0243a17901cd
created: 2025-07-14 23:20:10
modified: 2025-07-14 23:20:10
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`

# Polymorphism

While inheritance is the most _unique_ trait of object-oriented languages, polymorphism is probably the most powerful. It also is _not_ particularly unique to class-based languages. Polymorphism is the ability of a variable, function or object to take on multiple forms.

- "poly" = "many"
- "morph" = "form"

For example, classes in the same hierarchical tree may have methods with the _same name and [signature](https://developer.mozilla.org/en-US/docs/Glossary/Signature/Function)_ but different implementations. Here's a simple example:

```python
class Creature():
    def move(self):
        print("the creature moves")

class Dragon(Creature):
    def move(self):
        print("the dragon flies")

class Kraken(Creature):
    def move(self):
        print("the kraken swims")

for creature in [Creature(), Dragon(), Kraken()]:
    creature.move()
# prints:
# the creature moves
# the dragon flies
# the kraken swims
```

Because all three classes have a `.move()` method, we can shove the objects into a single list, and call the same method on each of them, even though the _implementation_ (method body) is different.

This idea is sometimes referred to as "duck typing". If it looks like a duck, swims like a duck, and quacks like a duck, it's a duck. Or, in our example, if it has a `.move()` method, we can treat it like a `Creature`.

## Assignment

Let's build some [hit-box](https://www.makeuseof.com/hitboxes-gaming/) logic for our game, starting with a simple `Rectangle`.

Complete the `__init__()` method. Configure the class to have properties matching the variables passed into the constructor in this order:

1. `x1`
2. `y1`
3. `x2`
4. `y2`