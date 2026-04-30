---
tags:
aliases:
created: 2025-12-29 22:06:14
modified: 2025-12-29 22:43:47
visit-later: true
parent:
uid:
---
> Ultimately using an intermediate class

Problem:
- Where should we assign a responsibility to avoid direct coupling between two (or more) things?
- How can we decouple objects to support low coupling and maintain a higher potential for reuse?
- **Solution:**
	- Assign the responsibility to an intermediate object to mediate between other components or services, thereby decoupling them.
	- The intermediary creates an indirection between the other components.

Class A gets services from class B.
- In the future, class B may change or be replaced.
- We want to protect class A from the changes in class B.
```mermaid
classDiagram
direction LR

class A {
  +responsibility()
}

class Intermediate {
  +helper()
}

class B {
  +serviceB()
}

class C {
  +serviceC()
}

A --> Intermediate
Intermediate --> B
Intermediate --> C
```
