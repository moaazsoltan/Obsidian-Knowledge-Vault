---
tags:
aliases:
created: 2025-12-29 22:28:35
modified: 2026-01-05 07:51:16
visit-later: true
parent:
uid:
---
> Change in the real world does not change the object (change impact minimalization)


**Protected Variation (GRASP)**

- **Goal:** Reduce the impact of change.
- **Idea:** Find parts of the system that are likely to change (_variation points_) and **hide them behind a stable interface/abstraction**.
- **How:** Use **indirection + polymorphism** (interfaces/abstract classes, adapters, facades, strategies).
- **Result:** When the variable part changes or is replaced, **only the wrapper/implementation changes**, not all the client code.