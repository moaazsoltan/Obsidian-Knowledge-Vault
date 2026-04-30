---
tags:
aliases:
created: 2025-12-11 18:54:28
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
## Summarised
- Low representation gap (between real world and software)
- Model-View separation (from business logic)
- Separation of concerns (concerns are related to features of the software)
- Find what varies and encapsulate it
- Favour composition over inheritance (favour object composition over class inheritance)
- Design to interface (not to implementation)
- Program to interface (not to implementation)
- Open-Closed Principle (Open for Extension, Close for Modification)
- Instead of the individual attributes or child objects, pass the aggerate object ( not just the attribute)
- Assign responsibilities so that coupling remains low

## Anti principles
- Patterns are NOT free. understand their trade-offs. 
- Don't add flexibility where you don't need it
- Do not recreate a pattern built into your language or framework
- Patterns are NOT free. understand their trade-offs. 
- - Technical debt, make harder decisions earlier.
## In-Depth
- Assign responsibilities and separate concerns
	-  is-a and has-a relationship
	- is-a similar behaviour
	- has-a: holds a reference

- Low Representational Gap
	- This is the main idea in object orientation.
	- We take inspiration from the application (real-world) domain in creating software classes.
	- Software classes have the same (similar) names as domain classes.
	- Software classes have domain-familiar information and responsibilities.
	- The aim is to improve the understandability of software.

- Separation of Concerns
	- Concerns are related to features of the software.
	- Do not insert responsibilities about different concerns into the same class.
	- Examples of different concerns:
	    - UI, data, and business models.
	    - Calculating the total of a sale, credit card operations, and inventory operations.
	- The class Sale should not contain methods about UI, database, or inventory.

- Model-View Separation
	- This principle is a particular case of the "separation of concerns" principle.
	- Do not directly connect non-UI objects (business layer objects) to UI objects.
	- Do not put application logic (such as a tax calculation) in the UI object methods.
	
- Modular Design: Modularity is the property of a system that has been decomposed into a set of cohesive and loosely coupled modules.



## Design Guidelines
![[Obsidian_Management/attachments/Pasted image 20251227215936.png|700]]