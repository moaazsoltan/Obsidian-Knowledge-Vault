---
tags:
aliases:
created: 2025-12-19 15:56:40
modified: 2025-12-19 21:16:30
visit-later: true
parent:
uid:
---
# Cliques
> Sometimes pronounced Cleeks in mathematical Applications

## C(G)
- C(G) is the numebr of cliques in a partition which has the smallest possible number of cliques. 
- All vertices in a clique are dominated by any one of its vertices.
- $I(G) \leq C(G)$

## Cliques

### 1. Why ? (The "Hotel Room" Analogy)

To understand this theorem, think of an **Independent Set** as a group of people who are "enemies" and cannot be in the same room. A **Clique** is like a "room" where everyone is friendly.
- **The Problem:** You have a maximum independent set of  people. Since they are all "enemies," you **cannot** put any two of them into the same clique.  
- **The Result:** Each person in that independent set _must_ go into a different clique. If you have 5 enemies, you need at least 5 cliques to house them.  
- **The Math:** This means the total number of cliques needed to cover everyone () can never be smaller than the number of enemies you have (). It could be equal, or you might need even more cliques to cover the rest of the graph.  
---
### 2. Can a vertex be in 2 cliques?
This depends entirely on whether you are **finding** cliques or **partitioning** the graph:

|**If you are...**|**Can a vertex be in 2 cliques?**|**Why?**|
|---|---|---|
|**Finding Cliques**|**YES** ✅|A vertex can be part of many different "clubs" (maximal cliques) at once. In a triangle-shaped graph connected at one corner, that corner vertex is in both triangles.|
|**Finding** (Partitioning)|**NO** ❌|By definition, a **partition** requires that every vertex belongs to **exactly one** group. You are "assigning" each vertex to a single clique to see how many total groups you need to cover the graph.|

### 💡 Summary for your slides:

- **Clique Partitioning ():** You are forcing every vertex into **one and only one** clique. The goal is to find the _smallest_ number of cliques to do this.
- **The overlap problem:** When we find the value , we are mathematically "breaking" the overlaps. If a vertex _could_ be in two cliques, we pick one and assign it there so that the groups don't overlap (making them "disjoint").  
### 💡 The Difference in Terminology:

It’s easy to mix these up because the names are so similar. Here is the breakdown for your  example:
- **Clique Number** : The biggest _single_ group is an edge (2 nodes).  
- **Clique Partition Number** : You need _three_ separate groups to make sure every node in the pentagon is covered.