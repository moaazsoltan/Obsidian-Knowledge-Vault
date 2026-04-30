---
tags:
  - "#design_patterns/GRASP"
aliases:
created: 2025-12-10 11:23:54
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
> Placed between the model (data layer) and viewer (interface layer). Put a controller object between layers to receive system operations from one layer and delegate them to objects in the other.

Two Types of controllers
- Facade Controller: It represents the overall "system," a "root object," a device that the software is running within, or a major subsystem (these are all variations of a facade controller).
- Session Controller: Represents a use case scenario within which the system operation occurs (a use case or session controller).

- In the GRASP Controller pattern, what is the core design problem being addressed?
	- Which first object beyond the UI layer should receive and coordinate (“control”) a system operation.
- When is using a Session Controller particularly suitable?
	- When there are many system operations and responsibilities need to be distributed to keep each controller lightweight and focused.

![[Obsidian_Management/attachments/Pasted image 20251227231052.png|750]] ![[Obsidian_Management/attachments/Pasted image 20251227231112.png|750]]