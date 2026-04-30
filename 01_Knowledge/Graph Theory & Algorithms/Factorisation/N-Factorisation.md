---
tags:
aliases:
created: 2025-12-19 15:52:49
modified: 2026-02-09 14:21:13
visit-later: true
parent:
uid:
---
# N-Factorisation

## Core definitions
- **n-factor**: a **spanning** subgraph of \(G\) where **every vertex has degree \(n\)** (so it’s \(n\)-regular on the same vertex set).
- **n-factorisation**: a **partition of the edge set** \(E(G)\) into **edge-disjoint n-factors** whose union is **all of \(E(G)\)**.

> [!IMPORTANT] 
> Important: the “parts” are **spanning subgraphs** (factors).  


| Concept / Theorem                                     | Application / Question Trigger                                                                                                                                                                                                                                                                                                       | Key Procedure / Computation                                                                                      |
| :---------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| 1-Factor (General Graphs)                             | 1. $\|V\|$ is even (graph doesn't have to be complete)<br>2. Every Node in the factored [[01_Knowledge/Graph Theory & Algorithms/Graph Theory basics#Subgraphs\|spanning subgraph]] must have a degree of 1<br>3. $K_{2n}$ factors into  (2n-1) 1-factors<br>4. If a Graph is 2-connected[^1] and has 1-factor it has at least 2 perfect matching | -  So ($K_{2n}$) but not $K_{2n+1}$<br>![[Obsidian_Management/attachments/Pasted image 20251219161619.png\|350]] |
| 1-Factor Bipartite Graphs                             | 1. $m = n$<br>2. Any regular bipartite graph $K_{n,n}$  is 1-Factorable                                                                                                                                                                                                                                                              | - No one factor if $m \ne n$.<br>- 2-connecteD                                                                   |
| Tutte's Theorem<br>1-Factor $\equiv$ Perfect Matching | - A graph has perfect matching or is 1-factorable **iff** the number of components containing an odd number of vertices is less than the number of vertices we are removing to disconnect the graph. (Applies to all graphs).                                                                                                        | ![[Obsidian_Management/attachments/Pasted image 20251219163113.png\|300]]                                        |
| 2- Factorisation                                      | 1. A spanning subgraph where every vertex has a degree of 2. (Disjoint Cycles)<br>2. All Vertex degrees must be even<br>3. Complete graphs ($K_{2n}$) are not 2 factorable but  $K_{2n-1}$ are 2 factorable (Odd degree)                                                                                                             | ![[Obsidian_Management/attachments/Pasted image 20251219163813.png\|300]]                                        |


| Concept / Theorem                                   | Application / Question Trigger                                               | **Key Procedure / Computation**                                                                                                                                                                                                              |
| :-------------------------------------------------- | :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1-factor** (general graphs)                       | You’re asked for a _perfect matching_                                        | A **1-factor = perfect matching**: a spanning subgraph where every vertex has degree 1. **Necessary condition:** (                                                                                                                           |
| **1-factor (bipartite graphs)**                     | Graph is bipartite and you want a perfect matching                           | A perfect matching requires the two sides to be the same size: (                                                                                                                                                                             |
| **Regular bipartite ⇒ 1-factorable**                | Graph is bipartite and (k)-regular                                           | If a bipartite graph is **(k)-regular**, then it can be decomposed into **(k) edge-disjoint perfect matchings** (so it is **1-factorable**).                                                                                                 |
| **2-connected + 1-factor ⇒ at least two 1-factors** | You already know the graph is 2-connected and has a perfect matching         | Then it **cannot have a unique** perfect matching. So it has **at least two different perfect matchings** (two different 1-factors).                                                                                                         |
| **Tutte’s Theorem** (general graphs)                | You want a correct “if and only if” test for a perfect matching (not just “( | V                                                                                                                                                                                                                                            |
| **2-factor**                                        | You’re asked for “disjoint cycles covering all vertices”                     | A **2-factor** is a spanning subgraph where every vertex has degree 2, i.e. a **disjoint union of cycles** covering all vertices.                                                                                                            |
| **2-factorisation**                                 | You want to split all edges into 2-factors                                   | If (G) is 2-factorable, then **every vertex degree in (G) must be even** (necessary condition). For complete graphs: (K_{2n}) has odd degree ((2n-1)) → **not** 2-factorable; (K_{2n-1}) has even degree ((2n-2)) → **can be** 2-factorable. |

## Complete graph \(K_n\): relations between \(n\), degrees, and edges

## Complete graph $K_n$: relations between $n$, degrees, and edges

- **Vertices:** $|V| = n$
- **Degree of every vertex:** $\deg(v) = n-1$
  - If $n$ is **even** $\Rightarrow$ degrees are **odd**
  - If $n$ is **odd** $\Rightarrow$ degrees are **even**
- **Number of edges:** $|E| = \binom{n}{2} = \frac{n(n-1)}{2}$
  - $|E|$ is **even** iff $n \equiv 0 \text{ or } 1 \pmod 4$
  - $|E|$ is **odd** iff $n \equiv 2 \text{ or } 3 \pmod 4$

## Notes on wording that often causes confusion
- **1-factor** = **a single** perfect matching.
- **1-factorisation** = a **decomposition of all edges** of \(G\) into perfect matchings.
- A factor (like a 1-factor or 2-factor) is always **spanning** (same vertex set as \(G\)).

## 1-Factorisation $\equiv$ Perfect matching

![[Obsidian_Management/attachments/Pasted image 20251219164030.png|500]] ![[Obsidian_Management/attachments/Pasted image 20251219164011.png|500]] 
## Key ideas / theorems (when to use what)

| Concept / Theorem | When it comes up (what to check) | What it means / what to do |
|---|---|---|
| **1-factor** (general graphs) | You’re asked for a *perfect matching* | A **1-factor = perfect matching**: a spanning subgraph where every vertex has degree 1. **Necessary condition:** \(|V|\) is even. (Not sufficient by itself.) |
| **1-factor (bipartite graphs)** | Graph is bipartite and you want a perfect matching | A perfect matching requires the two sides to be the same size: \(|L|=|R|\). (Again: necessary, not always sufficient.) For bipartite graphs, **Hall’s condition** is the standard test (if covered in your course). |
| **Regular bipartite ⇒ 1-factorable** | Graph is bipartite and \(k\)-regular | If a bipartite graph is **\(k\)-regular**, then it can be decomposed into **\(k\) edge-disjoint perfect matchings** (so it is **1-factorable**). |
| **2-connected + 1-factor ⇒ at least two 1-factors** | You already know the graph is 2-connected and has a perfect matching | Then it **cannot have a unique** perfect matching. So it has **at least two different perfect matchings** (two different 1-factors). |
| **Tutte’s Theorem** (general graphs) | You want a correct “if and only if” test for a perfect matching (not just “\(|V|\) even”) | \(G\) has a perfect matching **iff** for every set \(S \subseteq V\), the number of **odd components** of \(G - S\) is \(\le |S|\). |
| **2-factor** | You’re asked for “disjoint cycles covering all vertices” | A **2-factor** is a spanning subgraph where every vertex has degree 2, i.e. a **disjoint union of cycles** covering all vertices. |
| **2-factorisation** | You want to split all edges into 2-factors | If \(G\) is 2-factorable, then **every vertex degree in \(G\) must be even** (necessary condition). For complete graphs: \(K_{2n}\) has odd degree \((2n-1)\) → **not** 2-factorable; \(K_{2n-1}\) has even degree \((2n-2)\) → **can be** 2-factorable. |




[^1]: So it is the minimum number of vertices to remove to cause a disconenction. However it isn't gurantteed. Where as if u only remove any one vertex it wouldn't cause the graph to be disconnected. Is that correct?