---
tags:
aliases:
created: 2025-12-06 13:53:32
modified: 2025-12-14 22:50:46
visit-later: true
parent:
uid:
---
# Matching

## Matching
Matchin gof a graph is any subet of edges such that no two elements of M are adjacent.

## Maximum Cardinality Matching
A matching taht contains a maximum number of edges possible

## Perfect matching
A matching where every vertex of the graph is an end point of an edge in matching
- Not every graph can contain a perfect matching
- Perfect matching == Maximum-cardinality matching

### Properties
- Every vertex is the end point of an edge
- If perfect matching eists then a maximum cardinality algorithm will find perfect matching
- Necessary conditions
	-Theorem: A graph has a perfect matching iff # of components  $<=$ the size of the subset (number of vertices)

## Free Vertex
A free vertex is a vertex if it is not an end-point of any element of M.

## Alternating Path
A simple path in G whose edges alternately belong to M and to (E-M) (unmatched or "free" edges) 

## Augmenting Path
An alternating path between two free Vertices

### Obtaining M' from Augment path
If G contains an augmenting path P then matching M' can be found such that $M^{'} = |M| +1$ by reversing the roles of edges.
> This maximises Cardinality Matching. Can be done iteratively until max cardinality is found



## Bipartite Graph Matching
- **Complete matching of $V'$ into $V''$:** $V'$ is fully covered. $V''$ might have leftovers.
	- If M a Complete Matching then it is also a maximum cardinality matching
- **Perfect Matching:** $V'$ is fully covered **AND** $V''$ is fully covered.
- **Is it always possible?** No. As your slides state, "Every graph may not contain a perfect matching"3
> Complete matching $=/=$ Complete Bipartite Graph


## Weighted Graph
In a weight graph a maximum-weight matching is a matching where the sum of edge weights is maximum

## Perfect Matching condition
