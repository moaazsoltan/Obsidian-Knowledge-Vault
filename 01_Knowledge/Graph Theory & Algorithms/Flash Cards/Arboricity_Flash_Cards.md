---
tags:
  - "#flashcards/graphtheory/arboricity_and_dominating_sets"
aliases:
created: 2025-12-17 19:47:08
modified: 2025-12-18 13:56:26
visit-later: true
parent:
uid:
---
## Section: Arboricity and Nash-Williams Theorem

According to the Nash-Williams Theorem, what is the definition of arboricity $A(G)$?
?
Arboricity is the minimum number of forests into which the edges of a graph $G$ can be partitioned.

In the Nash-Williams formula $A(G) = \max_{n} \lceil \frac{e_n}{n - 1} \rceil$, what does the variable $e_n$ represent?
+++
A) The total number of vertices in the graph
B) The number of edges in a spanning tree
C) The maximum number of edges in any subgraph having n vertices
D) The number of forests required to cover the graph
?
C — $e_n$ identifies the density of the most edge-heavy subgraph to determine the "bottleneck" for forest partitioning.

The formula for the arboricity of a complete graph $K_n$ is ==$A(K_n) = \lceil \frac{e}{2} \rceil$== where $e$ is the number of edges.

The arboricity of a complete bipartite graph $K_{m,n}$ is calculated as ==$\lceil \frac{m \cdot n}{m + n - 1} \rceil$==.

To calculate the arboricity of $K_{3,3}$, you divide 9 edges by 5 (total vertices - 1) to get 1.8, which is then ==rounded up to 2== using the ceiling function.

## Section: Independent and Dominating Sets

What is the defining characteristic of an Independent Set in a graph?
?
An independent set is a subset of vertices where no two vertices are adjacent (no two vertices are connected by an edge).

What is a Dominating Set?
?
A dominating set is a subset of vertices such that every vertex not in the subset is adjacent to at least one vertex in the subset.

An independent set is also a dominating set if and only if it is ==maximal==.

The size of the smallest dominating set is called the ==domination number==, denoted as $D(G)$.

Which inequality correctly represents the relationship between the largest independent set size $I(G)$ and the smallest dominating set size $D(G)$?
+++
A) $I(G) \leq D(G)$
B) $I(G) \geq D(G)$
C) $I(G) = D(G) - 1$
D) $D(G) > I(G)$
?
B — Because every maximal independent set is also a dominating set, the maximum size of the former must be greater than or equal to the minimum size of the latter.

## Section: Minimal vs. Minimum Sets

A dominating set is considered ==minimal== if it contains no proper subset that is also a dominating set.

What is the difference between a "minimal" and a "minimum" dominating set?
?
A minimal set is one that cannot be reduced further without losing the domination property; a minimum set is the absolute smallest size possible for that specific graph.

In the graph example with vertices A-F, vertex A is connected to all other vertices. This means the set {A} is a ==minimum dominating set== because its size is the smallest possible ($D(G) = 1$).

In a maximal independent set, every vertex not in the set is ==dominated== by at least one vertex in the set.