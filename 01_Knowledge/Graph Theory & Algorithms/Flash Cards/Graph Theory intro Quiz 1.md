---
tags:
  - "#flashcards/graphtheory/introduction"
aliases: 9e2fe4c0-d266-4dbf-a419-9a42c97c337c
created: 2025-10-12 20:14:47
modified: 2026-02-09 20:58:23
visit-later: true
parent:
sr-due: 2025-11-06
sr-interval: 1
sr-ease: 198
---
## Part 1: Multiple Choice Flashcards

A graph G is formally defined as an ordered triple consisting of...
?
A nonempty set of vertices V, a set of edges E, and an incidence function $\Psi_{G}$.
<!--SR:!2025-11-09,1,135-->

Describe a **simple graph**
?
A graph with no loops and no parallel edges (no two links join the same pair of vertices).
<!--SR:!2025-11-10,1,186-->

A complete graph with 7 vertices, denoted as $K_7$, is a simple graph where...
?
Each pair of distinct vertices is joined by an edge.
<!--SR:!2025-11-10,1,135-->

In a **bipartite graph**, the vertex set V is partitioned into two disjoint sets, X and Y, such that...
?
Every edge connects a vertex in X to a vertex in Y. but no edges connect vertices within the same set.
<!--SR:!2025-11-08,1,155-->

A walk in which all **edges** are distinct is called a...
?
Trail
<!--SR:!2025-11-10,1,186-->

A walk in which all **vertices** are distinct (except possibly the start and end) is called a...
?
Path
<!--SR:!2025-11-10,1,141-->

The entry in the $i$-th row and $j$-th column of an **adjacency matrix** for a simple graph represents...
?
The number of edges joining vertex $v_i$ and vertex $v_j$.
<!--SR:!2025-11-08,2,228-->

The sum of the degrees of all vertices in any graph is equal to...
?
Twice the number of edges, $2|E|$.
<!--SR:!2025-11-08,2,195-->

A subgraph H of a graph G is a **spanning subgraph** if...
?
$V(H) = V(G)$ but contains more edges
<!--SR:!2025-11-10,1,168-->

A graph that can be drawn in a plane such that no two edges intersect except at their endpoints is called a...
?
Planar graph
<!--SR:!2025-11-10,1,168-->

Two graphs are **homeomorphic** if...
?
One can be obtained from the other by subdividing edges with new vertices.
<!--SR:!2025-11-10,1,135-->

In a directed graph (digraph), the **in-degree** of a vertex $v$ is the...
?
Number of edges incident *to* $v$ (incoming).
<!--SR:!2025-11-10,1,168-->

A directed graph where there is a directed path from u to v AND a directed path from v to u for every pair of vertices $(u, v)$ is called...
?
Strongly connected
<!--SR:!2025-11-10,1,168-->

The **diameter** of a graph is defined as...
?
The maximum distance between any two vertices in the graph.
<!--SR:!2025-11-10,1,141-->

What does the matrix entry $A^k(i, j)$ represent, where A is the adjacency matrix of a graph
?
The number of walks of length k from vertex i to vertex j.
<!--SR:!2025-11-10,1,143-->

## Part 2: True/False Flashcards
<!--SR:!2025-11-06,1,206-->

Is it true that there is only one unique way to draw any given graph?
?
False. There are many ways to draw the same graph.
<!--SR:!2025-11-10,1,193-->

In any graph, the number of vertices with an odd degree must be {{even}}.
<!--SR:!2025-11-08,1,173-->

How much does a loop at a vertex contribute to that vertex's degree?
?
A loop contributes 2 to the vertex's degree.
<!--SR:!2025-11-10,1,193-->

A graph is **bipartite** if and only if it contains no {{odd cycles}}.
<!--SR:!2025-11-08,1,173-->

E A path is a type of trail, and a trail is a type of {{walk}}.
<!--SR:!2025-11-08,2,213-->  

If two graphs are isomorphic, they must have the same number of {{vertices and edges}}.
<!--SR:!2025-11-08,1,173-->  

Is it true that if two graphs have the same number of vertices and edges, they must be isomorphic?
?
False. They must also have the same connection structure to be isomorphic.
<!--SR:!2025-11-08,1,173-->

H An **empty graph** is a graph with vertices but {{no edges}}.
<!--SR:!2025-11-08,2,213-->

The graph $K_{3,3}$ is a {{complete bipartite}} graph.
<!--SR:!2025-11-08,1,173-->

A spanning subgraph must contain all the {{vertices}} of the original graph but it doesn't have to contain all {{edges}}.
<!--SR:!2025-11-08,1,173!2025-11-08,1,174-->

The adjacency matrix of any simple, undirected graph is {{symmetric}}.
<!--SR:!2025-11-09,1,153-->

A disconnected graph consists of two or more {{connected components}}.
<!--SR:!2025-11-09,2,193-->  

M The graph $K_5$ is a well-known example of a {{non-planar}} graph.
<!--SR:!2025-11-08,2,213-->

An **induced subgraph** $G-V'$ is formed by deleting the vertices in $V'$ and {{all edges incident to them}}.
<!--SR:!2025-11-09,1,193-->

O In a directed graph, the edge $(u, v)$ is considered {{different from}} the edge $(v, u)$.
<!--SR:!2025-11-08,2,213-->

## Part 3: Short Answer Flashcards

What is the main difference between a planar graph and a plane graph?
?
A **planar graph** *can be drawn* in a plane without edge intersections. A **plane graph** is a specific drawing of a planar graph that *has* no edge intersections.
<!--SR:!2025-11-12,3,208-->

If a graph has 10 edges, what is the sum of the degrees of all its vertices?
?
Twenty. The sum of the degrees is equal to $2 \times |E|$.
<!--SR:!2025-11-08,2,195-->

Define isomorphism in your own words. What key property must it preserve?
?
Isomorphism means two graphs have the exact same structure, just with different labels. It requires a one-to-one mapping of vertices that **preserves adjacency**.
<!--SR:!2025-11-10,1,188-->

What is a k-regular graph?
?
A **k-regular** graph is one where every vertex has the same degree, k.
<!--SR:!2025-11-09,2,206-->

What is the difference between a walk, a trail, and a path?
?
A **walk** is any sequence of vertices and edges.
A **trail** is a walk with no repeated edges.
A **path** is a trail with no repeated vertices.
<!--SR:!2025-11-08,1,208-->

Describe what an underlying simple graph is.
?
It is the graph obtained by deleting all loops and all but one of any parallel edges between the same two vertices.
<!--SR:!2025-11-10,1,208-->

A graph has 5 vertices. Two vertices have a degree of 4, and three have a degree of 2. How many edges does the graph have?
?
7 edges. The sum of degrees is $(2 \times 4) + (3 \times 2) = 14$. The number of edges is half this sum, so $14 / 2 = 7$.
<!--SR:!2025-11-10,1,188-->

What is the difference between a graph being strongly connected and weakly connected?
?
In a digraph, **strongly connected** means there's a directed path from every vertex to every other vertex. **Weakly connected** means its underlying undirected graph is connected.
<!--SR:!2025-11-08,1,161-->

Name two common ways to represent a graph in a computer program.
?
**Adjacency Matrix** and **Adjacency Lists** and Linked Lists
<!--SR:!2025-11-08,2,228-->

What is a cycle in a graph?
?
A **cycle** is a **closed walk** where all vertices are distinct, except for the start and end vertices which are the same.
<!--SR:!2025-11-10,1,148-->

What is the number of connections in a fully connected undirected graph with n nodes (including self connections?)
?
$\frac{n(n-1)}{2}$
<!--SR:!2025-11-08,1,155-->

What is the number of connections in a fully connected directed graph with n nodes (including self connections)?
?
$2\frac{n(n-1)}{2} + n$
<!--SR:!2025-11-10,1,135-->

Induced Subgraph ::: Obtained by deleting vertices in V' and their incident edges.
<!--SR:!2025-11-10,1,143!2025-11-10,1,143-->

A symmetric adjacency Matrix must belong to
?
A Simple, undirected graph
<!--SR:!2025-11-10,1,130-->

**bipartite** is {{a graph that contains contains no odd cycles.}}
<!--SR:!2025-11-08,1,162-->

A that graph consists of two or more connected components is a {{disconnected Graph}}.
<!--SR:!2025-11-08,1,161-->

test question 2 {{tomato}} test question 2
<!--SR:!2025-11-08,1,161-->

A Matrix that shows the number of walks between i to j with n walks for the Adjacency matrix $A$
?
$A^n$ Matrix where A is the adjacency Matrix of a graph
<!--SR:!2025-11-10,1,154-->

