---
tags:
aliases:
created: 2025-12-19 15:53:16
modified: 2026-02-09 14:21:13
visit-later: true
parent:
uid:
---
# Arboricity

| Concept / Theorem                                     | Application / Question Trigger                                                                                                                                                                                                                                                                                                                                                                      | Key Procedure / Computation                                                                                                      |
| :---------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| Forest                                                | - Graph with no cycles (acyclic)<br>- A single forest is one or more **disjoint trees**<br>                                                                                                                                                                                                                                                                                                         | - **no cycles” is the defining property of a forest.**                                                                           |
| Arboricity                                            | - A measure of how dense a graph is with respect to its cyclical structure.<br>- Minimum number of forests into which a graph can be partitioned.<br>- Definition: Minimum number of edge-disjoint spanning forests into which G can be decomposed<br>- A spanning tree: no cycles + every vertex included. <br>- Edge Disjoint: Do not reuse the same edges for a different forest arrangement<br> | ![[Obsidian_Management/attachments/Pasted image 20251219171358.png\|300]]                                                        |
| Nash-Williams Arboricity Formula                      | - Complete Graph $K_n$ $\to$ $\frac{n}{2}$<br>- Complete Bipartite Graph $K_{m,n}$ $\to$ $\frac{mn}{m+n-1}$                                                                                                                                                                                                                                                                                         | Ceiling computations                                                                                                             |
| Nash-Williams Arboricity Formula (non-tirivial Graph) | Non-Trivial Graph => $max_n \tfrac{e_n}{n-1}$ where<br>- $e_n$: Maximum number of edges in any subgraph of G having n vertices<br>- n: Number of vertices in the [[01_Knowledge/Graph Theory & Algorithms/Graph Theory basics#Subgraphs\|subgraph]]                                                                                                                                                              | $\max_{H \subseteq G,\ \|V(H)\| \ge 2}\left\lceil \frac{\|E(H)\|}{\|V(H)\| - 1} \right\rceil$<br>- H: Subgraph<br>- G: Maingraph |

## Arboricity examples
Arboricity = 1 -> Graph is itself a forest (no cycles)
Arboricity = 2  ->

### $K_5$ Graph

![[Obsidian_Management/attachments/Pasted image 20251219192711.png|250]]![[Obsidian_Management/attachments/Pasted image 20251219192847.png|250]]![[Obsidian_Management/attachments/Pasted image 20251219192735.png|250]]![[Obsidian_Management/attachments/Pasted image 20251219192744.png|250]]![[Obsidian_Management/attachments/Pasted image 20251219192910.png|250]]

