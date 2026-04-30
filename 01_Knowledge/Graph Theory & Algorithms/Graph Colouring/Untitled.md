---
tags:
  - flashcards/graphtheory/graph_colouring
aliases:
created: 2025-12-21 15:48:56
modified: 2026-02-09 20:58:26
visit-later: true
parent:
uid:
---
## Section: Core Definitions & Notation

In edge colouring, what does it mean for two edges to be adjacent?
?
They share a common endpoint (vertex), so they cannot receive the same colour.
<!--SR:!2025-12-22,1,230-->

In vertex colouring, what does it mean for two vertices to be adjacent?
?
They are connected by an edge, so they cannot receive the same colour.

A graph is ==$k$-edge-colourable== if it has an edge colouring that uses $k$ colours.
<!--SR:!2025-12-22,1,230-->

The minimum number of colours needed for an edge colouring is the ==edge chromatic number (index) $\psi_e(G)$==.

A graph is ==$k$-vertex-colourable== if it has a vertex colouring that uses $k$ colours.

The minimum number of colours needed for a vertex colouring is the ==vertex chromatic number $\psi_v(G)$==.

In notation, $\Delta$ denotes the ==maximum vertex degree==.
<!--SR:!2025-12-22,1,230-->

In notation, $\delta$ denotes the ==minimum vertex degree==.

In a multigraph, $M$ denotes the ==maximum number of parallel edges between any two vertices==.


## Section: Edge Colouring — Bounds & Theorems

Why must $\psi_e(G) \ge \Delta$ for any graph $G$?
?
All edges incident to a maximum-degree vertex must have distinct colours, requiring at least $\Delta$ colours.

For a bipartite graph $G$, what is $\psi_e(G)$ in terms of $\Delta$?
?
$\psi_e(G)=\Delta$.

For the complete graph $K_n$, what is $\psi_e(K_n)$ when $n$ is even?
?
$\psi_e(K_n)=\Delta=n-1$.

For the complete graph $K_n$, what is $\psi_e(K_n)$ when $n$ is odd?
?
$\psi_e(K_n)=\Delta+1=n$.
<!--SR:!2025-12-22,1,230-->

Vizing’s theorem for simple graphs states: $\Delta \le \psi_e(G) \le \Delta+1$.
<!--SR:!2025-12-22,1,230-->

Which statement is Vizing’s theorem for simple graphs?
+++  
A) $\psi_e(G)=\Delta$ for all graphs  
B) $\Delta \le \psi_e(G) \le \Delta+1$ for all simple graphs  
C) $\psi_e(G)=\Delta+M$ for all multigraphs  
D) $\psi_e(G) \le \Delta-1$ for simple graphs  
?  
B — For simple graphs, the edge chromatic number is either $\Delta$ or $\Delta+1$.

What decision problem about edge colouring is NP-complete (per the notes)?
?
Given a graph $G$, deciding whether $\psi_e(G)=\Delta$ (i.e., whether it is Class 1) is NP-complete.

For loopless multigraphs, what is the Vizing-type upper bound on $\psi_e(G)$?
?
$\Delta \le \psi_e(G) \le \Delta+M$.
<!--SR:!2025-12-22,1,230-->

In the multigraph extension (no loops), the upper bound is ==$\psi_e(G)\le \Delta+M$==.

What does it mean that the multigraph bound can be “tight”?
?
For any $M$, there exists a multigraph with $\psi_e(G)=\Delta+M$, so you cannot generally improve the bound.
<!--SR:!2025-12-22,1,230-->

Which is a correct lower bound for edge colouring?
+++  
A) $\psi_e(G) \ge \delta$  
B) $\psi_e(G) \ge \Delta$  
C) $\psi_e(G) \ge \Delta+1$  
D) $\psi_e(G) \ge M$  
?  
B — All edges incident to a max-degree vertex must use distinct colours.


## Section: Vertex Colouring — Complexity & Upper Bounds

Why are heuristics commonly used for vertex colouring?
?
Because there is no known polynomial-time algorithm to compute $\psi_v(G)$ in general, and relevant decision versions are NP-complete.

The decision problem “Does $G$ have a vertex colouring using fewer than $k$ colours?” is ==NP-complete==.
<!--SR:!2025-12-22,1,230-->

What is a universal upper bound on $\psi_v(G)$ in terms of $\Delta$?
?
$\psi_v(G)\le \Delta+1$.

Every graph is ==$(\Delta+1)$-vertex-colourable==.

What does Brooks’ theorem (as stated in the slides/notes) guarantee?
?
If $G$ is connected, not complete, and $\Delta\ge 3$, then $G$ is $\Delta$-vertex-colourable (so $\psi_v(G)\le \Delta$).

Which condition set matches the Brooks’ theorem version in the notes?
+++
A) $G$ is bipartite
B) $G$ is connected, not complete, and $\Delta\ge 3$
C) $G$ is planar
D) $G$ is a tree
?
B — Under these conditions, $\psi_v(G)\le \Delta$ (as given in the slides).
<!--SR:!2025-12-22,1,230-->

In many textbooks, Brooks’ theorem also mentions an exception for ==odd cycles== (note: the slide version in the notes omits this).


## Section: Greedy Vertex Colouring Heuristic

What is the core rule of the greedy vertex-colouring heuristic?
?
Process vertices in some order; for each vertex, assign the smallest-index colour not used by its already-coloured neighbors.

In the greedy heuristic, the next vertex gets the ==smallest available colour not used by its neighbours==.
<!--SR:!2025-12-22,1,230-->

What is the time complexity stated for the simple greedy colouring algorithm in the notes?
?
$O(n^2)$.
<!--SR:!2025-12-22,1,230-->

The simple greedy colouring heuristic (as stated) runs in ==$O(n^2)$== time.

Why does vertex ordering matter for greedy colouring?
?
Because greedy decisions are local; different orders can cause early colour choices that force extra colours later.
<!--SR:!2025-12-22,1,230-->

Which factor most strongly affects greedy colouring performance?
+++
A) Whether $G$ is connected
B) The vertex ordering used
C) Whether $G$ has a chromatic polynomial
D) Whether $G$ is a multigraph
?
B — The number of colours used by greedy can vary a lot with the vertex order.
<!--SR:!2025-12-22,1,230-->

What approximation guarantee status is mentioned for polynomial-time colouring algorithms?
?
No known polynomial-time algorithm achieves a constant approximation ratio for general graph colouring.
<!--SR:!2025-12-22,1,230-->

The notes state: no known poly-time colouring algorithm has a ==constant== approximation ratio.
<!--SR:!2025-12-22,1,230-->

Which performance ratio is mentioned as “best known” in the notes (Johnson)?
+++  
A) $O(\log n)$  
B) $O(n)$  
C) $O(n/\log n)$  
D) $O(1)$  
?  
C — The notes mention a ratio $O(n/\log n)$ (Johnson).

According to the notes, if a poly-time approximation ratio $\le 2$ existed for colouring, what would follow?
?
It would imply optimal colouring could be done in polynomial time (as attributed to Garey & Johnson in the notes).

If a poly-time approximation algorithm with ratio $\le 2$ existed, then ==optimal colouring would be possible in poly-time== (per Garey & Johnson in the notes).
<!--SR:!2025-12-22,1,230-->


## Section: Application — Timetabling / Scheduling Model

In the scheduling (timetable) model, what do vertices represent?
?
Lectures/classes.
<!--SR:!2025-12-22,1,230-->

In the scheduling model, what do edges represent?
?
A conflict: two lectures that cannot be scheduled at the same time.

In the scheduling model, what do colours represent?
?
Time slots.
<!--SR:!2025-12-22,1,230-->

In the scheduling model, $\psi_v(G)$ corresponds to the ==minimum number of time slots== needed.


## Section: Critical Graphs

What is a critical graph (for vertex colouring)?
?
A graph $G$ is critical if every proper subgraph $H$ has strictly smaller chromatic number: $\psi_v(H) < \psi_v(G)$.
<!--SR:!2025-12-22,1,230-->

A graph is ==$k$-critical== if it is $k$-chromatic and critical.

What key containment fact relates $k$-chromatic graphs and critical graphs?
?
Every $k$-chromatic graph contains a $k$-critical subgraph.
<!--SR:!2025-12-22,1,230-->

Every $k$-chromatic graph contains a ==$k$-critical subgraph==.

State the theorem about minimum degree in a $k$-critical graph.
?
If $G$ is $k$-critical, then $\delta \ge k-1$.
<!--SR:!2025-12-22,1,230-->

If $G$ is $k$-critical, then ==$\delta \ge k-1$==.

What is the corollary about degrees in any $k$-chromatic graph?
?
Every $k$-chromatic graph has at least $k$ vertices with degree at least $k-1$.

Which statement is a correct corollary of $\delta \ge k-1$ for $k$-critical subgraphs?
+++  
A) Every $k$-chromatic graph is regular  
B) Every $k$-chromatic graph has at least $k$ vertices of degree $\ge k-1$  
C) Every $k$-chromatic graph is bipartite  
D) Every $k$-chromatic graph has exactly $k$ vertices  
?  
B — A $k$-critical subgraph forces at least $k$ vertices to have degree at least $k-1$ in the original graph.


## Section: Hajós’ Conjecture & Subdivisions

What is an edge subdivision?
?
Replacing an edge by a path by inserting one or more new vertices along it.

An edge subdivision replaces an edge by a ==path with new vertices inserted==.

State Hajós’ conjecture (necessary condition) as given.
?
For $k\ge 3$, if $G$ is $k$-chromatic, then $G$ contains a subdivision of $K_k$.
<!--SR:!2025-12-22,1,230-->

Hajós’ conjecture says a $k$-chromatic graph contains a subdivision of ==$K_k$== (for $k\ge 3$).

What is the known proven case mentioned (Dirac)?
?
Dirac proved the case $k=4$: every 4-chromatic graph contains a subdivision of $K_4$.

Dirac proved the case $k=4$: every 4-chromatic graph contains a subdivision of ==$K_4$==.


## Section: Chromatic Polynomial

What does $P_k(G)$ represent?
?
The number of proper vertex colourings of $G$ using $k$ colours (and it is a polynomial in $k$).

$P_k(G)$ is the ==chromatic polynomial== (number of $k$-colourings as a function of $k$).
<!--SR:!2025-12-22,1,230-->

What is $P_k(G)$ when $k < \psi_v(G)$?
?
$P_k(G)=0$.

If $k < \psi_v(G)$ then ==$P_k(G)=0$==.

What is the chromatic polynomial of a tree $T_n$ with $n$ vertices?
?
$P_k(T_n)=k\,(k-1)^{n-1}$.
<!--SR:!2025-12-22,1,230-->

For a tree $T_n$, $P_k(T_n)= ==k\,(k-1)^{n-1}==$.
<!--SR:!2025-12-22,1,230-->

What is the chromatic polynomial of an empty graph $\Phi_n$ (no edges)?
?
$P_k(\Phi_n)=k^n$.

For the empty graph $\Phi_n$, $P_k(\Phi_n)= ==k^n==$.

What is the chromatic polynomial of $K_n$ (for $k\ge n$) as given?
?
$P_k(K_n)=\dfrac{k!}{(k-n)!}$.

For $K_n$, $P_k(K_n)= ==\dfrac{k!}{(k-n)!}==$ (for $k\ge n$).
<!--SR:!2025-12-22,1,230-->

State the deletion–contraction recurrence (for adjacent $u,v$).
?
$P_k(G)=P_k(G-(u,v)) - P_k(G\circ (u,v))$ where $G-(u,v)$ deletes the edge and $G\circ(u,v)$ contracts it.
<!--SR:!2025-12-22,1,230-->

Deletion–contraction: $P_k(G)= ==P_k(G-(u,v)) - P_k(G\circ (u,v))==$.

What do $G-(u,v)$ and $G\circ(u,v)$ mean in deletion–contraction?
?
$G-(u,v)$: delete edge $(u,v)$.
$G\circ(u,v)$: contract edge $(u,v)$ (merge its endpoints).
<!--SR:!2025-12-22,1,230-->

Which is the “add edge first” alternative recurrence in the notes?
+++  
A) $P_k(G)=P_k(G-(u,v)) + P_k(G\circ(u,v))$  
B) $P_k(G)=P_k(G+(u,v)) + P_k((G+(u,v))\circ(u,v))$  
C) $P_k(G)=k\cdot P_{k-1}(G)$  
D) $P_k(G)=P_k(G)^2$  
?  
B — The notes give the alternative form that starts by adding the edge.

After contractions, what should you do if multiple edges appear between two vertices (for colouring purposes)?
?
Keep only one (parallel edges don’t change proper vertex-colourability constraints beyond adjacency).

When contractions create multiple edges, you ==keep only one== for colouring purposes.

How can $\psi_v(G)$ be read from the chromatic polynomial?
?
$\psi_v(G)$ is the smallest $k$ such that $P_k(G)>0$.
<!--SR:!2025-12-22,1,230-->

$\psi_v(G)$ is the smallest $k$ with ==$P_k(G)>0$==.

Why is computing $P_k(G)$ considered unlikely to be polynomial-time (per the notes)?
?
Because an efficient method for $P_k(G)$ would imply an efficient method for $\psi_v(G)$, which is believed intractable (NP-hard/NP-complete related).
<!--SR:!2025-12-22,1,230-->


## Section: Cliques, Triangle-Free Graphs, and Mycielski

Why does a large clique force a large chromatic number?
?
All vertices in a clique are pairwise adjacent, so they must all get different colours in any proper colouring.

In any proper colouring, vertices in a clique must have ==distinct colours==.

What question (attributed to Dirac in the notes) motivates Mycielski’s construction?
?
Can a graph have no triangles (triangle-free) but arbitrarily large chromatic number?

Mycielski’s theorem: for every $k\ge 1$, there exists a ==triangle-free== graph with chromatic number $k$.

What does Mycielski’s construction achieve when transforming $G_k$ to $G_{k+1}$?
?
It produces a new graph that remains triangle-free but increases the chromatic number by 1.

In Mycielski’s step, what are the new vertices added (in terms of $v_1,\dots,v_n$ of $G_k$)?
?
Add $u_1,\dots,u_n$ plus one extra vertex $v$.
<!--SR:!2025-12-22,1,230-->

Mycielski adds vertices ==$u_1,\dots,u_n$== and an extra vertex $v$.

In Mycielski’s construction, how are edges added involving each $u_i$?
?
Connect $u_i$ to all neighbors of $v_i$ in the original $G_k$, and connect $u_i$ to the new vertex $v$.

Which description matches Mycielski’s key edge rule for $u_i$?
+++  
A) Connect $u_i$ only to $v_i$  
B) Connect $u_i$ to all vertices (make it universal)  
C) Connect $u_i$ to all neighbors of $v_i$ (in $G_k$) and also to the new vertex $v$  
D) Connect $u_i$ only to other $u_j$  
?  
C — That rule preserves triangle-freeness while increasing chromatic number.

According to the notes, for $k\ge 2$, the construction yields a triangle-free $k$-chromatic graph on ==$3\cdot 2^{k-2}-1$== vertices.


## Section: Canonical Colouring & Independent Sets

What is a canonical $k$-colouring (in terms of partition $V_1,\dots,V_k$)?
?
$V_1$ is a maximal independent set in $G$; $V_2$ is a maximal independent set in $G-V_1$; $V_3$ is maximal independent in $G-(V_1\cup V_2)$; and so on.
<!--SR:!2025-12-22,1,230-->

In a canonical colouring, each colour class $V_i$ is a ==maximal independent set== in the remaining graph.

What existence fact about canonical colourings is stated?
?
If $G$ is $k$-colourable, then it has a canonical $k$-colouring.


## Section: Face Colouring & Colouring on Surfaces

The four colour theorem states that ==4== colours suffice to colour the faces of any planar map so adjacent regions differ.
<!--SR:!2025-12-22,1,230-->

In map/face colouring, what is a “region” (as used in the notes)?
?
A face in a plane embedding of a graph.

What is notable about the 1976 proof of the four colour theorem (as stated)?
?
It used extensive computer assistance; simpler proofs are still of interest.
<!--SR:!2025-12-22,1,230-->

For genus $g\ge 1$, the Heawood bound is $\left\lfloor ==\dfrac{7+\sqrt{1+48g}}{2}== \right\rfloor$.

What does “genus $g$” refer to in this context?
?
A measure of how many “handles” a surface has; used to generalize colouring bounds beyond the plane/sphere.

Why does the Heawood formula not “carry over” to $g=0$?
?
Because the plane/sphere case is exceptional: the correct bound is given by the four colour theorem rather than the Heawood expression.
<!--SR:!2025-12-22,1,230-->

Ringel & Youngs (1968) proved the Heawood bound is necessary for $g\ge 1$, with exceptions including the ==Klein bottle== (and the sphere/plane).

For the Klein bottle, the Heawood formula gives 7, but the correct bound is ==6==.

Historically, the four-colour conjecture for the plane is dated to ==1840== in the notes.
<!--SR:!2025-12-22,1,230-->

The notes cite ==Moebius== as the first to propose the four-colour conjecture for the plane.



