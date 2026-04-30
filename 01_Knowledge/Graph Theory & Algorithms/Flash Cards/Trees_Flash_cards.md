---
tags:
  - "#flashcards/graphtheory/trees"
aliases: f01a6409-afc3-425e-9850-2fd60dd29b55
created: 2025-10-19 18:17:51
modified: 2025-10-19 18:17:51
visit-later: true
parent:
---
                  # Graph Theory – Trees (Flashcards)

## Part 1: Core Definitions

A **tree** is defined as...
?
A connected graph with no cycles (acyclic).
<!--SR:!2025-11-06,1,210-->

A **forest** is defined as...
?
A graph with no cycles (a disjoint union of trees).
<!--SR:!2025-11-10,1,190-->

A **star** is...
?
A tree consisting of one central vertex connected to all other vertices.
<!--SR:!2025-11-08,1,190-->

A **path** is a tree where...
?
Each vertex has degree at most two, forming a simple chain.
<!--SR:!2025-11-06,1,210-->

## Part 2: Properties and Theorems

In any tree \( T = (V, E) \), the relationship between the number of vertices and edges is...
?
\(|V| = |E| + 1\)
<!--SR:!2025-11-08,1,190-->

A connected graph is a **tree** if and only if...
?
Every edge is a cut edge.
<!--SR:!2025-11-10,1,190-->

Removing any edge from a tree will...
?
Disconnect the graph into two smaller trees.
<!--SR:!2025-11-10,1,170-->

A tree with \( n \) vertices always has how many edges?
?
\( n - 1 \)
<!--SR:!2025-11-07,1,190-->

---

## Part 3: Equivalent Conditions of a Tree

For a loop-free undirected graph \( G = (V, E) \), the following are equivalent:
?
1. \( G \) is connected and acyclic.
2. Removing any edge disconnects it.
3. \( |V| = |E| + 1 \) and acyclic.
4. Connected with \( |V| = |E| + 1 \).
5. Adding any missing edge creates exactly one cycle.
<!--SR:!2025-11-07,1,190-->

---

## Part 4: Distances and Centers

The **distance** \( d(u,v) \) between vertices \( u \) and \( v \) is...
?
The length of the shortest path connecting them.
<!--SR:!2025-11-08,1,170-->

The **eccentricity** $( \varepsilon(u) )$ of a vertex is...
?
The maximum distance from that vertex to any other vertex.
<!--SR:!2025-11-08,1,190-->

The **radius** of a graph is...
?
The minimum eccentricity among all vertices.
<!--SR:!2025-11-08,1,190-->

The **diameter** of a graph is...
?
The maximum eccentricity among all vertices.
<!--SR:!2025-11-06,1,214-->

The **center** of a tree is...
?
The subgraph induced by vertices with minimum eccentricity (either a vertex or an edge).
<!--SR:!2025-11-08,1,190-->

---

## Part 5: Branches and Centroids

A **branch** at a node \( u \) is...
?
A subtree containing \( u \) as an endpoint.
<!--SR:!2025-11-07,1,190-->

The **number of branches** at a node equals...
?
The degree of that node.
<!--SR:!2025-11-06,1,230-->

The **weight** at a node \( u \) is...
?
The maximum number of edges in any branch at \( u \).
<!--SR:!2025-11-10,1,190-->

A **centroid** is defined as...
?
A node (or pair of adjacent nodes) with the minimum weight.
<!--SR:!2025-11-06,1,210-->

The centroid of a tree is always...
?
A vertex or an edge.
<!--SR:!2025-11-10,1,210-->

---

## Part 6: Rooted and Ordered Trees

A **directed tree** has edges that...
?
Are directed from parent to child.
<!--SR:!2025-11-07,1,190-->

In a **rooted tree**, the root is...
?
A vertex with indegree 0 from which all other vertices are reachable.
<!--SR:!2025-11-06,1,210-->

The **level** of a vertex is...
?
Its distance from the root + 1.
<!--SR:!2025-11-07,1,190-->

The **height** of a rooted tree is...
?
The maximum level in the tree.
<!--SR:!2025-11-10,1,190-->

An **ordered tree** is...
?
A directed tree where children of each vertex have a specific order.
<!--SR:!2025-11-10,1,190-->

A **binary tree** is...
?
An ordered tree where each node has at most two children (left and right).
<!--SR:!2025-11-10,1,190-->

A **complete binary tree** is...
?
A binary tree where every vertex has either two children or none.
<!--SR:!2025-11-10,1,170-->

A **balanced complete binary tree** is...
?
A complete binary tree where all leaves are on the same level.
<!--SR:!2025-11-08,1,190-->

A **complete binary tree of height h** has...
?
\( 2^h - 1 \) vertices.
<!--SR:!2025-11-06,1,210-->

A **complete N-ary tree of height h** has...
?
\((N^h - 1) / (N - 1)\) vertices.
<!--SR:!2025-11-06,1,214-->

---

## Part 7: Cut Concepts

A **cut edge** (or bridge) is...
?
An edge whose removal disconnects the graph.
<!--SR:!2025-11-10,1,170-->

A **cut vertex** is...
?
A vertex whose removal disconnects the graph into separate components.
<!--SR:!2025-11-10,1,210-->

An **edge cut [S, S’]** is...
?
The set of edges that connect vertices in S to vertices in S’.
<!--SR:!2025-11-08,1,210-->

A **bond** is...
?
A minimal nonempty edge cut that disconnects the graph.
<!--SR:!2025-11-10,1,190-->

A **contraction** of edge \( e = (u, v) \) means...
?
Replacing \( u \) and \( v \) with a single vertex, merging their incident edges (except \( e \)).
<!--SR:!2025-11-07,1,194-->

---

## Part 8: Enumeration of Trees

How many labeled trees exist on \( n \) vertices?
?
$( n^{n-2} )$ — this is **Cayley’s Formula**.
<!--SR:!2025-11-10,1,190-->

For \( n = 4 \), how many distinct trees exist?
?
16 (4 stars + 12 paths).
<!--SR:!2025-11-10,1,150-->

---

## Part 9: Spanning and Minimum Spanning Trees

A **spanning tree** of a graph is...
?
A subgraph that includes all vertices and is a tree.
<!--SR:!2025-11-10,1,170-->

The **minimum spanning tree (MST)** problem is...
?
Finding a spanning tree with minimum total edge weight.
<!--SR:!2025-11-08,1,170-->

Two classic algorithms to find MSTs are...
?
Kruskal’s Algorithm and Prim’s Algorithm.
<!--SR:!2025-11-06,1,210-->

---

## Part 10: Kruskal’s Algorithm

Kruskal’s Algorithm process:
?
1. Sort edges by increasing weight.
2. Add the smallest edge that doesn’t form a cycle.
3. Repeat until all vertices are connected.
<!--SR:!2025-11-10,1,190-->

---

## Part 11: Prim’s Algorithm

Prim’s Algorithm process:
?
1. Start from any vertex.
2. Add the smallest edge connecting the tree to a new vertex.
3. Repeat until all vertices are included.
<!--SR:!2025-11-10,1,190-->

---

## Part 12: Directed Minimum Spanning Tree (Chu–Liu/Edmonds)

The **directed MST problem** involves finding...
?
A minimum-cost rooted directed spanning tree.
<!--SR:!2025-11-07,1,194-->

Steps of **Chu–Liu/Edmonds Algorithm**:
?
1. Remove arcs entering the root.
2. For each node, pick the smallest incoming arc.
3. If a cycle forms → contract it into a pseudo-node.
4. Adjust edge costs and repeat.
5. Expand pseudo-nodes back to original nodes.
<!--SR:!2025-11-07,1,190-->

---

## Part 13: Steiner Tree

The **Steiner Tree problem** asks for...
?
A minimum-weight tree spanning only a specified subset $( V' \subset V)$ of vertices.
<!--SR:!2025-11-10,1,170-->

Is the Steiner Tree problem efficiently solvable?
?
No — it’s NP-hard (no known efficient algorithm).
<!--SR:!2025-11-06,1,210-->

---

## Part 14: Tree Applications – Branch and Bound

The **Branch and Bound** method uses a tree to...
?
Explore all possible solutions to optimisation problems efficiently by pruning infeasible or low-value branches.
<!--SR:!2025-11-06,1,210-->

In the **Knapsack problem**, branch and bound is used to...
?
Maximize total value without exceeding the weight constraint by representing partial solutions as nodes in a tree.
<!--SR:!2025-11-10,1,190-->
