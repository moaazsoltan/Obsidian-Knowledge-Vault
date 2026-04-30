---
tags:
aliases:
created: 2025-12-20 23:50:59
modified: 2026-02-09 20:58:22
visit-later: true
parent:
uid:
---
# Matchings — Midterm Summary (Obsidian)

> Based on your slides: *Matchings* :contentReference[oaicite:0]{index=0}

## Definitions & terminology (read this first)

- **Matching** in a graph $G=(V,E)$: a set of edges $M \subseteq E$ such that **no two edges in $M$ share an endpoint** (i.e., no two edges are adjacent). (slide p.2)
- **Matched / covered vertex**: a vertex that is an endpoint of some edge in $M$.
- **Free (unmatched) vertex**: a vertex that is **not** an endpoint of any edge in $M$. (slide p.10)
- **Maximum-cardinality matching**: a matching with the **largest number of edges** possible (maximize $|M|$). (slide p.3)
- **Perfect matching**: a matching where **every vertex is covered** (each vertex is an endpoint of an edge of $M$). (slide p.3–5)
- **Bipartite graph**: vertices split into $(V_1, V_2)$ and edges go only between the sides.
- **Complete matching of $V'$ into $V''$** (bipartite): a matching $M$ such that **every vertex of $V'$** is an endpoint of some edge in $M$. (slide p.4)
- **Weighted matching**: edges have weights.
  - **Maximum-weight matching** maximizes the **sum of weights** in $M$. (slide p.4)

---

## Core ideas

### 1) Perfect matching: condition (general graphs)
A necessary and sufficient condition for a graph $G(V,E)$ to have a perfect matching: (slide p.5)

$$
\Phi(G - V') \le |V'| \quad \text{for all } V' \subset V
$$

- $\Phi(G - V')$ = the **number of components** of $(G - V')$ that contain an **odd** number of vertices.
- Interpretation you should remember:  
  “After removing any set $V'$, you can’t create ‘too many’ odd components compared to $|V'|$.”

Also from slides: if a perfect matching exists, it’s automatically a **maximum-cardinality matching**. (slide p.3)

---

## Bipartite maximum-cardinality matching via flow

### Construction (very exam-friendly)
Given bipartite $G=(V,E)$ with $(V_1,V_2)$: (slide p.7)
1. Direct each edge from $V_1 \to V_2$
2. Add **source** $x$, edges $x \to u$ for all $u \in V_1$
3. Add **sink** $y$, edges $v \to y$ for all $v \in V_2$
4. Capacity $c(u,v)=1$ for every directed edge.

### Key fact
A **maximum flow** from $x$ to $y$ gives a **maximum-cardinality matching**:
- Edges $(u,v)$ between $V_1$ and $V_2$ that carry **1 unit of flow** are the matching edges. (slide p.9)
- Reason idea: any matching of size $k$ corresponds to a flow of value $k$ using paths $x \to u \to v \to y$. (slide p.9)

---

## General graphs: augmenting paths idea

### Alternating path / augmenting path
- **Alternating path (w.r.t. $M$)**: a simple path whose edges alternate:
  - edge in $M$, then edge not in $M$, then in $M$, ... (slide p.10)
- **Augmenting path (w.r.t. $M$)**: an alternating path that starts and ends at **free vertices**. (slide p.10)

### Why augmenting paths matter
If there is an augmenting path $P$, you can create a new matching $M'$ with: (slide p.11)

$$
|M'| = |M| + 1
$$

by **flipping** edges along $P$:
- edges of $P$ that were in $M$ are removed
- edges of $P$ not in $M$ are added

### Theorem (memorize)
There is an $M$-augmenting path **iff** $M$ is **not** maximum-cardinality. (slide p.13)

### Algorithm skeleton
1. Start with any matching (even empty). (slide p.13)
2. While you can find an augmenting path, augment.
3. When none exist, current matching is maximum. (slide p.13–14)

---

## MAPS (M-augmenting path search) + Edmonds ideas

### Search tree $T$
- Root $T$ at a **free vertex** $v$. Root is labeled **outer**. (slide p.15)
- Paths in $T$ are alternating paths.
- Vertices in the tree get labels alternating **outer / inner**. (slide p.15)

### MAPS: what can happen (big picture)
The slides say there are exits A, B, H; only **A** gives an augmenting path. (slide p.15)

- **Exit A**: you reach a **free, unlabeled** vertex → you found an augmenting path. (slide p.16)
- **Exit H**: the tree cannot be extended → you built a **Hungarian tree** (no augmenting path from this root). Remove $T$ and continue in $G - T$. (slide p.17)
- **Exit B**: you detect an **odd-length cycle** → this is where **blossoms** happen. (slide p.18–19)

### Odd cycles & blossom shrinking
- If during search you reach a vertex already labeled **outer**, you found an **odd-length cycle**. (slide p.18)
- Odd cycles create ambiguity for alternating path search → fix by **shrinking the odd cycle** into a single super-vertex called a **blossom**. (slide p.19)
- Label the new blossom vertex as **outer**, and continue MAPS on the shrunk graph. (slide p.19)

### Expanding blossoms (after you find a path)
- If an alternating path in the shrunk graph uses blossoms, you **expand** them back by “interpolating the even-length side” of each odd cycle into the path, repeating until no blossoms remain. (slide p.20)

---

## “If you see this on the exam…” quick triggers

- **Bipartite + maximum matching** → build the **flow network** (source/sink, capacity 1), run max flow, read matching from unit-flow edges. (slides p.7–9)
- **General graph + maximum matching** → talk about **augmenting paths**; if odd cycles show up, mention **Edmonds / blossom shrinking**. (slides p.10–20)
- **Perfect matching existence** → use the **odd component condition** $\Phi(G-V') \le |V'|$. (slide p.5)

---

## Mini self-check (1 minute)
Try to answer without looking:
1. What’s the difference between **alternating path** and **augmenting path**?
2. In the bipartite-flow method, why are capacities set to **1**?
3. Why do **odd cycles** break the simple augmenting-path search, and what’s the “fix word”? (one word)

---

## Flashcard-style lines (optional)
- Matching = set of edges with no shared endpoints.
- Augmenting path ⇒ flip edges ⇒ matching size +1.
- No augmenting path ⇔ matching is maximum.
- Bipartite max matching ⇔ max flow in unit-capacity construction.
- Odd cycle during search ⇒ blossom ⇒ shrink ⇒ continue.
