---
tags:
aliases:
created: 2026-02-28 21:41:10
modified: 2026-03-01 02:16:56
visit-later: true
parent:
uid:
---
Here’s a **study guide** / “what to know for the quiz” outline for **Week 2: Query Processing (Part I)**. (Source slides: )

---

## 1) Why query processing matters

* DB operations can be **expensive**, but “smart” execution can improve performance massively (even ~1000× vs naïve). 
* The big tools DBMSs use:

  1. **Clever operator implementations**
  2. **Equivalences / rewrites** of relational operators
  3. **Statistics + cost models** to choose among alternatives 

---

## 2) The cost-based query subsystem (big picture architecture)

A typical pipeline looks like:

* **Query Parser** → **(often) heuristics-based rewriting** → **Query Optimizer** (Plan Generator + Plan Cost Estimator) → **Query Plan Evaluator** 
* Optimizer relies on the **catalog** (schema + statistics). 

**Quiz angle:** Be able to name the components and what information they consume (e.g., stats/index info drives cost estimation).

---

## 3) Basic steps in query processing

### A) Parsing & translation

* Translate SQL into an internal form, then into **relational algebra**. 
* Parser checks: **syntax** and verifies **relations** exist. 

### B) “Along with parsing…” semantic checks + view unfolding

* Do projected attributes exist? Any **ambiguous attributes**? **Type checking** (e.g., `R.A > 17.5`). 
* **Expand (unfold) views**, producing an unfolded query for optimization/execution. 

### C) Optimization

* Goal: find the **cheapest evaluation plan**. 

### D) Evaluation (execution)

* The execution engine runs the chosen plan and returns results. 

---

## 4) Query plans: what they are and how to read them

* The optimizer translates SQL into **query plans**; the executor acts like an **interpreter** for these plans. 
* Plans are **box-and-arrow dataflow diagrams**:

  * Each box = **relational operator**
  * Edges = flow of tuples (with specific columns) 

### Logical plan example (what it shows)

In the Movie/Plays/Reviews example, the query is broken into predicates, then turned into a **logical operator tree** with selections (σ), joins (⋈), and projection (π). 

---

## 5) “Cookbook” query optimization order (single/multi-operator pipeline)

A practical bottom-up way to build a plan:

1. Choose an **access method** (HeapScan vs IndexScan) 
2. Apply **WHERE filters** 
3. Do **GROUP BY + aggregation** (choice: **sorting vs hashing**) 
4. Apply **HAVING filters** 
5. **Sort** for ORDER BY / DISTINCT

   * If there’s **no ORDER BY**, DISTINCT can be done via **hashing** 

**Quiz angle:** They love asking “Where does DISTINCT happen?” or “When would you prefer hashing vs sorting?”

---

## 6) Iterator model (how operators execute)

Operators follow an iterator interface:

* `init()`
* `next()` → returns one tuple at a time
* `close()`
* `inputs[]` edges are represented as child iterators (max 2, usually 1). 

**Key idea:** encapsulation—any iterator can feed into any other. 

### Scan operator specifics (common exam favorite)

Scan does selection + projection (but **not** duplicate elimination):

* `init()`: setup state; call child `init()` (often opens file) 
* `next()`: keep calling child `next()` until a qualifying tuple or EOF; keep fields in `proj_list`; skip tuples failing `filter_expr`; return tuple or EOF 
* `close()`: call child `close()` + cleanup 

---

## 7) I/O thinking: streaming vs rendezvous (out-of-core mindset)

### Streaming through RAM (“map” style)

Goal: compute `f(x)` per record while minimizing RAM and I/O calls:

* read chunk → input buffer
* write results → output buffer
* refill / flush as needed
  Reads/writes aren’t necessarily in lockstep. 

### Rendezvous (time-space co-residency)
Some algorithms require certain items to be **in RAM at the same time**, which streaming alone doesn’t guarantee. 

### Divide & Conquer RAM allocation with B pages

Typical assumption:

* total RAM = **B pages**
* 1 input buffer page + 1 output buffer page
* **B−2 workspace pages** 

Two-phase pattern:
* Phase 1: “streamwise” divide into about **N/(B−2)** megachunks and write them out 
* Phase 2: process each megachunk individually 

---

## 8) Sorting (major topic in this part)

Why sorting matters:

* Needed for sorted output, duplicate elimination, **sort-merge join**, and bulk loading a B+ tree. 
  Sorting also motivates **external (out-of-core)** algorithms (e.g., 100TB data, 100GB RAM). 

### A) 2-way external merge sort

* **Pass 0:** read a page, sort it, write it → produces **1-page runs** (uses only one buffer page). 
* **Merge passes:** require **3 buffer pages** (2 inputs + 1 output) and merge runs pairwise into runs **twice as long** each pass. 

**Cost formulas (as shown):**

* Each pass reads + writes the whole file, so total I/O cost is:
  **2N ( ⌈log₂ N⌉ + 1 )** (reads+writes), where N = # pages. 
  (Interpretation: +1 accounts for Pass 0; then ⌈log₂N⌉ merge passes.)

### B) Internal sorting (in-memory step)

* Quicksort is common; alternative: tournament/heap sort. 
* Heap/tournament idea: build min-heap from B blocks, repeatedly output smallest, insert new record, etc. 

### C) General external merge sort (B buffer pages)

How to use more RAM buffers:

* **Pass 0:** use **B** pages to produce sorted runs of size **B pages** each. 
* **Passes 1..:** merge **B−1 runs** at a time (needs B−1 input buffers + 1 output buffer). 

**Cost rule:**
* Cost = **2N × (#passes)**. 

Example in slides (good to practice):
* B=5, N=108 pages → Pass 0 creates 22 runs; then merges down until sorted in **4 passes** total. 

### D) Double buffering (performance tweak)

* Prefetch into a “shadow block” to reduce waiting on I/O; may increase passes, but often still 2–3 passes in practice. 

### E) Two-pass sorting limit (important!)
How big a file can be sorted in **two passes** with B buffers?

* Run size after Pass 0: **B**
* In Pass 1 you can merge up to **B−1 runs**
  ➡️ max size sortable in 2 passes = **B(B−1)** pages. 

---

## 9) Using a B+ tree index to “sort”

If a table has a B+ tree index on the sort key:

* You can retrieve records in order by traversing leaf pages. 
* **Clustered B+ tree:** good idea. 
* **Unclustered B+ tree:** can be very bad (often ~1 I/O per record). 

B+ tree properties (quick recall):

* Insert/delete cost ~ **log_F N**, height-balanced; min ~50% occupancy (except root); node size constraints; supports equality + range searches. 

Clustered vs unclustered sorting cost intuition:

* Clustered: go root → leftmost leaf, then read leaf pages sequentially (often *better than external sort*). 
* Unclustered: leaf gives RIDs pointing all over the table → random I/O explosion. 

---

## Quick “likely quiz prompts” to test yourself

* Define: **logical query plan** vs “SQL string”; what are nodes/edges in the plan? 
* What happens during parsing besides syntax checking? 
* Explain the **iterator interface** and how Scan’s `next()` works. 
* External sort: compute **#passes** and **I/O cost** for given N and B. 
* What’s the max N for **2-pass** sort with B buffers? 
* Why clustered vs unclustered B+ tree matters for sorting? 

---

Whenever you get “iffy” on something, paste the slide snippet or tell me **which page/topic** (e.g., “general external merge sort passes formula”), and I’ll walk through it with a concrete example.
