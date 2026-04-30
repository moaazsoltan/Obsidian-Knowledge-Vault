---
tags:
aliases:
created: 2025-12-11 18:34:17
modified: 2026-02-09 14:20:59
visit-later: true
parent:
uid:
---

## Class Adaptor
**How it works:** the adapter **inherits** from the adaptee and also **implements** the target interface.
![[Obsidian_Management/attachments/Pasted image 20260208184244.png|750]]

## Object Adapter
**How it works:** the adapter **contains** an adaptee instance (composition) and implements the target interface by delegating calls to that instance.

More Common. Can be used to adapt multiple classes. It encaspualtes a specific isntance

![[Obsidian_Management/attachments/Pasted image 20260208184314.png|750]]
## Benefits
- User an interface in a new way without changing
- Isolate ones interface change from another interface
- 
> **Intent**: Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn’t otherwise because of incompatible interfaces
- A stable interface for a changing class
- Accessing multiple similar classes without knowing their type
# Adapter Pattern (Structural)
> Adapter pattern is a structural pattern that converts the interface into another interface that the client expects. Pretty much a form of a class wrapper that is derived from an interface. The Adapter Pattern allows one class to work with another class that has a different interface. It acts as a bridge between two incompatible interfaces

## Use Case Examples
### UC1
- We alraedy implemented part of the system  
- we have a new task and we alredy have a class that can prerform the required job but it isn't entirely compatiable with our current code base. We can't change the interface of the existing classes beacuse we amy not be faimiliar with the source code.
- In the future this class could be potentially replaced by another class.

### UC2
- We have multiple classes that provide the same or simlar service. 
- Using if / else statements and conditionals based on type is always a clear red flag of having to implement interfaces / adapter patterns
- These class have different interfaces
- It contradicts the principles of re-usability and minimising change impact.

## Case Study 1
**Problem**
You want to use an existing class but its interface does not match the one you need.
**Solution**:
Create an **intermediate adapter object** to convert the original interface of a class into another interface

Different classes of shapes with common behaviours (draw, fill,  etc)

Abstract base class (C++) or Interface (java) that contains the methods we need. Then polymorph concrete classes from the interface into different concrete classes giving unique definitions for our required functions. This will allow the client to interact with all object similarly without understanding the unerring differences. *So far, adapter pattern has not been utilised!*

> Insert Mermaid Diagram

Now we wanted to add a new concrete class that isn't polymorphed from our interface. This is where an adapter (wrapper) come sinto the pictures.

### Coede


## Case Study 2
> Sometimes to get the same service a client must work with multiple similar classes.


