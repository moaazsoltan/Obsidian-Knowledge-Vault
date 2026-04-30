---
tags:
  - graph_theory
aliases: b4c2591f-befb-4402-9af3-c634769be2df
created: 2025-10-08 17:06:12
modified: 2026-02-09 14:21:13
visit-later: false
parent:
---
# `= this.file.name`

## Graph
A graph is a set of vertices(nodes) connected by edges(link). The relationship between nodes and edges is defined using an incident function such that
$$ G\ is\ an\ ordered\ triple\ (V, E, \Psi_{G}) $$
V: nonempty set of vertices
E: set of edges
$\Psi_{G}$ : Incidence Function

### Example of a graphs

- $V = \{v_1, v_2, v_3, v_4, v_5\}$
- $E = \{e_1, e_2, e_3, e_4, e_5, e_6, e_7, e_8\}$

- $\Psi_G(e_1) = v_1v_2,$ $\Psi_G(e_2) = v_2v_3,$ $\Psi_G(e_3) = v_3v_3$
- $\Psi_G(e_4) = v_3v_4,$ $\Psi_G(e_5) = v_2v_4,$ $\Psi_G(e_6) = v_4v_5$
- $\Psi_G(e_7) = v_2v_5,$ $\Psi_G(e_8) = v_2v_5$

---

> 💡 There is no unique way of drawing a graph.

## Terminology
- Two vertices with a common edge are **adjacent**
- An edge with identical ends is a **loop** **(self adjacent)**
- An edge with distinct ends is a **link**
- **Finite graph**: both the vertex set and edge set are finite
- **Simple Graph**: It has no loops and no two of its link join the same pair of vertices. (redundant link eliminated)

## Complete graph
- Simple graph (No loops or duplicates Edges)
- Each pair of vertices is joined by an Edge
- Complete graph of n vertices: $K_n$ where n is the number of vertices 
![[Obsidian_Management/attachments/Pasted image 20251012182609.png|300]]
## Empty Graph
- A graph with no edges

## Bipartite Graph
- Vertex set can be partition into two sets X and Y.
- Each edge has one end in X and one end in Y.
- Set are predefined
- There should be no connection between vertices within the same set
![[Obsidian_Management/attachments/Pasted image 20251012182631.png|300]]
## Complete Bipartite Graph
- Each vertex of set X is joined to each vertex of set Y.
- Vertices are not linked to other vertices in the same set or themselves.
- Denoted by $K_{m, n}$ where m is the number of vertices in X and n is the number of vertices in Y
![[Obsidian_Management/attachments/Pasted image 20251012182647.png|300]]
## Planar Graph
- Graphs that have a diagram whose edges intersect only at their ends are called planar

> [!info]
> A planar graph can be drawn in such a way that no edges intersect. Where as a plane graph already has no edges that intersect. Example below

![[Obsidian_Management/attachments/Pasted image 20251012182750.png|200]]  ![[Obsidian_Management/attachments/Pasted image 20251012182830.png|200]]

video: https://www.youtube.com/watch?v=wnYtITkWAYA

## Connected VS Disconnected Graphs
- **Connected Graph**: A graph is *connected* if there is a path between every pair of vertices
- **Disconnected graph**: A graph is *disconnected* if it has at least two vertices that aren't connected by any path
	- A disconnected graph can be divided into **connected components** (sub graphs)

### Connected Components
### Example
![[Obsidian_Management/attachments/Pasted image 20251008185116.png|500]]

## Isomorphism
Two graphs G and H are isomorphic if there are bijections [^1]
- $\Theta: V(G) \to V(H)$
- $\Phi: E(G) \to E(H)$
such that:
$$
\Psi_G(e)=uv \;\iff\; \Psi_H(\Phi(e))=\Theta(u)\,\Theta(v).
$$
> Edges in G connect exactly the same pairs of vertices (under the mappings) as the edges in H. That “iff” (if and only if) means this relationship works _both ways_ — the correspondence preserves adjacency perfectly.

**Expression explanation**
For every edge $e \in G$, if
$\Psi_G(e) = uv,$
then after applying the mappings $\Phi$ and $\Theta$:
the corresponding edge $\Phi(e)$ in $H$ connects the vertices $\Theta(u)$ and $\Theta(v)$.

| Symbol           | Role                           | Meaning                                    |
| :--------------- | :----------------------------- | :----------------------------------------- |
| $( \Psi_G )$     | Edge–vertex map in graph ( G ) | Which vertices each edge joins             |
| $( \Psi_H )$     | Edge–vertex map in graph ( H ) | Same for ( H )                             |
| $( \Phi )$       | Edge bijection                 | Maps edges of ( G ) → edges of ( H )       |
| $( \Theta )$     | Vertex bijection               | Maps vertices of ( G ) → vertices of ( H ) |
| Equation meaning | Adjacency preservation         | The structure of connections is identical  |
**Definition:**  
Two graphs $G_1 = (V_1, E_1)$ and $G_2 = (V_2, E_2)$ are **isomorphic** if there exists a **bijection**  
$f: V_1 \to V_2$ such that  
$$
(u, v) \in E_1 \iff (f(u), f(v)) \in E_2
$$
---
### Meaning
- **Bijection ($f$):** One-to-one correspondence between vertices.  
- **Edge preservation:** Connections remain the same under the mapping.  
- **Isomorphism:** Same structure, different vertex names.
---
> [!important]
> The corresponding (superimposed) vertices must have the **same degree**  and the **same connections** (relative to the mapping).

### Example
![[Obsidian_Management/attachments/Pasted image 20251008185859.png|500]]
## Homeomorphism
If two graphs would be isomorphic if we remove additional vertices that are sub dividing edges making both graphics identical or isomorphic.

> Two graphs are isomorphic if you can turn one into the other  
> by _stretching_ or _inserting new nodes_ along edges —  
> **without changing how the main parts are connected**.

### Example

#### Example 1
![[Obsidian_Management/attachments/Pasted image 20251008190730.png|800]]
#### Example 2
Graph G
```
A —— B —— C
```

Graph G*
```
A —— X —— Y —— C
```

G and G* are homeomorphic .

## Comparing Homeomorphism to Isomorphism
| Concept           | What It Preserves                                 | Flexibility   |
| ----------------- | ------------------------------------------------- | ------------- |
| **Isomorphism**   | Exact vertex-to-vertex and edge-to-edge structure | Strict        |
| **Homeomorphism** | Overall connectivity pattern (shape)              | More flexible |

## Subgraphs
H is a sub-graph of G if:
- V(H)⊆V(G): all vertices of H are from G.
- E(H)⊆E(G): all edges of H are edges that exist in G.
- $(\Psi_H)$ is the restriction of $(\Psi_G)$ to E(H): The way edges connect vertices in H is the same as in G, but limited only to edges belonging to H.
- If H is a subgraph of G then G is a super graph of H.
### Extended explanation
$$
\psi_H(e) = \psi_G(e), \quad \forall e \in E(H)
$$
> **Meaning:**  
> For every edge \( e \) in the edge set of \( H \),  
> the mapping (or connection) of that edge in \( H \) is the same as in \( G \).  
> In other words, all edges of \( H \) connect the same vertices as they do in \( G \).

### Subgraph Categories

| Type                  | Definition                                                                | Example                                                  |
| :-------------------- | :------------------------------------------------------------------------ | :------------------------------------------------------- |
| **Subgraph**          | $V(H) \subseteq V(G),\; E(H) \subseteq E(G)$                              | A smaller part of $G$.                                   |
| **Proper subgraph**   | $H$ is a **proper subgraph** of $G$ $\iff$ $H \subseteq G$ and $H \neq G$ | Missing at least one edge/vertex.                        |
| **Spanning subgraph** | $V(H) = V(G)$ but $E(H) \subseteq E(G)$.                                  | Keeps all vertices, fewer edges. Mostly for digraphs (?) |
| **Supergraph**        | Contains another graph as a subgraph.                                     | The “larger” graph.                                      |


| Concept             | Can be equal to ( G )? | Must miss something?                    | Example                |
| ------------------- | ---------------------- | --------------------------------------- | ---------------------- |
| **Subgraph**        | ✅ Yes                  | ❌ Not required                          | $( H = G )$ or smaller |
| **Proper Subgraph** | ❌ No                   | ✅ Must miss at least one vertex or edge | $( H \subset G )$      |
## Underlying simple graph
Underlying simple graph is obtained by deleting all loops and parallel edges between node pairs except one. Underlying simple graph is a subgraph of the original graph.

## Induced Subgraph
The induced subgraph, denoted by G-V’, is obtained from G by deleting the vertices in V’ together with their incident edges.

### Example
![[Obsidian_Management/attachments/Pasted image 20251008192240.png|800]]

## Edge and Vertex Disjoint

### Disjoint
No vertex in common
### Edge-Disjoint
No edge in common
## Vertex Degree
**Degree**: number of edges incident with a vertex. A loop counts as 2.

### **Theorem 1**
$$
\sum_{v} d(v) = 2e
$$
> The sum of the degrees of all vertices in a graph equals **twice** the number of edges.  
> (Each edge contributes 1 to the degree of two vertices.)

---
### Theorem 2

> In any graph, the number of vertices of **odd degree** is **even**.

> (This follows from the first theorem — since the total sum of degrees is even, there must be an even number of odd-degree vertices.)

---
### k-regular graph

A graph is **k-regular** if:
$$
d(v) = k, \quad \forall v \in V
$$
> That means every vertex has the same degree \( k \).  
> Examples: regular graphs, regular bipartite graphs $( K_{n,n})$.

## Walk
A finite non-null sequence of Vector x Edge. This should show a specific route along the graph. 
$W = v_0\, e_1\, v_1\, e_2\, v_2\, \dots\, e_k\, v_k$
Terms are alternating vertices and edges for $i<= i <= k$  <mark style="background: #FF5582A6;">the ends of $e_i$ are </mark>

- The start vertex is called **origin** and the last vertex is called **terminus**.
- A walk is **closed** if its origin and terminus are the same.  

## Trail
A walk is a trial if the edges of the walk are distinct

## Path 
if the vertices of a trail are distinct it is called a path. path is a subclass of a trail

## Connectivity
Two vertices u and v of a graph are connected if there is a path (u,v). If all pairs in are graph are connected then the graph is also connected.

## Walk, Path and Trail Example
![[Obsidian_Management/attachments/Pasted image 20251008195347.png|599]]

## Distance Diameter, Cycle
- The **distance** between $u$ and $v$, $d_G(u,v)$, is the length of a shortest $(u,v)$ path.  
- The **diameter** of $G$ is the *maximum distance* between two vertices of $G$.  (Must iterate through all nodes to find it)
- A closed path is called a **cycle**.  (Exception for origin and terminus)
	  - □ *k-cycle*: A cycle of length *k*.  
### Theorem
A graph is **[[01_Knowledge/Graph Theory & Algorithms/Graph Theory basics#Bipartite Graph|bipartite]]** if and only if it contains no **odd cycle**.

## Incidence and Adjacency Matrices

### Incidence Matrix
Shows the number of times a vertex and an edge are connected

### Adjacency matrix
shows the number of edges connecting a pair of vertices. Adjacency matrix show the number of incident edges between vertices.
### Example
![[Obsidian_Management/attachments/Pasted image 20251024165309.png|500]]
## Weighted Graphs

Each edge is assigned a number: cost, weight, length

The **weight of a subgraph** is the sum of all the edges of a subgraph. Example the distance of a path or walk

## Directed Graphs 
In directed graphs, every edge on the graph has a direction. It is also called a **digraph**.

The edge (u, v) is different from the edge (v, u).
### Degrees
- in-degrees $d^-$(v): number of edges incident to v
- out-degrees $d^+$(v): number of edges incident from v
- When in-degrees and out degrees are equal then the digraph is **balanced**.
- Each digraph has an underlying undirected graph, obtained by deleting direction of its edges
### Directed Path
Basically [[01_Knowledge/Graph Theory & Algorithms/Graph Theory basics#Path|path]] on a direct graph and follow edge directions.
## Connectivity in Digraphs
### Strong connected
connected both ways (u, v) and (v, u). A direct (u, v) path and a direct(v, u) path.
### Weakly Connected
an undirected (v, u) path.

## Number of Connection

### Full connected undirected graph with n nodes

$$\frac{n(n - 1)}{2} + n$$
the added n is for self connections of each vertex.
### Fully connected direct graph with n nodes (including self connections)
$$\frac{2n(n - 1)}{2} + n$$

## Graph Representation
### Adjacency Matrix
- 2D Arrays
### Adjacency Lists
- Each vertex has a list of its adjacent vertices
- Tables of linked lists
	- Doubly linked Lists if we're working with digraphs

### Example
#### Digraph representation
![[Obsidian_Management/attachments/Pasted image 20251012135613.png|500]]
#### Undirected graph representation
![[Obsidian_Management/attachments/Pasted image 20251012135644.png|500]]

## Product of Adjacency Matrix
> This is sometimes referred to as the **reachability Matrix**. Works on Both directed and undirected graphs

$A^k$: k-th matrical product of the adjacency matrix

$$
A^k = A^{k-1} \times A
$$
where
$$
A^1 = A
$$
**Theorem:** $A^k(i,j)$ is the number of walks from $i$ to $j$, containing $k$ edges. (this counts walks so you can have repeating vertices, edges even if its the terminus and origin.)
## Connection Matrix

- If graph G has $n$ vertices, then the number of walks of length $< n$ can be found as follows:
  $$A^0 + A^1 + A^2 + A^3 + \ldots + A^{n-1}$$

- The connection matrix $C$ of a graph of $n$ vertices:
  - an $n \times n$ matrix
  - element $(i,k)$ is $1$ if there is a path from $v_i$ to $v_k$

- $C$ can be calculated using the above formula.
## Warshall's Algorithms
> Also known as a **Floyd–Warshall transitive closure algorithm**

Warshall's algorithm is carried out using an adjacency Matrix.


[^1]: a mapping that is both [one-to-one](https://www.google.com/search?num=10&sca_esv=9da7a081ced3aa3b&sxsrf=AE3TifMl6rDYjSdUckLhgcpBoYdzD7Foow:1761309884669&q=one-to-one&si=AMgyJEt_i95eqLH3KOj-Ut-VGJJ7Bcg_h5h5nnRYQCA9JdJC5Vi8-D3MfEl-u_Q46d7i_q4ocg4IDPoLrlSWiiwdoCIehbYeX1h9EVZXeH_yYl1o6-lCZwo%3D&expnd=1&sa=X&ved=2ahUKEwiUm4_Q7ryQAxW_a0EAHROpFjwQyecJegQIMRAR&biw=1536&bih=734&dpr=1.25) (an injection) and onto (a [surjection](https://www.google.com/search?num=10&sca_esv=9da7a081ced3aa3b&sxsrf=AE3TifMl6rDYjSdUckLhgcpBoYdzD7Foow:1761309884669&q=surjection&si=AMgyJEt_i95eqLH3KOj-Ut-VGJJ7JCfq-7pFLoYsGZwzlLwSQyx-3vl8ceC2GXFjFVMuXAoevpgK7OTzS1ByRCObqqO786Fgsu9HMWA9I4Pg7urKFvLkjkI%3D&expnd=1&sa=X&ved=2ahUKEwiUm4_Q7ryQAxW_a0EAHROpFjwQyecJegQIMRAS&biw=1536&bih=734&dpr=1.25)), i.e. a function which relates each member of a set **S** (the domain) to a separate and distinct member of another set **T** (the range), where each member in **T** also has a corresponding member in **S**.