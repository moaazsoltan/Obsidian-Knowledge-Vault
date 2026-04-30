---
tags:
aliases:
created: 2025-12-06 12:08:47
modified: 2025-12-06 20:01:25
visit-later: true
parent:
uid:
---
# Euler

### 1. Eulerian trail vs Eulerian circuit

- **Eulerian trail (or path)**:  
    A walk in the graph that
    - uses **every edge exactly once**,
    - but **does not have to start and end at the same vertex**.
- **Eulerian circuit (or cycle)**:  
    An Eulerian trail that **starts and ends at the same vertex**.
So:

> **Eulerian graph** = a connected graph that has an **Eulerian circuit**.
Sometimes people say:
- “**Eulerian**” = has an Eulerian **circuit** (closed).
- “**Semi-Eulerian**” = has an Eulerian **trail** but not a circuit (open).

### 2. Degree condition (very important)
There’s a classic characterization (for **finite, connected** graphs):
- A connected graph has an **Eulerian circuit**  
    ⟺ **every vertex has even degree**.
- A connected graph has an **Eulerian trail but not a circuit**  
    ⟺ **exactly two vertices have odd degree**, all others even.
So:
> **Eulerian graph** (with an Eulerian circuit) ⇔ **connected** + **all vertex degrees are even**.


### 3. Tiny examples
- A **triangle** graph (3 vertices all mutually connected):
    - Each vertex has degree 2 (even).
    - You can start at any vertex, go around the triangle, and come back:  
        → **Eulerian graph**.
- A simple **path** with 3 vertices A–B–C:
    - deg(A)=1, deg(B)=2, deg(C)=1 (two odd degrees).
    - You can walk A→B→C using each edge once, but you don’t end where you started.  
        → has an Eulerian **trail**, **not** an Eulerian circuit → **not Eulerian** (in the strict circuit sense).
    