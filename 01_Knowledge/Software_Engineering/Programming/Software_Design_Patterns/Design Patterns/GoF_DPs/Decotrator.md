---
tags:
aliases:
created: 2026-01-04 13:10:08
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
> **Intent:** Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

> **Anatomy:** 
> - Decorators are built using a combination of interface and base classes.
> - The main (base) function will be designed as a concrete component.
> - Concrete component and decorator classes are derived from the same base class named *Component*.
> - Decorator methods determine order, whether execution is before or after the original function call.

> **Functionality**: Create an abstract class that represents both the original class and the new functions to be added to the class. In the decorators, place the new function calls before or after the trailing calls to get the correct order.
> - A list (chain) of decorator objects and a concrete component will be created in the desired order.
> - The client object will call the first object in the chain. Then each object will invoke the next object in the list
> - Each chain starts with a Component (a Concrete Component or a Decorator).
> - Each Decorator is followed either by another Decorator or by the original *ConcreteComponent*.
> - A Concrete Component always ends the chain.
> - The client object will get the address of the first object in the chain.

## Generic Example DCD
![[Obsidian_Management/attachments/Pasted image 20260104225226.png]]
![[Obsidian_Management/attachments/Pasted image 20260104135607.png|750]]
## Domain Specific Example DCD
![[Obsidian_Management/attachments/Pasted image 20260104135636.png|750]]
![[Obsidian_Management/attachments/Pasted image 20260104135539.png|750]]

