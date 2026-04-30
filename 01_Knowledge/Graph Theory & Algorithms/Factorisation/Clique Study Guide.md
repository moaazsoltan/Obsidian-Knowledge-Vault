---
tags:
aliases:
created: 2025-12-19 01:32:29
modified: 2025-12-19 01:32:29
visit-later: true
parent:
uid:
---
# New Note


**Title:** Graph Theory: Cliques, Independence, and Domination **Subject:** Discrete Mathematics / Graph Theory **Topics:**

- Definitions of Cliques (Maximal vs. Maximum)
    
- Clique Partitioning ($C(G)$)
    
- Independence Numbers ($I(G)$) and their relationship to cliques
    
- Computational Complexity (NP-Completeness)
    
- Specialized Concepts: Clique Domination and Complete Graphs ($K_n$)
    

**Summary:** This study guide focuses on the structural properties of cliques within undirected graphs. It explores how cliques represent fully connected sub-communities and how they can be used to partition a graph. A central theme is the relationship between the number of independent vertices (those with no connections) and the minimum number of cliques required to cover all vertices in a graph.

**Key Concepts:**

- **The "VIP Club" Rule:** A clique is a subset of vertices where every vertex is adjacent to every other vertex. It is an induced subgraph that is "complete" ($K_n$).
    
- **Global vs. Local (Maximal vs. Maximum):** A **Maximal** clique is a group you can't add anyone else to without breaking the "everyone knows everyone" rule. A **Maximum** clique is the single largest group(s) of that type in the whole graph.
    
- **The "Enemies" Constraint (**$I(G) \le C(G)$**):** Because members of an Independent Set ($I(G)$) are "enemies" (not connected), no two of them can ever share a clique in a partition. Therefore, you need at least as many "clique rooms" ($C(G)$) as you have "enemies."
    
- **Partitioning Logic:** In a clique partition, every vertex must be assigned to exactly one clique. If two maximal cliques overlap (share a vertex), that vertex must be assigned to only one of them for the count $C(G)$.
    
- **Efficiency and Complexity:** Finding the maximum clique in a large graph is "hard" (NP-Complete) because computers have to check an exponentially increasing number of vertex combinations as the graph grows.
    

**Vocabulary List:**

- **Clique (**$\omega$**):** A subset of vertices where all pairs are adjacent.
    
- **Clique Number (**$\omega(G)$**):** The number of vertices in a maximum clique of graph $G$.
    
- **Independent Set (**$I(G)$**):** A set of vertices where no two vertices are adjacent.
    
- **Clique Partition Number (**$C(G)$**):** The minimum number of cliques needed to cover all vertices such that each vertex belongs to exactly one clique.
    
- **Dominating Clique:** A clique that is also a dominating set (every vertex in the graph is either in the clique or adjacent to a member of it).
    
- **Isomorphic:** Two graphs that have the same structure/connectivity, even if drawn differently.
    

**Key Questions & Answers:**

- **Q: If a vertex is shared by two triangles, how is it handled in a clique partition?**
    
    - **A:** It must be assigned to exactly one of the cliques. While it belongs to two _maximal cliques_, a _partition_ requires all sets to be disjoint (no overlap).
        
- **Q: Why is** $\omega(G) = 2$ **for a Pentagon (**$C_5$**) even though** $C(G) = 3$**?**
    
    - **A:** Because $\omega(G)$ (the clique number) measures the size of the single largest group where everyone knows everyone—which in a pentagon is just an edge (2 nodes). $C(G)$ (partition number) measures the total number of cliques needed to cover all 5 vertices without overlapping.
        
- **Q: What is the independence number** $I(G)$ **of a complete graph** $K_{10}$**?**
    
    - **A:** $I(G) = 1$. In a complete graph, every vertex is connected to every other vertex, so it is impossible to pick even two vertices that aren't adjacent.
        
- **Q: Can an independent set ever be larger than the clique partition number?**
    
    - **A:** No, $I(G) \le C(G)$ always holds. Each vertex in an independent set must be assigned to its own unique clique in a partition because no two independent vertices can ever share the same clique.