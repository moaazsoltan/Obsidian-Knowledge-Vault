---
tags:
aliases: cf2bce8a-2198-443e-8d00-6f0422e3d12b
created: 2025-11-06 12:34:39
modified: 2026-02-09 14:21:13
visit-later: true
parent:
---
# Connectivity

## Connectivity
- Consider the following graphs:  
  A, B, C, D
- A is a tree. Deleting any edge disconnects it.
- B cannot be disconnected by deleting a single edge, but can be disconnected by deleting one vertex.
- C does not have any cut edge or cut vertex.
- D is still more connected than C.
- Intuitively, each graph is more strongly connected than the previous one.
![[Obsidian_Management/attachments/Pasted image 20251106123543.png|750]]
## Vertex Cut
- **Vertex cut**: A subset $V'$ of $V$ such that $G - V'$ is disconnected.
- **k-vertex cut**: A vertex cut of $k$ elements.
- A complete graph has no vertex cut.
- The **connectivity** $k(G)$ is:
  - If $G$ has at least one pair of non-adjacent vertices, the minimum $k$ for which $G$ has a $k$-vertex cut.
  - Otherwise, $k(G) = v - 1$
- $k(G) = 0$ if $G$ is disconnected.
- $G$ is **$k$-connected** if $k(G) \geq k$.
- All connected graphs with $v > 1$ are 1-connected.

## Edge Cut
- **Edge cut**: A subset of $E$ of the form $[S, \bar{S}]$ where $S$ is a nonempty, proper subset of $V$.
- **k-edge cut**: An edge cut of $k$ elements.
- The **edge-connectivity** $k'(G)$ is:
  - If $G$ has at least one pair of vertices, the minimum $k$ for which $G$ has a $k$-edge cut.
  - $k'(G) = 0$ if $G$ is disconnected or $v = 1$.
- $G$ is **$k$-edge-connected** if $k'(G) \geq k$.
- All connected graphs with $v > 1$ are 1-edge-connected.

## Connectivity Theorem
**Theorem**: $k \leq k' \leq \delta$
- $k = 2$ -> Minimum number of Nodes to remove to cause an edge cut
- $k' = 3$ -> Minimum Edges to remove to result in an edge cut
- $\delta = 4$ -> Minimum Node Degree
![[Obsidian_Management/attachments/Pasted image 20251106130719.png|750]]

## Connectivity Pair
- Separating a graph by removing a mixed set of vertices and edges.
- **Connectivity pair**: An ordered pair $(a, b)$ of non-negative integers such that:
  - There is a set of $a$ vertices and a set of $b$ edges whose removal disconnects the graph.
  - ==There is no set of $a-1$ vertices and $b$ edges, or $a$ vertices and $b-1$ edges with this property.==
- The two ordered pairs $(k, 0)$ and $(0, k')$ are connectivity pairs.
- The connectivity pair generalises both vertex and edge connectivity.
- For each value of $a$, $0 \leq a \leq k$, there is a unique connectivity pair $(a, b_a)$.
- $G$ has exactly $k + 1$ connectivity pairs.

## Connectivity Function
- The connectivity pairs of a graph $G$ determine a function $f$ from $\{1, 2, \dots, k\}$ into the nonnegative integers such that $f(k) = 0$.
- The connectivity function is strictly decreasing.
- **Theorem**: Every decreasing function $f$ from $\{1, 2, \dots, k\}$ into the nonnegative integers, such that $f(k) = 0$, is the connectivity function of some graph.

## Blocks
- **Block**: A connected graph that has no cut vertex.
  - A block with $v \geq 3$ is 2-connected.
- **Block of a graph**: A subgraph that is a block and maximal with respect to this property.
- Every graph is the union of its blocks.
![[Obsidian_Management/attachments/Pasted image 20251106131905.png|700]]

## Characterization of 3-Connected Graphs
- The **wheel**: For $n \geq 4$, $W_n$ is defined as $K_1 + C_{n-1}$.
- **Tutte’s Theorem**: A graph $G$ is 3-connected iff $G$ is a wheel, or can be obtained from a wheel by a sequence of:
  - The addition of a new edge.
  - Replacing a vertex $v$ of degree $\geq 4$ by two adjacent vertices $v_1$ and $v_2$ such that:
    - Each vertex formerly joined to $v$ is connected to exactly one of $v_1$ and $v_2$.
    - Degrees of $v_1$ and $v_2$ are at least 3.
### Example
![[Obsidian_Management/attachments/Pasted image 20251106145429.png|750]]

## Menger’s Theorem
> In 1927 Menger showed that: the connectivity of a graph is related to the number of disjoint paths joining distinct vertices in the graph.

- **Menger’s Theorem (1927)**: The minimum number of vertices separating two nonadjacent vertices $s$ and $t$ is the maximum number of disjoint $s$–$t$ paths.
- **Whitney’s Theorem (1932)**: A graph $G$ is $n$-connected iff every pair of vertices of $G$ are connected by at least $n$ internally-disjoint (vertex-disjoint) paths.

![[Obsidian_Management/attachments/Pasted image 20251106182907.png|750]]

## Variations of Menger’s Theorem
- **Theorem**: For any two vertices of a graph, the maximum number of edge-disjoint paths connecting them is equal to the minimum number of edges that disconnect them.
- **Theorem**: A graph $G$ is $n$-edge-connected iff every pair of vertices of $G$ are connected by at least $n$ edge-disjoint paths.
Similarly, we can form the edge-form of Whitney’s result:

- **Theorem**: A graph G is n-edge-connected iff every pair of vertices of G are connected by at least n edge-disjoint paths.

## Variations of Menger’s Theorem – 2
- **Theorem**: For any two disjoint nonempty sets of vertices $V_1$ and $V_2$, the maximum number of disjoint paths connecting them is equal to the minimum number of vertices that separate $V_1$ and $V_2$.
- All variations have corresponding digraph forms.
- A total of $2 \times 3 \times 2 = 12$ theorems!

## Circuits
- **Cotree** of a graph $G$ w.r.t. a spanning tree $T(V, E')$: The set of edges $E - E'$.
- If $G$ has $n$ vertices, any cotree has $|E| - (n - 1)$ edges.
- Any edge of a cotree is called a **chord**.
![[Obsidian_Management/attachments/Pasted image 20251106184322.png|750]]
-
### Ring-Sum Operation
> Essentially produces edges in either graph but not in both (XOR operation)

- **Ring-sum** $G_1 \oplus G_2$ of two graphs $G_1(V_1, E_1)$ and $G_2(V_2, E_2)$ is the graph:
  $$G_1 \oplus G_2 = ((V_1 \cup V_2), ((E_1 \cup E_2) - (E_1 \cap E_2)))$$
- Edges of a ring-sum are those in $G_1$ or $G_2$, but not in both.
- Ring-sum is commutative and associative.

## Fundamental Circuits
- Adding a chord to a spanning tree creates exactly one circuit.
- The collection of these circuits w.r.t. a spanning tree is a set of **fundamental circuits**.
- Any arbitrary circuit can be expressed as a linear combination of fundamental circuits using ring-sum.
- The fundamental circuits form a basis for the **circuit space**.

### Fundamental Circuits Example

![[Obsidian_Management/attachments/Pasted image 20251106184600.png|750]]

### Circuits Expressed with Fundamental Circuits
![[Obsidian_Management/attachments/Pasted image 20251106184624.png|750]]

## Fundamental Circuit Theorems
- **Theorem**: A set of fundamental circuits w.r.t. a spanning tree of $G$ forms a basis for the circuit space of $G$.
- **Corollary**: The circuit space for a graph with $|E|$ edges and $n$ vertices has dimension $|E| - n + 1$.

### Finding Fundamental Circuits
> Fundamental circuit set (FCS) can be found in polynomial-time.

**Algorithm**:
>Find a spanning tree $T$ of $G$.
>Find the corresponding cotree $CT$;
>FCS = {};
>***for*** each chord $e_i = (v_i, v_i') \in CT$ ***do***:
> 	- Find the path $P_i$ from $v_i$ to $v_i'$ in $T$.
> 	- Let $C_i = P_i \cup \{e_i\}$.
> 	- Add $C_i$ to the fundamental circuit set (FCS).
> ***endfor***

## Fundamental Cut-Sets
- A **cut-set** of a connected graph is a set of edges whose removal disconnects the graph.
- No proper subset of a cut-set will cause disconnection.
- A cut-set is denoted by the partition of vertices it induces: $[P, \bar{P}]$.
___
- Let $T$ be a spanning tree of a connected graph.
- Any edge of $T$ defines a partition of vertices of $G$.
- The corresponding cut-set contains one edge of $T$ and a number of chords of $T$.
- Such a cut-set is called a **fundamental cut-set**.

### Example
![[Obsidian_Management/attachments/Pasted image 20251106185542.png|500]]
Fundamental cut-sets w.r.t. $T$:
- $C_1 = \{e_1, e_2, e_5, e_8\}$
- $C_2 = \{e_4, e_2, e_5, e_7\}$
- $C_3 = \{e_6, e_7, e_8\}$
- $C_4 = \{e_3, e_5, e_8\}$

## Fundamental Cut-Set Theorems
- **Theorem**: The fundamental cut-sets w.r.t. a spanning tree of $G$ form a basis for the cut-sets of the graph.
- **Corollary**: The cut-set space for a graph with $n$ vertices has dimension $n - 1$.

### Example (Cut-Sets)
# Fundamental Cut-Sets

## Fundamental Cut-Sets:
- $C_1 = \{e_1, e_2, e_5, e_8\}$
- $C_2 = \{e_4, e_2, e_5, e_7\}$
- $C_3 = \{e_6, e_7, e_8\}$
- $C_4 = \{e_3, e_5, e_8\}$

## Other Cut-Sets (expressed as ring-sums):
1. $\{e_3, e_5, e_6, e_7\} = C_3 \oplus C_4$
2. $\{e_1, e_4, e_6\} = C_1 \oplus C_2 \oplus C_3$
3. $\{e_1, e_2, e_3\} = C_1 \oplus C_4$

### Application: Constructing a Reliable Network
- Graph: represents a communication network.
- Connectivity (or edge-connectivity):
	- is the smallest number of stations (or links) whose breakdown jeopardises communication.
- Higher connectivity → more reliable network.

### Creating a reliable network given edge weights and nodes
- Minimum spanning tree connects all nodes with minimum weight, but is not very reliable.
- **Generalization**: Find a minimum-weight $k$-connected spanning subgraph of $G$.
  - $k = 1$: minimum spanning tree problem.

---

## Page 30
### Application (cont.)
- For $k > 1$, the problem is difficult and unsolved.
- **Simple solution** if:
  - $G$ is a complete graph,
  - Each edge has unit weight.
- Then, a minimum-weight $k$-connected spanning subgraph is a $k$-connected graph on $n$ vertices with as few edges as possible.

---

## Page 31
### Application (cont.)
- Let $f(m, n)$ be the least number of edges in an $m$-connected graph on $n$ vertices ($m < n$).
- $f(m, n) \geq \lceil mn/2 \rceil$
- We construct $m$-connected graphs $H_{m,n}$.

---

## Page 32
### Case 1: $m$ is Even
- Let $m = 2r$.
- $H_{2r,n}$:
  - Vertices: $0, 1, 2, \dots, n - 1$
  - Two vertices $i$, $j$ are joined if $i - r \leq j \leq i + r$ (modulo $n$).

---

## Page 33
### Case 2: $m$ is Odd, $n$ is Even
- Let $m = 2r + 1$.
- $H_{2r+1,n}$:
  - Draw $H_{2r,n}$
  - Add edges joining vertex $i$ to vertex $i + n/2$ for $1 \leq i \leq n/2$.

---

## Page 34
### Case 3: $m$ is Odd, $n$ is Odd
- Let $m = 2r + 1$.
- $H_{2r+1,n}$:
  - Draw $H_{2r,n}$
  - Add edges:
    - $0$ to $(n-1)/2$
    - $0$ to $(n+1)/2$
    - $i$ to $i + (n+1)/2$ for $1 \leq i \leq (n-1)/2$

---

## Page 35
**GRAPH THEORY and APPLICATIONS**  
**Partitions**

---

## Page 36
### Degree Sequence
- Degrees $d_1, d_2, \dots, d_n$ of the vertices form a sequence of nonnegative integers.
- Sum of degrees is $2e$.
- **Partition of a positive integer $n$**: Unordered sequence of positive integers summing to $n$.
- Example for $n = 4$:  
  $4$, $3+1$, $2+2$, $2+1+1$, $1+1+1+1$
- Degrees of a graph (with no isolated vertices) determine a partition of $2e$.

---

## Page 37
### Partition of a Graph
- **Partition of a graph**: Partition of $2e$ as the sum of the degrees.
- Only two of the five partitions of 4 belong to a simple graph:  
  $2+1+1$, $1+1+1+1$
- A partition $\sum d_i$ of $n$ into $v$ parts is **graphical** if there is a graph $G$ with degrees $d_i$.

---

## Page 38
### Two Questions
- How to tell if a partition is graphical?
- How to construct a graph for a graphical partition?
- Answers by:
  - Erdös and Gallai (1960)
  - Havel (1955) and Hakimi (1962) independently

---

## Page 39
### Havel and Hakimi’s Solution
**Theorem**: A partition $\Pi = (d_1, d_2, \dots, d_v)$ of an even number into $v$ parts with  
$v - 1 \geq d_1 \geq d_2 \geq \dots \geq d_v$  
is graphical iff the modified partition  
$\Pi' = (d_2 - 1, d_3 - 1, \dots, d_{d_1+1} - 1, d_{d_1+2}, \dots, d_v)$  
is graphical.

---

## Page 40
### Constructing the Graph
**Algorithm**:
- Given $\Pi = (d_1, d_2, \dots, d_v)$ with $v - 1 \geq d_1 \geq d_2 \geq \dots \geq d_v$,
- $\Pi$ is graphical iff repeatedly applying the modification and reordering results in a partition with all zeros.

---

## Page 41
### Example
- $\Pi = (5, 5, 3, 3, 2, 2, 2)$
- $\Pi' = (4, 2, 2, 1, 1, 2)$
- $\Pi_1 = (4, 2, 2, 2, 1, 1)$
- $\Pi_1' = (1, 1, 1, 0, 1)$
- $\Pi_2 = (1, 1, 1, 1, 0)$

---

## Page 42
### Theorem of Erdös and Gallai
**Theorem**: Let $\Pi = (d_1, d_2, \dots, d_v)$ be a partition of $2e$ into $v > 1$ parts,  
$d_1 \geq d_2 \geq \dots \geq d_v$.  
Then $\Pi$ is graphical iff for each integer $r$, $1 \leq r \leq v - 1$:  
$$\sum_{i=1}^r d_i \leq r(r-1) + \sum_{i=r+1}^v \min(r, d_i)$$