---
tags:
aliases:
created: 2025-12-20 15:23:08
modified: 2026-02-09 20:58:23
visit-later: true
parent:
uid:
---
## Graph colouring

### Key definitions & notation
- **Edge colouring:** assign colours to edges so that **adjacent edges** (sharing a vertex) have different colours.  
  - **$k$-edge-colourable:** there exists an edge-colouring using $k$ colours.  
  - **Edge chromatic number / index:** $\psi_e(G)$ = minimum #colours needed for an edge-colouring.
- **Vertex colouring:** assign colours to vertices so that **adjacent vertices** have different colours.  
  - **$k$-vertex-colourable:** there exists a vertex-colouring using $k$ colours.  
  - **Vertex chromatic number:** $\psi_v(G)$ = minimum #colours needed for a vertex-colouring.
- **Degrees:** $\Delta$ = maximum vertex degree, $\delta$ = minimum vertex degree.
- **Multiplicity (multigraph):** $M$ = maximum number of parallel edges between any two vertices.
___
## Edge colouring

### Lower bound
- **Obvious lower bound:** $\psi_e(G) \ge \Delta$  
  (All edges incident to the same vertex must have distinct colours.)
### Special graph families
- **Bipartite graphs:** if $G$ is bipartite, then  
  $$\psi_e(G)=\Delta.$$
- **Complete graphs $K_n$:**
  - if $n$ is even: $\psi_e(K_n)=\Delta=n-1$
  - if $n$ is odd:  $\psi_e(K_n)=\Delta+1=n$
### Vizing’s theorem (simple graphs)
- For any **simple** graph $G$ (No loops or parallel edges):  
  $$\Delta \le \psi_e(G) \le \Delta+1.$$
- Deciding whether $\psi_e(G)=\Delta$ for an arbitrary graph is **NP-complete**.

### Extension to multigraphs (no loops)
- For graphs without loops (Vizing-type result):  
  $$\Delta \le \psi_e(G) \le \Delta+M.$$
- For any $M$, there exists a multigraph with  
  $$\psi_e(G)=\Delta+M.$$

---

## Vertex colouring

### Complexity / why heuristics matter
- No known polynomial-time algorithm to determine $\psi_v(G)$.
- Deciding whether a graph has a vertex-colouring using **less than $k$ colours** is **NP-complete**.

### General upper bounds
- **Always possible:** any graph is $(\Delta+1)$-vertex-colourable, i.e.  
  $$\psi_v(G) \le \Delta+1.$$
- This can be a *very loose* bound (much larger than the true $\psi_v(G)$).

### Brooks’ theorem (as given in slides)
- If $G$ is **connected**, **not complete**, and $\Delta \ge 3$, then  
  $$G \text{ is } \Delta\text{-vertex-colourable} \quad (\psi_v(G)\le \Delta).$$
> Exam note: many textbooks state Brooks’ theorem with an additional exception for **odd cycles**; your slide version only mentions “not complete”.

---

## A simple greedy heuristic for vertex colouring
Idea: colour vertices one-by-one, always picking the smallest available colour not used by neighbors.

Pseudocode (from slides, paraphrased):
- For each vertex $i=1$ to $n$:
  - Find the smallest colour index $j$ such that no neighbor of $i$ is coloured with $j$.
  - Set $C(i)=j$.
  - Mark colour $j$ as “used” for neighbors.

Notes:
- Time complexity: $O(n^2)$.
- Performance depends heavily on the **vertex ordering**.
- No known poly-time colouring algorithm with **constant** approximation ratio.
- Best known performance ratio mentioned: $O(n/\log n)$ (Johnson).
- If an approximation algorithm with ratio $\le 2$ existed, then optimal colouring would be possible in poly-time (Garey & Johnson).

---

## Application: timetable / scheduling
Model class scheduling as vertex colouring:
- **Vertices:** lectures (classes)
- **Edges:** conflict (“cannot be scheduled at the same time”)
- **colours:** time slots  
So the minimum number of colours ($\psi_v(G)$) corresponds to the shortest time span (minimum #slots) needed.

---

## Critical graphs
- **Critical graph:** $G$ is critical if for every proper subgraph $H$ of $G$,  
  $$\psi_v(H) < \psi_v(G).$$
- **$k$-critical:** $G$ is both **$k$-chromatic** and **critical**.
- Every $k$-chromatic graph contains a $k$-critical subgraph.

Theorem:
- If $G$ is $k$-critical, then  
  $$\delta \ge k-1.$$

Corollary:
- Every $k$-chromatic graph has at least $k$ vertices with degree at least $k-1$.

---

## Hajós’ conjecture (structure inside $k$-chromatic graphs)
- **Edge subdivision:** replace an edge by a path by inserting new vertex/vertices.
- Conjecture (necessary condition when $k\ge 3$):
  - If $G$ is $k$-chromatic, then $G$ contains a subdivision of $K_k$.
- Known result:
  - Dirac proved the case $k=4$:  
    If $G$ is 4-chromatic, then it contains a subdivision of $K_4$.
- General case remains open / very difficult (per slides).

---

## Chromatic polynomial
- **Chromatic polynomial:** $P_k(G)$ = number of vertex colourings of $G$ using $k$ colours.
  - It is a polynomial in $k$.
  - If $k < \psi_v(G)$ then $P_k(G)=0$.

Examples:
- Tree $T_n$ with $n$ vertices:  
  $$P_k(T_n)=k\,(k-1)^{n-1}.$$
- Complete graph $K_n$:  
  $$P_k(K_n)=\frac{k!}{(k-n)!} \quad (\text{for } k\ge n).$$
- Empty graph $\Phi_n$ (no edges):  
  $$P_k(\Phi_n)=k^n.$$

### Deletion–contraction recurrence
If $u$ and $v$ are adjacent in $G$:
$$P_k(G)=P_k(G-(u,v)) - P_k(G\circ (u,v))$$
- $G-(u,v)$: delete edge $(u,v)$
- $G\circ (u,v)$: contract edge $(u,v)$

Alternative form (adds edges first):
$$P_k(G)=P_k(G+(u,v)) + P_k((G+(u,v))\circ (u,v))$$

Computation notes:
- Repeated recursion reduces to combinations of polynomials of edgeless graphs (or complete graphs using the second form).
- If multiple edges appear after contractions, keep only one (for colouring purposes).
- $\psi_v(G)$ is the smallest $k$ such that $P_k(G)>0$.
- Computing $P_k(G)$ is unlikely to be polynomial-time (would imply efficient $\psi_v(G)$).

---

## Cliques vs chromatic number, and triangle-free high-$\chi$ graphs
- In any vertex-colouring, vertices in a **clique** must all get different colours.  
  So a large clique $\Rightarrow$ large $\psi_v(G)$.
- Natural question (Dirac): can a graph have **no triangles** but arbitrarily large chromatic number?

### Mycielski’s construction
Theorem: For every $k\ge 1$, there exists a **triangle-free** graph with chromatic number $k$.

Construction (from $G_k$ to $G_{k+1}$, $k\ge 2$):
- Start with triangle-free $G_k$ with vertices $v_1,\dots,v_n$.
- Add new vertices $u_1,\dots,u_n$ and one extra vertex $v$.
- For each $i$:
  - connect $u_i$ to all neighbors of $v_i$ (in the original $G_k$)
  - connect $u_i$ to the new vertex $v$
Result: $G_{k+1}$ is triangle-free and $(k+1)$-chromatic.

Size fact (slides):
- For $k\ge 2$, this yields a triangle-free $k$-chromatic graph on  
  $$3\cdot 2^{k-2} - 1 \text{ vertices.}$$

---

## Relation to independent sets (canonical colouring)
A $k$-colouring with partition $(V_1,\dots,V_k)$ is **canonical** if:
- $V_1$ is a maximal independent set in $G$
- $V_2$ is a maximal independent set in $G-V_1$
- $V_3$ is a maximal independent set in $G-(V_1\cup V_2)$
- … and so on

Fact:
- If $G$ is $k$-colourable, then it has a canonical $k$-colouring.

---

## Face colouring (planar maps) & beyond
- **Four colour theorem:** 4 colours suffice to colour the faces (regions) of any planar map so that adjacent regions differ.
  - “Region” = a face in a plane embedding of a graph.
- The 1976 proof used extensive computer assistance; shorter/simpler proofs are still of interest.

### Surfaces of genus $g\ge 1$ (Heawood bound)
Heawood showed that for genus $g\ge 1$, the following number of colours suffices:
$$\left\lfloor \frac{7+\sqrt{1+48g}}{2}\right\rfloor$$
- This formula does **not** carry over for $g=0$ (sphere/plane).
- Ringel & Youngs (1968) proved it is also necessary, with two exceptions:
  - sphere/plane, and
  - **Klein bottle**.

Klein bottle note:
- Heawood formula gives 7, but the correct bound is 6.

Historical notes (slides):
- Conjecture dates back to 1840.
- Moebius is cited as the first to propose the four-colour conjecture for the plane.

---

