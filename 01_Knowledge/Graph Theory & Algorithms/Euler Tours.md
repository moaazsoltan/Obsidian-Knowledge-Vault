---
tags:
aliases:
created: 2025-11-28 14:27:00
modified: 2025-11-28 15:38:19
visit-later: true
parent:
uid:
---
## ## Paths walks and Trials
- **Walk**: A finite non-null sequence:  
$( W = v_0 e_1 v_1 e_2 \ldots e_k v_k )$
- Terms alternate between vertices and edges
- **Origin**: $( v_0 )$, **Terminus**: $( v_k )$
- In simple graphs, walks can be specified by vertex sequences
- **Trail**: All edges in the walk are distinct
- **Path**: All vertices in the trail are distinct


## Euler Tour
- **Tour of G**: Closed walk traversing each edge at least once
- **Euler Trail**: Trail traversing every edge exactly once
- **Euler Tour**: Closed Euler trail (returns to start). *A closed Euler Trial*
- **Eulerian Graph**: Contains an Euler tour

### Application Example
- Problem: Traverse network and return without repeating edges. For example postman delivers mail traverses network and returns to depo without passing a street more than once.
- Solution: Find Eulerian tour in corresponding graph

## Eulerian Graphs Theorem
- **Theorem**: Undirected nonempty graph is Eulerian (has an Eulerian trial) iff:
  - Connected AND
  - Number of odd-degree vertices is 0 (for Euler tour) or 2 (for Euler trail)

## Proof
- **Necessary conditions**:
  - Graph must be connected
  - Only endpoints of Euler trail can have odd degree
- **Sufficient conditions**:
  - True for |E| = 2
  - For |E| > 2, consider vertices of odd degree (if any)
## Constructing and Euler Trial