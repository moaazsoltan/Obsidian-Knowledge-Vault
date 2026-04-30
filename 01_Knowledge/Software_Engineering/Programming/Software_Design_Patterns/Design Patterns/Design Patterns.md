---
tags:
aliases:
created: 2025-12-11 18:36:22
modified: 2026-02-11 16:20:23
visit-later: true
parent:
uid:
---
## GRASP
They focus on assigning responsibilities to objects in a way that yields good design qualities (such as low coupling and high cohesion).
- Controller (GRASP): Put a controller object between two layers.
- Creator (GRASP): The answer to "Who creates the object X ?".
- Information expert (GRASP): Assign responsibility to the class with the information necessary to fulfill the responsibility.
- Low Coupling (GRASP): Assign responsibilities in a way that keeps coupling low.
- High cohesion (GRASP): A class with high cohesion has a relatively small number of methods with highly related functionality and does not do too much work.
- Modular Design: Modularity is the property of a system that has been decomposed into a set of cohesive and loosely coupled modules.
- Pure Fabrication: "Imaginary" classes that does no exist int he domain model but are necessary for function

## Gang of Four
Source: https://wiki.c2.com/?CsharpPatterns

![[Obsidian_Management/attachments/Pasted image 20260211162022.png]]
### Creational Patterns:
- **Factory Method**: Separate using an object from creating it; creation deferred to runtime based on dynamic context. (logger factory)
- **Abstract Factory**: Factory interface to get the right type of factory that creates a family of related dependent objects
- **Builder**: Separates constructing an object from the object itself; an object whose purpose is constructor more complex objects. (StringBuilder, ApplictionBuilder, EF CoreModelBuilder, C# ORM)
- **Prototype**: Create an object by cloning an existing concrete object. An Instance rather than a type. When expensive to make items
- **Singleton**: Single global instance, can be dangerous, dependency injection,

### Structural Patterns
- **Adapter**: Converts one interface into another, mapping data model to view model
- **Bridge**: Decouple an abstraction from concrete implementation
- **Composite**: Treat a set of objects the same way a single object is treated
- **Decorator**: Adds functionality to an existing object by wrapping it
- **Facade**: Simplifies a complex interface by wrapping or reducing it.
- **Flyweight**: Save memory usage when large number of objects are needed. Creates representations of an object (C# string interning)
- **Proxy**: Gateway object to control access to another object or resoure (concurrency)
### Behaviour Patterns
- **Interpreter**: Context Specific Language, compose sentence that be interpreted (LINQ)
- **Template Method**: Define an algorithm but let the subclasses define specific parts of it (IComparable)
- **Chain of Responsibility**: Pass an object down a changed until it is handled approximately. (Exception Handling)
- **Command**: Encapsulate a command (business level action) as its own object. Request fulfilment separate from request (eventArgs)
- **Iterator**: sequentially traverse through a set of objects
- **Visitor**: Perform the same operation on each item in a set of similar items (Body of a for loop). Trivial to implement thanks to iterator.
- **Mediator**: Object that encapsulates how two objects interact with each other. Mediated object don't need to know about each other. Decoupling
- **Memento**: Save state of an object. Object Serialisation. Provide Undo functionality
- **Observer**: Decouple observers from those observed
- **State**: Separate states of an object from the object items. Change how it behaves from the state itself. States are defined and can change independently in the object
- **Strategy**: Swappable algorithms / Actions

## Relationship between GRASP & GoF
![[Obsidian_Management/attachments/Pasted image 20251230000857.png|750]]
## Concurrency