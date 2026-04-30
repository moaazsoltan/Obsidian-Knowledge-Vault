---
tags:
aliases:
created: 2026-02-28 16:02:04
modified: 2026-03-02 14:41:51
visit-later: true
parent:
uid:
---

## 1) Why query processing matters

* DB operations can be **expensive**, but “smart” execution can improve performance massively (even ~1000× vs naïve). 
* The big tools DBMSs use:
	  1. **Clever operator implementations**
	  2. **Equivalences / rewrites** of relational operators
	  3. **Statistics + cost models** to choose among alternatives 

## 2) The cost-based query subsystem (big picture architecture)
A typical pipeline looks like:
* **Query Parser** → **(often) heuristics-based rewriting** → **Query Optimizer** (Plan Generator + Plan Cost Estimator) relying on **catalog** (schema + statistics) → **Query Plan Evaluator** 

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

![[Obsidian_Management/attachments/Pasted image 20260228222345.png|419]]

## 4) Query plans: what they are and how to read them

* The optimizer translates SQL into **query plans**; the executor acts like an **interpreter** for these plans. 
* Plans are **box-and-arrow dataflow diagrams**:
  * Each box = **relational operator**
  * Edges = flow of tuples (with specific columns) 

## 5) “Cookbook” query optimization order (single/multi-operator pipeline)

A practical bottom-up way to build a plan:

1. Choose an **access method** (HeapScan vs IndexScan) 
2. Apply **WHERE filters** 
3. Do **GROUP BY + aggregation** (choice: **sorting vs hashing**) 
4. Apply **HAVING filters** 
5. **Sort** for ORDER BY / DISTINCT

   * If there’s **no ORDER BY**, DISTINCT can be done via **hashing** 

## 6) Iterator model (how operators execute)

Operators follow an iterator interface:

* `init()`
* `next()` → returns one tuple at a time
* `close()`
* `inputs[]` edges are represented as child iterators (max 2, usually 1). 

**Key idea:** encapsulation—any iterator can feed into any other. 

### Scan operator specifics (common exam favourite)

Scan does selection + projection (but **not** duplicate elimination):

* `init()`: setup state; call child `init()` (often opens file) 
* `next()`: keep calling child `next()` until a qualifying tuple or EOF; keep fields in `proj_list`; skip tuples failing `filter_expr`; return tuple or EOF 
* `close()`: call child `close()` + cleanup 

## 7) I/O thinking: streaming vs rendezvous (out-of-core mindset)

### Streaming through RAM (“map” style)

Goal: compute `f(x)` per record while minimizing RAM and I/O calls:

* read chunk → input buffer
* write results → output buffer
* refill / flush as needed
  Reads/writes aren’t necessarily in lockstep. 

### Rendezvous (time-space co-residency)
Some algorithms require certain items to be **in RAM at the same time**, which streaming alone doesn’t guarantee. 

### A quick mental model
- **Streaming:** “I can decide what to do with each row _alone_.”
- **Rendezvous:** “I can’t decide until I bring _related rows together_ in memory.”

So “time-space co-residency” means:
- **same time** = simultaneously in RAM
- **same space** = accessible in the working set/buffers together

### Divide & Conquer RAM allocation with B pages
Typical assumption:
* total RAM = **B pages**
* 1 input buffer page + 1 output buffer page
* **B−2 workspace pages** 

Two-phase pattern:
* Phase 1: “streamwise” divide into about **N/(B−2)** megachunks and write them out 
* Phase 2: process each megachunk individually 







___
## Subsystem Components (Top-down)

* **SQL Query:** User input.
* **Query Parser:** Translates query into internal form, checks syntax, verifies relations.
* **Query Optimizer:**  Translates SQL to special internal language which is the query plan. Generates/evaluates execution plans.
	* **Query executor** is an interpreter for the query plans
* **Plan Generator:** Creates candidate execution plans.
* **Plan Cost Estimator:** Assigns estimated cost to plans.
* **Catalog Manager:** Stores schema, statistics, index info (metadata).
* **Query Plan Evaluator:** Executes the chosen plan.
* **Relational Operators:** Units of operation (e.g., Selection, Projection, Join).
* **Files and Access Methods:** Strategies to read/write data from/to disk.
* **Buffer Management:** Caching layer for disk blocks/pages in RAM.
* **Disk Space Management:** Handles physical storage on disk.
* **DB (Hardware):** Actual storage and CPU.

## Query Optimiser 
- Query optimiser translates SQL to special internal language which is the query plan
- Query plan is created using relationship algebra from the original query
- Query executor is the interpreter of the query plan


## Index Sizes
100 GB data -> index size is 100 of Mbs
- Tree index: Pre sorted
- Hash index: Not sorted

