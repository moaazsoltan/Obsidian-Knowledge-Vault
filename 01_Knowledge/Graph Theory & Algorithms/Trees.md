---
tags:
aliases: b683fb30-b467-4d39-a0d4-b45ea47b8599
created: 2025-10-19 18:03:50
modified: 2026-02-09 14:21:13
visit-later: true
parent:
---
# `= this.file.name`
## Properties
- **Tree**: A connected graph with no cycle (acylic)
- **Forest**: a graph with no cycle
- **Paths** are trees.
- **Star**: A tree consisting of one vertex adjacent to all the others.
![[Obsidian_Management/attachments/Pasted image 20251026164601.png]]
### Examples

## ## Trees as Models

**Trees are used in many applications:** analysis of algorithms, compilation of algebraic expressions, theoretical models of computation, etc.

- Search trees
- Abstract models: sort techniques like heapsort
- Computer Networks

## Number of Edges

**Theorem:** In every tree $T = (V, E)$,
$$|V| = |E| + 1$$
### Proof by induction
> **Induction** start with the basic rule. Prove theorem is true for K and K+ 1. Inductive case.

**Proof:** by induction on number of edges
- If $|E| = 0$ then the tree consists of a single isolated vertex
$$|V| = 1 = |E| + 1$$
- Assume that the theorem is true for trees of at most k edges

Consider a tree $T$, where $|E| = k + 1$
![[Obsidian_Management/attachments/Pasted image 20251026164634.png|400]]

The edge $(y, z)$ is removed: Two subtrees $T_1$ and $T_2$
$$|V| = |V_1| + |V_2| \quad \text{and} \quad |E| = |E_1| + |E_2| + 1$$

Since $0 \leq |E_1| \leq k$ and $0 \leq |E_2| \leq k$,
$$|V_1| = |E_1| + 1 \quad \text{and} \quad |V_2| = |E_2| + 1$$

Consequently,
$$|V| = |V_1| + |V_2| = |E_1| + 1 + |E_2| + 1 = |E_1| + |E_2| + 1 + 1 = |E| + 1$$

> This proof is satisfied by all trees.
## Definition of Tree
> Proof by contradiction


**Theorem**: The following statements are equivalent for a loop-free undirected graph $G = (V, E)$:

A. $G$ is a tree  
B. $G$ is connected, but the removal of any edge from $G$ disconnects $G$ into two subgraphs that are trees  
C. $G$ contains no cycle, and $|V| = |E| + 1$  
D. $G$ is connected, and $|V| = |E| + 1$  
E. $G$ contains no cycle, and if $a, b \in V$ with $(a, b) \notin E$, then the graph obtained by adding $(a, b)$ to $G$ has precisely one cycle

### Proof

#### Proof: A ⇒ B

- If G is a tree, then G is connected
- Let $e = (a,b)$ be any edge of G. Then, if G-e is connected, there are at least two paths in G from a to b
- From two such paths we can form a cycle
- But G has no cycle
- Hence, G-e is disconnected and the vertices in G-e can be partitioned into two subsets:
  - Vertex a and those vertices that can be reached from a
  - Vertex b and those vertices that can be reached from b
- These two connected components are trees, because a loop or cycle in either component would also be in G

#### Proof: B ⇒ C

- If G contains a cycle then let $e = (a,b)$ be an edge of the cycle
- But then, G-e is connected, contradicting the hypothesis in part B
- So, G contains no cycle
- Since G is a loop-free connected graph, we know that G is a tree
- Then, $|V| = |E| + 1$

#### Proof: C ⇒ D

- Assume G is not connected
- Let $G_1, G_2, \ldots, G_r$ be components of G
- For $1 \leq i \leq r$, select a vertex $v_i \in G_i$ and add the $r$-1 edges $(v_1,v_2), (v_2,v_3), \ldots, (v_{r-1},v_r)$ to G to form $G'$
- $G'$ is a tree
- $|V| = |E'| + 1$
- From C, $|V| = |E| + 1$, so $|E| = |E'|$ and $r-1 = 0$
- With $r = 1$, it follows that G is connected

To complete the proof: $D \Rightarrow E \land E \Rightarrow A$

## More Definitions on Graphs

- **Distance**: If G has a (u,v) path, then the distance from u to v, $d(u,v)$ is the least length of a (u,v) path
- **Eccentricity** $\epsilon(u)$ of a vertex u is $\max_{v \in V} d(u,v)$
	- **Eccentricity** of a vertex measures **how far that vertex is from the vertex farthest from it** in the graph.
- **Radius** of a graph G is $\min_{u \in V} \epsilon(u)$ (Min Eccentricity Value of all nodes)
- **Diameter**: maximum eccentricity
![[Obsidian_Management/attachments/Pasted image 20251026164725.png|500]]
Example: Each vertex labeled with its eccentricity
- Radius: 2
- Diameter: 4 (maximum eccentricity)
## Center of a Tree
> The **center of a tree** is defined the same way as for any graph: it's the set of vertices whose eccentricity is equal to the graph's radius.

- **Center**: The subgraph induced by the vertices of minimum eccentricity
- **Theorem**: The center of a tree is a vertex or an edge (two adjacent vertices)

![[Obsidian_Management/attachments/Pasted image 20251025174627.png|500]]

### How to Determine the Center of a Tree

Here is the step-by-step "pruning" algorithm:

1. Find all the **leaves** of the tree. (A leaf is a vertex with a degree of 1, meaning it only has one edge connected to it).
2. **Remove** all of these leaves (and their connecting edges) from the tree.
3. This creates a new, smaller tree. Now, find the leaves of _this new tree_ and remove them.
4. Keep repeating this process of 'pruning' the leaves, layer by layer.

You will eventually be left with either:
- One single vertex $\rightarrow$ This is the center.
- Two vertices connected by an edge $\rightarrow$ Both of these vertices form the center.
## Branch

- A **branch** at a node $u$ of a tree is a subtree containing $u$ as an end node
- The number of branches at $u$ is the degree of $u$
- The **weight** at a node $u$ is the maximum number of edges in any branch at $u$

![[Obsidian_Management/attachments/Pasted image 20251025175043.png|500]]

The weight above is the maximum number of edges if we remove u and its respective branches (?). 
## Centroid of a Tree
- A node $v$ is a **centroid**, if $v$ has minimum weight
- The **centroid** of a tree consist of all centroid nodes
- **Theorem**: The centroid of a tree is a vertex or an edge (two adjacent vertices)
![[Obsidian_Management/attachments/Pasted image 20251025175656.png|500]]
## Directed Tree

- Edges of a tree may be directed
- If $\langle u,v \rangle$ is a directed edge, then:
  - $u$ is the parent of $v$
  - $v$ is the child of $u$
- A vertex $v$ is the **root** of a directed tree, if there are paths from $v$ to every other vertex in the tree
## Rooted Tree

- **Definition**: A rooted tree is a tree in which we identify a vertex $v$ as root (indegree: 0)
- **Level** of a vertex: Vertices at distance $i$ from the root lie at level $i+1$
- The **height** of the rooted tree is its maximum level

![[Obsidian_Management/attachments/Pasted image 20251025175922.png|300]]
## Ordered Trees

- **Ordered tree**: A directed tree in which the set of children of each vertex is ordered
- **Binary Tree**: An ordered tree in which no vertex has more than two children:
	- Left child and right child
- **Complete binary tree**: Every vertex has either two children or none
- **Balanced complete binary tree**: Every endpoint (leaf) has the same level

## Complete Trees

**Theorem:**
- A complete balanced binary tree of height $h$ has $2^h - 1$ vertices
- A complete balanced N-ary tree of height $h$ has $\frac{N^h - 1}{N - 1}$ vertices

## Cut Edge

- A **cut edge** of G is an edge e such that G – e is disconnected
- This graph has 3 cut edges
- **Theorem**: A connected graph is a tree if and only if every edge is a cut edge
![[Obsidian_Management/attachments/Pasted image 20251025182306.png|450]]
## Cut Vertex

- A vertex $v$ is a **cut vertex** if:
  - $E$ can be partitioned into two nonempty subsets $E_1$ and $E_2$
  - $G[E_1]$ and $G[E_2]$ have just the vertex $v$ in common
![[Obsidian_Management/attachments/Pasted image 20251025182332.png|500]]
## Contraction

- **Definition**: In a graph $G$, contraction of edge $e$ with end points $u$ and $v$ is:
  - the replacement of $u$ and $v$ with a single vertex
  - the incident edges of this vertex are the edges other than $e$ that were incident to $u$ and $v$
- The resulting graph $G \cdot e$ has one less edge than $G$
![[Obsidian_Management/attachments/Pasted image 20251025183321.png|450]]
## Edge Cut

- For subsets $S$ and $S'$ of $V$, $[S,S']$ is the set of edges with one end in $S$, the other in $S'$
- **Edge cut**: A subset of $E$ of the form $[S,S']$, where $S$ is a nonempty proper subset of $V$, $S' = V-S$
- **Bond**: A minimal nonempty edge cut of $G$
- If $G$ is connected, then a bond $B$ is a minimal subset of $E$ such that $G-B$ is disconnected
![[Obsidian_Management/attachments/Pasted image 20251025191111.png]]
## Enumeration of Trees

- With one or two vertices, only one tree can be formed
- There are 3 trees with 3 vertices
- With 4 vertices: There are 4 stars and 12 paths → 16 trees total
- With 5 vertices: 125 trees
- With $n$ vertices, there are $n^{n-2}$ trees: this is **Cayley's Formula**

## Expression Tree

- Binary operations can be represented as binary trees
- Root: operator, children: operands
- Mathematical expression can be represented as trees
- Internal nodes: operators, leaves: variables and values

### Expression Examples

- $7 - a$
- $a + b$
- $(a + b)^3$
- $7 - a \cdot (a + b)^3$
- $t + \frac{u * v}{w + x - y^2}$
![[Obsidian_Management/attachments/Pasted image 20251025192538.png|450]]
![[Obsidian_Management/attachments/Pasted image 20251025193319.png|450]]
![[Obsidian_Management/attachments/Pasted image 20251025193333.png|450]]
![[Obsidian_Management/attachments/Pasted image 20251025193355.png|450]]


## Expression Tree Traversal

- **Inorder traversal**: traverse left subtree, visit root, traverse right subtree
- **Preorder traversal**: visit root, traverse left subtree, traverse right subtree
- **Postorder traversal** (reverse Polish notation): traverse left subtree, traverse right subtree, visit root

### In-order Tree Traversal
![[Obsidian_Management/attachments/Pasted image 20251026165223.png|400]]


### Pre-order Tree Traversal

![[Obsidian_Management/attachments/Pasted image 20251026165303.png|400]]

### Post order Tree Traversal
![[Obsidian_Management/attachments/Pasted image 20251026165326.png|500]]
## Spanning Tree

- A **spanning tree** of a connected undirected graph $G$ is a subgraph which is a tree and which contains all the vertices of $G$
- Applications: construction of communication network, road map or railway system
![[Obsidian_Management/attachments/Pasted image 20251026165950.png|500]]
## Minimum-weighted Spanning Tree

**Problem**: Given the cost of directly connecting any two nodes, find a network:
- at minimum cost
- providing route between every two nodes

**Solution**: The solution is the minimum-weighted spanning tree of the associated weighted graph

Minimum-weighted spanning tree can be found by an efficient algorithm

## Steiner Tree

- A generalization of the minimum-weighted spanning tree problem:
  - Given a proper subset $V'$ of the vertices of a graph
  - find a minimum-weighted tree which spans the vertices of $V'$
- Such a tree is called **Steiner Tree**
- No efficient algorithm is known for Steiner tree problem

## Minimum Spanning Tree: Kruskal's Algorithm

1. $G' = (V', E'), V' = \emptyset, E' = \emptyset$
2. select $e = (v_1, v_2) \in E - E'$ such that:
   $E' \cup \{e\}$ contains no cycle, and $wt(e)$ is minimal
3. $E' = E' \cup \{e\}, V' = V' \cup \{v_1, v_2\}$
4. if $|E'| = |V| - 1$: result is $G'$
5. go to step 2

**Theorem**: Any spanning tree constructed by Kruskal's algorithm is an optimal (minimum) tree

## Minimum Spanning Tree: Prim's Algorithm

1. $T' = (V', E'), E' = \emptyset, v_0 \in V, V' = \{v_0\}$
2. select $v \in V - V'$ such that for a node $x \in V'$, $e = (x, v)$, $E' \cup \{e\}$ contains no cycle, and $w(e)$ is minimal
3. $E' = E' \cup \{e\}, V' = V' \cup \{v\}$
4. if $|V'| = |V|$: result is $T'$
5. go to step 2

## The Directed Minimum Spanning Tree Problem

**Problem Statement**
- Consider a directed graph, $G(V,A)$
- Associated with each arc $(i,j)$ is a cost $c(i,j)$
- Let $|V| = n$ and $|A| = m$

The problem is to find:
- A rooted directed spanning tree, $G(V,S)$ where:
  - $S$ is a subset of $A$ such that the sum of $c(i,j)$ for all $(i,j)$ in $S$ is minimized
  - The rooted directed spanning tree: A graph which connects, without any cycle, all nodes with $n-1$ arcs
  - Each node, except the root, has one and only one incoming arc

## Chu-Liu/Edmonds Algorithm

1. Discard the arcs entering the root if any
2. For each node other than the root, select the entering arc with the smallest cost
3. If no cycle formed, $G(V,S)$ is a MST. Otherwise, continue
4. For each cycle formed:
   - contract the nodes in the cycle into a pseudo-node $k$
   - modify the cost of each arc which enters a node $j$ in the cycle from some node $i$ outside the cycle according to:
     $$c(i,k) = c(i,j) - (c(x(j),j) - \min(\text{c(in-cycle edges)}))$$
     where $c(x(j),j)$ is the cost of the arc in the cycle which enters $j$
5. For each pseudo-node:
   - select the entering arc with the smallest modified cost
   - Replace the arc in $S$ (to same real node) by the new selected arc
6. Go to step 3

## Tree Application: Branch-and-Bound Method

### Knapsack problem:
- A container
- Several items, each associated with:
  - a size, and
  - a value

Which items should we choose to pack in the container, so that:
- The total value is maximized
- The total size do not exceed container's size

### Example
Suppose we have 5 items:

| Item | A | B | C | D | E |
|------|---|---|---|---|---|
| Weight | 3 | 8 | 6 | 4 | 2 |
| Value | 2 | 12 | 9 | 3 | 5 |

Container size = 9

### Solution Approach

- Find a packing of:
  - Largest possible total value
  - Total weight should not exceed 9

- List all possible packings: 32 possibilities
- Choose the one with maximum value
- Not practical for large problem size

A more efficient procedure: **Branch-and-bound method**:
- Search through a tree of possible solutions

### Solution: First Step

List the items in decreasing order of value per unit weight:

| Order | 1 | 2 | 3 | 4 | 5 |
|-------|---|---|---|---|---|
| Item | E | B | C | D | A |
| Weight | 2 | 8 | 6 | 4 | 3 |
| Value | 5 | 12 | 9 | 3 | 2 |
| Value per unit | 2.5 | 1.5 | 1.5 | 0.75 | 0.67 |

### Solution Representation

- Denote each possible packing by a solution vector $(x_1, x_2, x_3, x_4, x_5)$
  - $x_i = 1$, if item i is packed
  - $x_i = 0$, otherwise
  - $(0,0,1,1,0)$ includes items 3 and 4 (C and D)
- **Feasible solution**: A solution which satisfies the weight constraint
  - $(0,0,1,1,0)$ is infeasible. Weight = 10

### Branching Process

- From vector $(0,1,0,0,0)$ we can branch out
- New solutions have 1 more item
- We may change only the positions to the right of the last 1
- The branch-and-bound starts with a null solution

**Theorem**: Any spanning tree constructed by Prim's algorithm is an optimal (minimum) tree