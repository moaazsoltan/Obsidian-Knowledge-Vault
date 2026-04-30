---
tags:
aliases:
created: 2025-12-29 22:03:19
modified: 2026-02-17 11:15:23
visit-later: true
parent:
uid:
---
> A measure of how strongly one element is connected to or dependent on another.

Keep dependencies and association to a minimum to encourage manage changability better
the class interacts with fewer other classes, so its behavior can be understood without tracking many external relationships.


- What design problem does the Low Coupling pattern address?
	- How to support low dependency, low change impact, and increased reuse in a design.

- What approach can be used to implement low coupling?
	- Assign responsibilities in such a way that coupling remains low, and use this principle to consider alternative designs for high-coupling.

- Why is high coupling considered undesirable?
	- Because changes in other classes more easily affect the class, it becomes harder to understand in isolation, and harder to reuse without many dependencies.  High Dependency | High change Impact | Low re-usability

Why does Low Coupling make classes more reusable?

---

Because they depend on fewer other classes, so they can be used in more contexts without bringing in many additional dependencies.