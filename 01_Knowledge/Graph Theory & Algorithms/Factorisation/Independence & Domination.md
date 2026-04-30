---
tags:
aliases:
created: 2025-12-19 15:55:28
modified: 2026-02-09 14:21:13
visit-later: true
parent:
uid:
---
# Independence & Domination


| Concept / Theorem               | Application / Question Trigger                                                                                                                     | **Key Procedure / Computation**                                           |
| :------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------ |
| Domination & Separation         | - Domination is coverage: Any Vertex adjacent to $V_i$ is dominated by V<br>- Independence is Separation: Any other Vertex is independent of $V_i$ |                                                                           |
| Independent Set                 | A subset of vertices in a graph where no two vertices are adjacent (connected by an edge).                                                         |                                                                           |
| Maximal Inepdence Set           | An independent set you can't add to without breaking the rules. This is also a dominating set.                                                     | ![[Obsidian_Management/attachments/Pasted image 20251219202804.png\|400]] |
| Independence Number $I(G)$      | Cardinality of the largest Independent Set (Maximum independent set)                                                                               |                                                                           |
| Arboricity and Planar graphs    | Maximum arboricity of at most 3.                                                                                                                   |                                                                           |
| Minimum Domination set          | A minimum set refers to the absolute smallest cardinality (size) possible, known as the domination number $D(G)$.                                  |                                                                           |
| 1 Arboricity                    | The star graph is a tree (it has no cycles), and the arboricity of any tree or forest is 1.                                                        |                                                                           |
| Finding Minimal Dominating Sets |                                                                                                                                                    |                                                                           |
| inding Maximal Independent Sets |                                                                                                                                                    |                                                                           |
| Dominating Set                  | A subset of vertices where very vertex not in the subset is adjacent to at least one vertex in the subset                                          |                                                                           |
| Minimal Dominating Set          | Contains no proper subset that is also a dominating set                                                                                            | ![[Obsidian_Management/attachments/Pasted image 20251219202730.png\|400]] |
| Domination Number $D(G)$        | Cardinality of the smallest dominating set                                                                                                         |                                                                           |

## Example Problems
- Placing 8 queens on that chessboard so that no queen challenge each other. (Independence problem). 92 maximum independence set. **Finding I(G)**
- Minimum number of queen to place on a chessboard so each square id dominated by at least one queen. **Finding D(G)**
- Community wants to create a committee with all groups represented by 1 person on the committee
	- people vertices
	- groups connected by edges
	- So dominating set that is also an independent set

