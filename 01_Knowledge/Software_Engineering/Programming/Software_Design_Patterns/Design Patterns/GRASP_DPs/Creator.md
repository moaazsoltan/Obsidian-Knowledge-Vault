---
tags:
aliases:
created: 2025-12-27 23:13:11
modified: 2026-01-01 14:48:15
visit-later: true
parent:
uid:
---
> Who is responsible for creating what. If the responsibility is assigned well, the design can support low coupling, increased clarity, encapsulation, and reusability.

- Assign class B the responsibility to create an instance of class A if one of these is true:
	- B "contains" or compositely aggregates A.
	- B records A.
	- B closely uses A.
	- B has the initializing data for A that will be passed to A when it is created