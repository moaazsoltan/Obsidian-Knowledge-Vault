---
tags:
aliases:
created: 2025-12-07 14:19:18
modified: 2025-12-10 11:23:46
visit-later: true
parent:
uid:
---
# Hamiltonian Graphs & Circuits

## Key Definitions

- **Hamiltonian path**  
  A path that visits **every vertex exactly once**.  
  It does **not** need to return to the starting vertex.

- **Hamiltonian circuit / Hamiltonian cycle**  
  A **cycle** that:
  - starts at some vertex \(v_1\),
  - visits **every vertex exactly once**,
  - and returns to \(v_1\).

  Formally, a sequence  
  $v_1, v_2, \dots, v_n, v_1$
  where:
  - all \(v_1, \dots, v_n\) are **distinct** vertices,
  - each consecutive pair \((v_i, v_{i+1})\) is an edge in the graph.

- **Hamiltonian graph**  
  A graph is **Hamiltonian** if it contains **at least one Hamiltonian circuit**.

---

## Hamiltonian vs Eulerian (Common Confusion)

- **Hamiltonian**: use every **vertex** exactly once.  
- **Eulerian**: use every **edge** exactly once.

Remember:  
> Hamiltonian → **Vertices**  
> Eulerian → **Edges**
