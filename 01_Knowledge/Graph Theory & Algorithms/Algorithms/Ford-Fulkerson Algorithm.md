---
tags:
aliases:
created: 2025-11-30 02:45:23
modified: 2025-12-20 20:08:30
visit-later: true
parent:
uid:
---


https://www.youtube.com/watch?v=Tl90tNtKvxs

## My notes
- New flow is the same regardless of the cut because of conservation of flow
	- When doing computations consider which arrows go from 1 set to another in a specific cut
- The arrow direction is fixed; “forward vs reverse” is a label you assign based on the _context_ (cut or path).
- Cut can be used to find an upper bound for network flow.
- 
# Networks and Flows — Obsidian Summary (excluding Ford–Fulkerson slides)

## 1) Network + Flow (core definitions)
- A **network** is a finite connected **directed** graph with:
  - a **source** `x` (has outgoing edges, `d⁺(x) > 0`)
  - a **sink** `y` (has incoming edges, `d⁻(y) > 0`)
- A **flow** assigns a **nonnegative integer** `f(u,v)` to each directed edge `(u,v)` such that:
  - **Capacity constraint:** `0 ≤ f(u,v) ≤ c(u,v)` where `c(u,v)` is the edge capacity.
  - **Conservation (all vertices except source/sink):**
    - for every `v ∈ V \ {x,y}`:  `∑_u f(u,v) = ∑_u f(v,u)`  
    (inflow = outflow)

## 2) Cuts and the value of a flow
- A **cut** is a partition `(P, P̄)` of `V` with `x ∈ P` and `y ∈ P̄`.
- **Capacity of a cut**:
  - `K(P, P̄) = ∑_{u∈P, v∈P̄} c(u,v)`  (sum of capacities of edges going from `P` to `P̄`)
- **Value of a flow** (net flow leaving the source):
  - `F(N) = ∑_v f(x,v) − ∑_v f(v,x)`
- **Cut-flow identity (important theorem idea):**
  - For any cut `(P, P̄)`:
    - `F(N) = (flow from P→P̄) − (flow from P̄→P)`
- **Corollary (upper bound):**
  - `F(N) ≤ min_{cuts (P,P̄)} K(P,P̄)`
  - So: *every cut gives an upper bound on any possible flow value.*

## 3) Paths in a network (forward vs reverse)
- A **path** from `x` to `y`: sequence of distinct vertices `Q=(v0,…,vk)` with `v0=x`, `vk=y`, following edges of the underlying graph.
- Along the path, each step `(vi, vi+1)` is:
  - **forward-edge** if `(vi,vi+1) ∈ E`
  - **reverse-edge** if `(vi+1,vi) ∈ E` (you traverse “against” an existing directed edge)

## 4) Augmenting path idea (concept only)
Given a current flow:
- For each step on a candidate path `Q`, define how much you can “push”:
  - if forward-edge `(vi,vi+1)`:
    - `D_i = c(vi,vi+1) − f(vi,vi+1) > 0`  (unused capacity)
  - if reverse-edge (meaning original edge `(vi+1,vi)` exists):
    - `D_i = f(vi+1,vi) > 0`  (how much flow you can cancel)
- Bottleneck amount:
  - `Δ = min_i D_i  > 0`
- Updating the flow along `Q`:
  - forward-edge: `f(vi,vi+1) ← f(vi,vi+1) + Δ`
  - reverse-edge: `f(vi+1,vi) ← f(vi+1,vi) − Δ`
- Key intuition: **reverse edges let you “undo” earlier choices**.

## 5) Max-Flow Min-Cut (the headline result)
- **Max-Flow Min-Cut Theorem:**
  - `max F(N) = min K(P,P̄)`
Meaning: the best possible flow value equals the smallest cut capacity.

## 6) Residual network viewpoint (Edmonds–Karp concept)
To find “where flow can still change,” build a derived directed graph:
- Include a directed edge `(u,v)` if either:
  - `(u,v) ∈ E` and `c(u,v) − f(u,v) > 0` (still room forward), OR
  - `(v,u) ∈ E` and `f(v,u) > 0` (can cancel some flow → a reverse move is possible)
- Then **finding an augmenting path becomes finding a directed path from `x` to `y`** in this residual graph.
- Shortest augmenting paths (by number of edges) can be found via labeling distances from `x` and backtracking from `y`.

## 7) Using max-flow to compute connectivity (Menger-style)
### Edge-connectivity
- `p_e(u,v)`: maximum number of **edge-disjoint** `u–v` paths.
- `c_e(u,v)`: minimum size of an **edge cutset** separating `u` and `v`.
- Variation of Menger:
  - `c_e(u,v) = p_e(u,v)`
- Edge-connectivity of the whole graph:
  - `κ′(G) = min_{u,v} c_e(u,v)`  
  (so you can compute it by solving max-flow instances on suitable networks derived from `G`.)

### Vertex-connectivity (vertex-disjoint paths)
- `p_v(u,v)`: maximum number of **vertex-disjoint** `u–v` paths.
- `c_v(u,v)`: minimum size of a **vertex cut** separating `u` and `v`.
- Theorem (when `(u,v) ∉ E`):
  - `c_v(u,v) = p_v(u,v)`
- Construction idea (vertex splitting):
  - Replace each vertex `v` by two nodes `v′, v″` with an **internal edge** `(v′, v″)` of capacity `1`.
  - Original edges become **external edges** with “infinite” capacity.
  - Then a max-flow on this transformed network gives the vertex-disjoint path number.

## 8) Minimum-cost flows (what it is + model)
Goal: ship flow to satisfy supplies/demands **at minimum total cost**.
- Directed network `G=(N,A)`
  - `c_ij` = cost of arc `(i,j)`
  - `u_ij` = capacity of arc `(i,j)`
  - `b(i)` = supply (+) or demand (−) at node `i`
- Optimization:
  - Minimize `z(x) = ∑_(i,j)∈A c_ij x_ij`
  - Subject to:
    - flow balance at each node `i`: `∑_j x_ij − ∑_j x_ji = b(i)`
    - capacity bounds: `0 ≤ x_ij ≤ u_ij`
- Assumptions in slides:
  - all data integral, directed network, `∑_i b(i) = 0`, all costs nonnegative.
- Residual network for min-cost flow:
  - for each arc `(i,j)`:
    - forward residual arc `(i,j)` with residual cap `u_ij − x_ij` and cost `c_ij`
    - backward residual arc `(j,i)` with residual cap `x_ij` and cost `−c_ij`

## 9) Chinese Postman in digraphs (solved via flows)
- If digraph is **connected and balanced** (in-degree = out-degree at every vertex) ⇒ has a directed Euler circuit.
- Not every connected digraph works: it must be **strongly connected** to have a postman tour.
- For non-Eulerian digraphs:
  - you repeat edges; let `r(u,v)` be how many extra copies of edge `(u,v)` you add.
  - Create `G″` by adding those copies so the result is balanced ⇒ then Euler circuit in `G″` corresponds to postman tour in `G`.
- Define imbalance:
  - `D(u) = d⁻(u) − d⁺(u)`
  - If `D(u)>0`: needs that many “incoming” adjustments (acts like demand)
  - If `D(v)<0`: needs `−D(v)` “outgoing” adjustments (acts like supply)
- Reduce to min-cost flow:
  - Add super-source `X` to each node with `D<0` (supply) with cap `−D(node)`, cost `0`
  - Add each node with `D>0` (demand) to super-sink `Y` with cap `D(node)`, cost `0`
  - Other arcs have “infinite” capacity and cost = original weights (shortest path costs between nodes in the digraph idea)
  - Find a **maximum flow at minimum cost**, add those extra paths, then take an Euler circuit.

## Exam checklist (fast)
- Can you write: conservation equation, capacity bounds, and flow value formula?
- Given a cut `(P,P̄)`, can you compute `K(P,P̄)` quickly?
- Can you explain “reverse edge” = canceling previous flow?
- Do you remember the statement: `max flow = min cut`?
- For connectivity: do you know which one uses **edge-disjoint** vs **vertex-disjoint**, and the vertex-splitting trick?
- For postman digraph: “balanced ⇒ Euler”, “strongly connected ⇒ postman exists”, “imbalance D(u)=d⁻−d⁺”, then fix via min-cost flow.
