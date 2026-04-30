---
tags:
aliases:
created: 2026-01-03 17:14:53
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
> **Intent**: Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.

> A Facade is a **structural** pattern. face is a class that is a wrapper for an existing, dynamic complex subsystem which we do not which to directly interact with. 

- Reasons why we would want to employ the facade design pattern
	 - We only require a specific subset of functionality
	 - The subsytem isn't fully implemented yet
	 - The subsytems is dynamic and prone to change
	 - encapsulate or hide the original system.
	 - You want to use the original system's functionality and add some new functionality as well.
	 - The cost of writing this new class is less than that of everybody learning how to use the original system or less than you would spend on maintenance in the future.

![[Obsidian_Management/attachments/Pasted image 20260104221353.png|750]]

## Facade VS Adapter
- A Facade simplifies an interface, while an Adapter converts
the interface into a preexisting interface.
- A facade does NOT require polymorphism

 