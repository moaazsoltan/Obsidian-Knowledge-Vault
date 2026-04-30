---
tags:
  - "#flashcards/graphtheory/factorisation"
aliases:
created: 2025-12-20 00:46:58
modified: 2026-02-09 20:58:25
visit-later: true
parent:
uid:
---
## Section: Arboricity Core Definitions 

What is a forest in graph theory?  
?  
A graph with no cycles (acyclic). A forest can be one or more disjoint trees.

A “forest” is defined by having ==no cycles==.

What is arboricity of a graph (conceptually)?  
?  
A measure of how dense a graph is with respect to cycles: the minimum number of forests needed to partition the edges of the graph.

Arboricity is the minimum number of ==forests== into which the edges of a graph can be partitioned.

What does “edge-disjoint” mean in the context of decomposing a graph into forests?
?
No edge is reused in more than one forest in the decomposition.
<!--SR:!2025-12-21,1,230-->

A spanning tree is ==acyclic== and includes ==every vertex== of the graph.
<!--SR:!2025-12-21,1,230!2025-12-23,3,250-->

If a graph has arboricity 1, what does that tell you about the graph?  
?  
The graph itself is a forest (it has no cycles).

Arboricity ==1== means the graph is itself a ==forest==.


## Section: Nash–Williams Arboricity Formula :contentReference[oaicite:1]{index=1}

State the Nash–Williams arboricity formula in terms of subgraphs.  
?  
\[
a(G)=\max_{H\subseteq G,\ |V(H)|\ge 2}\left\lceil \frac{|E(H)|}{|V(H)|-1}\right\rceil
\]

In Nash–Williams, you maximize over all ==subgraphs== \(H\subseteq G\) with \(|V(H)|\ge 2\).

In the Nash–Williams expression \(\left\lceil \frac{|E(H)|}{|V(H)|-1}\right\rceil\), what does the “\(-1\)” correspond to?  
?  
It’s the “tree threshold”: a tree on \(|V(H)|\) vertices has \(|V(H)|-1\) edges.

Nash–Williams uses a ==ceiling==, not rounding down.

For a “non-trivial graph” using Nash–Williams, what is \(e_n\) in the note’s wording?  
?  
The maximum number of edges in any subgraph of \(G\) that has \(n\) vertices.

In the note’s shortcut, arboricity is \(\max_n \frac{e_n}{n-1}\) where \(e_n\) is the max edges in an ==\(n\)-vertex subgraph==.

Which subgraphs matter most when applying Nash–Williams in practice?  
+++  
A) Only spanning subgraphs  
B) Only induced subgraphs  
C) Subgraphs that make \(|E(H)|/(|V(H)|-1)\) as large as possible  
D) Only subgraphs with exactly one cycle  
?  
C — You search for the subgraph(s) that maximize the ratio.

Why does Nash–Williams look at all subgraphs \(H\subseteq G\) rather than only \(H=G\)?  
?  
Because some subgraph can be denser (higher \(|E(H)|/(|V(H)|-1)\)) than the whole graph and therefore determines the arboricity.

In Nash–Williams, the “worst” (densest) subgraph controls ==arboricity==.
<!--SR:!2025-12-21,1,230-->

For a complete bipartite graph \(K_{m,n}\), what ratio appears in the notes for arboricity computations?
?
$\left\lceil \frac{mn}{m+n-1}\right\rceil$

For \(K_{m,n}\), the numerator in the ratio is ==\(mn\)==.


## Section: Cliques — Definitions and Key Numbers 

What is a clique?
?
A subset of vertices where every pair of vertices is adjacent; equivalently, it forms a complete induced subgraph.
<!--SR:!2025-12-21,1,230-->

A clique is an induced subgraph that is ==complete== (\(K_n\)).

What does the clique number \(\omega(G)\) represent?  
?  
The number of vertices in a maximum clique of \(G\) (i.e., the size of the largest clique).

\(\omega(G)\) is the size (cardinality) of a ==maximum clique==.

Distinguish “maximal clique” vs “maximum clique.”  
?  
Maximal: cannot be extended by adding a vertex (locally unexpandable).  
Maximum: has the largest possible size among all cliques in the graph (globally largest).

“Maximal” is a ==local== property; “maximum” is a ==global== property.

Which statement is correct?
+++
A) Every maximal clique is also a maximum clique
B) Every maximum clique is maximal
C) Maximal and maximum mean the same thing
D) A maximum clique can always be extended
?
B — A largest clique can’t be extended, so it must be maximal.
<!--SR:!2025-12-21,1,230-->

Why is finding a maximum clique in large graphs considered “hard” in the notes?  
?  
Because it is NP-complete: the number of vertex combinations to check grows exponentially as the graph grows.

Maximum clique is noted as ==NP-Complete== to find (in general).

What does “isomorphic graphs” mean?  
?  
Two graphs that have the same structure/connectivity even if drawn differently.

Isomorphic graphs have the same ==connectivity structure==, just relabeled/rearranged visually.
<!--SR:!2025-12-21,1,230-->


## Section: Clique Partitioning \(C(G)\) and Overlap Rules 

Define the clique partition number \(C(G)\).  
?  
The minimum number of cliques needed to cover all vertices such that each vertex belongs to exactly one clique (a vertex-partition into cliques).

\(C(G)\) is the minimum number of cliques in a ==partition== of \(V(G)\).

Can a vertex belong to two cliques when you are (i) finding cliques and (ii) forming a clique partition?  
?  
(i) Finding cliques: yes, a vertex can be in multiple cliques.  
(ii) Partitioning: no, each vertex must be assigned to exactly one clique.

In clique partitioning, cliques must be ==disjoint on vertices==.

If two maximal cliques overlap (share a vertex), what must you do in a clique partition?  
?  
Assign the shared vertex to exactly one clique (break the overlap), because partitions cannot overlap.

In a clique partition, overlapping maximal cliques force you to ==choose one assignment== for shared vertices.

Why is it true that “all vertices in a clique are dominated by any one of its vertices”?  
?  
Because in a clique every vertex is adjacent to every other vertex, so one chosen vertex is adjacent to all other vertices in that clique.

Inside a clique, any vertex is adjacent to ==all other clique vertices==.

Which best describes \(C(G)\)?  
+++  
A) Size of the largest clique  
B) Minimum number of cliques that partition the vertex set  
C) Maximum number of disjoint cliques you can find  
D) Minimum number of edges needed to form cliques  
?  
B — It’s a minimum clique cover that is a partition (each vertex in exactly one clique).


## Section: Independence Sets and Their Relationship to Cliques 

What is an independent set?  
?  
A subset of vertices where no two vertices are adjacent (no edges between any pair in the set).

An independent set has ==no adjacent pair== of vertices.

What is the independence number \(I(G)\)?  
?  
The cardinality (size) of the largest independent set in \(G\).

\(I(G)\) is the size of a ==maximum independent set==.

Explain the inequality \(I(G)\le C(G)\) in words.  
?  
Vertices in an independent set cannot share a clique (since cliques require adjacency between all pairs), so each independent vertex needs a different clique in any clique partition; therefore the number of cliques in a minimum partition must be at least the size of a maximum independent set.

The “hotel room / enemies” idea encodes \(I(G)\ ==\le== C(G)\).

Which statement matches the notes?  
+++  
A) \(C(G)\le I(G)\) always  
B) \(I(G)\le C(G)\) always  
C) \(I(G)=C(G)\) always  
D) No fixed relationship exists  
?  
B — Independent vertices can’t share a clique in a partition.

What is a dominating set?
?
A subset of vertices such that every vertex not in the subset is adjacent to at least one vertex in the subset.
<!--SR:!2025-12-21,1,230-->

A dominating set “covers” the graph via ==adjacency==.
<!--SR:!2025-12-21,1,230-->

What is a dominating clique?  
?  
A clique that is also a dominating set: every vertex is either in the clique or adjacent to a vertex in the clique.

A dominating clique is both a ==clique== and a ==dominating set==.
<!--SR:!2000-01-01,1,250!2025-12-21,1,230-->


## Section: Domination vs Independence — Minimal/Minimum and Maximal/Maximum :contentReference[oaicite:5]{index=5}

Contrast “domination” vs “independence” in one sentence (as in the notes).  
?  
Domination is coverage (neighbors are dominated), while independence is separation (no adjacent vertices within the set).

Domination is ==coverage==; independence is ==separation==.

What is a maximal independent set (as described in the notes)?  
?  
An independent set you cannot add any vertex to without breaking independence; in the notes it’s also a dominating set.

In the notes, a ==maximal independent set== is also a ==dominating set==.
<!--SR:!2025-12-21,1,230!2000-01-01,1,250-->

What is the difference between “minimal dominating set” and “minimum dominating set”?  
?  
Minimal dominating set: no proper subset is dominating (cannot remove any vertex and still dominate).  
Minimum dominating set: has the smallest possible size among all dominating sets (its size is \(D(G)\)).

“Minimal” means ==no proper subset works==; “minimum” means ==smallest size overall==.

What is the domination number \(D(G)\)?  
?  
The cardinality (size) of a smallest (minimum) dominating set.

\(D(G)\) is the size of a ==minimum dominating set==.

Which is true?  
+++  
A) Every minimal dominating set has size \(D(G)\)  
B) Every minimum dominating set is minimal  
C) “Minimal” and “minimum” are the same  
D) A minimum dominating set can contain a smaller dominating subset  
?  
B — A smallest dominating set can’t have a smaller dominating subset inside it.

What kind of graph has arboricity 1, and what common example is mentioned?  
?  
Any tree or forest has arboricity 1; the notes mention the star graph as a tree, hence arboricity 1.

A star graph is a ==tree==, so its arboricity is ==1==.

In the “8 queens” examples, which task corresponds to independence and which to domination?  
?  
Placing 8 queens so none attack each other is an independence problem (finding a large independent set).  
Placing the minimum number of queens so every square is covered is a domination problem (finding a small dominating set).

“No queens attack” → ==independence==; “every square covered” → ==domination==.

A committee problem where members represent groups and you want non-overlap plus coverage corresponds to finding a set that is both ==independent== and ==dominating==.


## Section: n-Factorisation and 1-Factors (Perfect Matchings) :contentReference[oaicite:6]{index=6}

What is an n-factor (as described in the notes)?  
?  
A spanning subgraph in which every vertex has degree n.

An n-factor is a ==spanning subgraph== where every vertex has degree ==n==.

What is n-factorisation?  
?  
Decomposing a graph into components (spanning subgraphs) each of which is an n-factor, with the components being disjoint (no edge reused between components).

In an n-factorisation, components are ==edge-disjoint== spanning subgraphs.

Define a 1-factor in general graphs using the note’s conditions.  
?  
A spanning subgraph where every vertex has degree 1, and it requires an even number of vertices.

A 1-factor is a ==perfect matching== (degree 1 at every vertex).

Which condition is necessary for a graph to have a 1-factor (as stated in the notes)?  
+++  
A) \(|V|\) is odd  
B) \(|V|\) is even  
C) Every vertex has degree 2  
D) The graph must be bipartite  
?  
B — A 1-factor needs an even number of vertices.

The note states \(K_{2n}\) can be 1-factorable but \(K_{2n+1}\) cannot because \(|V|\) must be ==even==.

For bipartite graphs, what condition is given for having a 1-factor?  
?  
The two parts must have equal size: \(m=n\). If \(m\ne n\), there is no 1-factor.

A bipartite 1-factor requires ==equal part sizes== (\(m=n\)).

Which statement matches the notes for bipartite graphs?  
+++  
A) If \(m\ne n\), a 1-factor always exists  
B) If \(m=n\), a 1-factor never exists  
C) Any regular bipartite graph \(K_{n,n}\) is 1-factorable  
D) Bipartite graphs cannot have perfect matchings  
?  
C — Regular bipartite \(K_{n,n}\) is 1-factorable.

According to the notes, what extra guarantee is mentioned: “If a graph is 2-connected and is 1-factorable, then…”  
?  
It has at least two 1-factors.

In the notes: 2-connected + 1-factorable ⇒ at least ==2== 1-factors.
<!--SR:!2025-12-21,1,219-->


## Section: Tutte’s Theorem Idea (Perfect Matching Condition) :contentReference[oaicite:7]{index=7}

State the core idea of Tutte’s Theorem as written in the notes.
?
A graph has a perfect matching (is 1-factorable) iff for every set of vertices you remove, the number of remaining components with an odd number of vertices is less than or equal to the number of vertices removed.
<!--SR:!2025-12-21,1,230-->

Tutte’s condition compares #odd components in \(G-S\) to ==\(|S|\)==.

In Tutte’s theorem framing, the components that matter are those with an ==odd number of vertices==.

Which best captures Tutte’s theorem (note version)?  
+++  
A) A graph has a perfect matching iff it is bipartite  
B) A graph has a perfect matching iff removing any \(S\) creates fewer odd components than \(|S|\)  
C) A graph has a perfect matching iff it has no cycles  
D) A graph has a perfect matching iff it is complete  
?  
B — It’s an odd-component vs removed-vertex condition.
