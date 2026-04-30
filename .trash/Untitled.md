---
tags:
aliases:
created: 2026-02-28 18:41:05
modified: 2026-02-28 21:33:06
visit-later: true
parent:
uid:
---
## Comprehensive Notes: Advanced Database Query Processing

### Main Takeaway

Database query processing relies on sophisticated optimization techniques and external algorithms (sorting, hashing, joins) to efficiently manage and operate on datasets that often exceed available main memory. This involves breaking down queries into executable plans, processing data through a pipeline of relational operators with a common "iterator" interface, and minimizing costly disk I/O operations.

## 1. Query Processing Overview

* **Goal:** Efficiently execute SQL queries, especially for expensive operations, often achieving 1,000x performance improvement over naïve approaches.
* **Main "Weapons":**

  1. Clever implementation techniques for operators.
  2. Exploiting equivalencies of relational operators.
  3. Using statistics and cost models for plan selection.
* **Subsystem Components (Top-down):**

  * SQL Query: User input.
  * Query Parser: Translates query into internal form, checks syntax, verifies relations.
  * Query Optimizer: Generates/evaluates execution plans.
  * Plan Generator: Creates candidate execution plans.
  * Plan Cost Estimator: Assigns estimated cost to plans.
  * Catalog Manager: Stores schema, statistics, index info (metadata).
  * Query Plan Evaluator: Executes the chosen plan.
  * Relational Operators: Units of operation (e.g., Selection, Projection, Join).
  * Files and Access Methods: Strategies to read/write data from/to disk.
  * Buffer Management: Caching layer for disk blocks/pages in RAM.
  * Disk Space Management: Handles physical storage on disk.
  * DB (Hardware): Actual storage and CPU.

## 2. Query Parser

* **Tasks:**

  * Syntax Checking: Ensures valid SQL.
  * Semantic Checking:

    * Verifies relations, attributes existence in FROM clause.
    * Resolves ambiguous attributes.
    * Performs Type Checking (e.g., can > apply to R.A and 17.5).
  * View Unfolding: Replaces view references with their actual definitions (using Catalog Manager).
* **Output:** Parse Tree (Abstract Syntax Tree), a collection of linked lists representing query components (e.g., SELECT list, FROM list, WHERE conditions). This is a fundamental data structure for subsequent query processing.

## 3. Query Optimizer

* **Goal:** Translate SQL into an efficient "executable query plan" by generating alternative plans, estimating their costs, and choosing a "good enough" plan (not necessarily globally optimal due to search space complexity and time constraints).
* Avoid Worst-Case Scenarios.
* **Cost Estimation:** Primarily based on statistics (from Catalog Manager) and increasingly machine learning models. Estimates result set sizes (selectivity) to plan next steps.
* **Optimization Constraints:** Time-sensitive; optimization time must be proportional to query execution time (e.g., milliseconds for a 2-second query).
* **Caching:** Cursor Cache stores query plans for repeated queries, but plans are invalidated if underlying data changes significantly.
* **Plan Generation Strategy (Bottom-Up):**

  1. Choose Access Method: HeapScan (full table scan) or IndexScan.
  2. Apply WHERE clause filters.
  3. Apply GROUP BY and aggregation (can use sorting or hashing).
  4. Apply HAVING clause filters.
  5. Apply ORDER BY and DISTINCT (can use sorting or hashing; if both, sorting is preferred).
* **Query Plans:** Represent data flow as a pipeline or "box-and-arrow" diagram.

  * Nodes are relational operators.
  * Edges represent flow of tuples.
* **Example:** HeapScan -> Sort -> Distinct for SELECT DISTINCT name, gpa FROM Students.

## 4. Relational Operators (Iterators)

* **Common Interface:** All relational operators are subclasses of an iterator class.

```
Class iterator {
    void init(); // Set up internal state, call init() on children
    tuple next(); // Process next piece of data, return tuple or EOF
    void close(); // Clean up internal state, call close() on children
    iterator inputs[]; // Edges in graph (max 2, usually 1)
    // additional state goes here
}
```

* **Encapsulation:** Any iterator can be an input to any other, enabling flexible pipeline construction (like Lego blocks).
* **Data Flow:** Operators process data bottom-up, consuming from child iterators and producing output for parent iterators.
* **Scan Operator Example:**

  * Reads data from a source (e.g., file on disk).
  * inputs[^1] (the file itself).
  * Applies filter_expr (selection) and proj_list (projection) to tuples.
  * Decision to apply filtering/projection at scan or later is by optimizer.

## 5. External Algorithms (Handling Data Exceeding RAM)

* **Challenge:** Database data often doesn't fit into main memory (RAM), requiring "out-of-core" or external algorithms that interact with disk.
* **Virtual Memory vs. Physical RAM:** Virtual memory (using disk as RAM) is slow for random accesses (milliseconds vs. nanoseconds for real RAM) making in-memory algorithms (e.g., QuickSort) inefficient.
* **Streaming through RAM:**

  * Process data in "chunks" (pages/blocks).
  * Typical RAM Allocation: 1 page for Input Buffer, 1 page for Output Buffer, B-2 pages for Workspace (where B is total buffer pages).
  * Asynchronous I/O: Reads and writes are not lockstep (e.g., compression reads many chunks per write; decompression writes many chunks per read).
* **Rendezvous:** Some algorithms require specific data items to be co-resident in memory at the same time, which is orchestrated by "divide and conquer" strategies.

## 5.1. External Sorting (Sort-Merge Algorithm)

* **Problem:** Sort N pages of data using B buffer pages.
* **Phases:**

  * **Phase 0 (Create Sorted Runs):**

    * Read B pages of input data into RAM.
    * Sort them internally (e.g., QuickSort, Tournament Sort).
    * Write the B sorted pages back to disk as a "sorted run" (or partition).
    * Tournament Sort: Uses a min-heap to produce runs potentially larger than B pages by continuously filling the heap, outputting the minimum, and only starting a new run when a record is encountered that is smaller than the last output record.
    * Number of runs created: ceil(N/B).
  * **Merge Passes (Phase 1, 2, ...):**

    * Merge B-1 sorted runs from the previous pass into larger sorted runs.
    * Allocate 1 page for output buffer, and B-1 pages for input buffers (one for each run being merged).
    * Compares the smallest elements from each of the B-1 input buffers, writes the minimum to the output buffer, and advances the pointer for that run.
    * When an input buffer becomes empty, the next block from its corresponding run is asynchronously read from disk.
* **Cost Analysis:**

  * **Number of Passes:** 1 + ceil(log_(B-1)(N/B))

    * 1: for initial sorting phase (Phase 0).
    * ceil(log_(B-1)(N/B)): for merging phases (log base B-1 because B-1 runs are merged at a time, N/B is initial runs).
  * **Cost per Pass:** 2N I/Os (N reads, N writes for the entire file).
  * **Total Cost:** 2N * (1 + ceil(log_(B-1)(N/B)))
* **Example (N=108 pages, B=5 buffer pages):**

  * Phase 0: ceil(108/5) = 22 sorted runs (each ~5 pages).
  * Pass 1: Merge B-1=4 runs at a time. ceil(22/4) = 6 runs (each ~20 pages).
  * Pass 2: Merge B-1=4 runs at a time. ceil(6/4) = 2 runs (each ~80, ~28 pages).
  * Pass 3: Merge B-1=4 runs at a time (only 2 available). ceil(2/4) = 1 run (108 pages, fully sorted).
  * Total Passes = 1 (Phase 0) + 3 (Merge Passes) = 4.
  * Total I/O Cost = 4 * 2 * 108 = 864 I/Os.
* **Scalability:** The number of passes grows logarithmically with data size, making external sorting highly scalable.
* **Double Buffering (Optimization):**

  * Keeps backup ("shadow") blocks for each input/output buffer.
  * Allows prefetching/background writing to disk asynchronously while the main buffer is being processed.
  * Reduces I/O wait times without necessarily increasing the number of passes.
* **Memory Requirement (for 2-Pass Sort):** Can sort B * (B-1) pages of data using B buffer pages.

## 5.2. Using B+ Trees for Sorting (Alternative)

* If a B+ tree index exists on the column(s) to be sorted.
* **Clustered B+ Tree:**

  * Data records are physically stored in the same order as the index's leaf pages.
  * Good Idea: Very efficient for sorting, often better than external sorting because data is retrieved sequentially from disk. Cost is root to leftmost leaf + sequential read of all leaf pages.
  * Constraint: Only one clustered index per table possible, as physical data order can only be one way.
* **Unclustered B+ Tree:**

  * Index entries point to data records that are scattered across disk.
  * Very Bad Idea: Retrieving records in index order can incur ~1 I/O per data record, which is extremely expensive if many records need to be fetched.

## 5.3. External Hashing

* **Goal:** Group matching records together (e.g., for duplicate elimination, aggregations, joins) without necessarily sorting them. Often cheaper if order is not required.
* **Phases (for 2-Pass Hashing):**

  * **Partitioning Phase:**

    * Use a hash function h_p (coarse-grained) to distribute records from input to B-1 disk-based partitions.
    * All records with the same h_p value go to the same partition.
    * Requires 1 input buffer, B-1 output buffers.
    * Cost: 2N I/Os (read N, write N).
  * **ReHash Phase:**

    * Read each partition one at a time into memory.
    * Build an in-memory hash table using a second hash function h_r (finer-grained) for efficient lookups within the partition.
    * Process matching records in RAM.
    * Cost: 2N I/Os (read N, potentially write N if results are large).
* **Total Cost (for 2-Pass Hash):** 4N I/Os.
* **Memory Requirement (for 2-Pass Hash):** Can hash B * (B-1) pages of data using B buffer pages (assuming even distribution).
* **Handling Overflows:** If a partition is too large to fit in memory (due to data skew or bad h_p function):

  * The overflowed partition must be recursively re-partitioned using a different hash function.
  * Fallback: Use Block Nested Loops Join on the overflowed partitions.

## 5.4. External Sorting vs. External Hashing Comparison

* **Similarities:** Similar memory requirements (e.g., B*(B-1) for 2-pass) and I/O costs.
* **Sorting Pros:**

  * Excellent if input is already partially sorted.
  * Output is sorted (beneficial for ORDER BY, DISTINCT, Sort-Merge Join).
  * Less sensitive to data skew or bad hash functions.
* **Hashing Pros:**

  * Superior for duplicate elimination (scales with number of unique values).
  * Faster if order is not required.
  * Highly parallelizable.
  * Superior if relation sizes differ greatly (e.g., one relation fits entirely in memory).

## 6. Join Operators

* **Challenge:** Joins are very common and can be extremely expensive.
* **Cost Metric:** Primarily number of I/Os.
* **Algorithms:**

## 6.1. Simple Nested Loops Join (SNLJ)

* foreach tuple r in R do foreach tuple s in S do if (r.join_attr == s.join_attr) then add <r, s> to result
* **Cost:** (NumTuples(R) * NumTuples(S)) + NumPages(R) I/Os (worst case). Highly inefficient.
* If one relation fits in memory: NumPages(R) + NumPages(S) I/Os.

## 6.2. Page-Oriented Nested Loops Join (PNLJ)

* foreach page bR in R do foreach page bS in S do foreach tuple r in bR do foreach tuple s in bS do if (r.join_attr == s.join_attr) then add <r, s> to result
* **Cost:** NumPages(R) * NumPages(S) + NumPages(R) I/Os. Better than SNLJ, but still high.

## 6.3. Block Nested Loops Join (BNLJ)

* Optimized for available memory (B buffer pages).
* Uses B-2 pages to hold a "block" of outer relation R, 1 page for inner relation S, 1 page for output.
* foreach block_of_B_2_pages bR in R do foreach page bS in S do ...
* **Cost:** NumPages(R) + ceil(NumPages(R) / (B-2)) * NumPages(S) I/Os. Significantly better.

## 6.4. Index Nested Loops Join (INLJ)

* Requires an index on the join column of the inner relation (S).
* foreach tuple r in R do Use index on S.join_attr to find matching s tuples; add <r, s> to result
* **Cost:** NumPages(R) + (NumTuples(R) * Cost_of_Probing_Index_on_S).
* Cost_of_Probing_Index_on_S depends on index type (e.g., ~1.2 I/Os for hash index, 2-4 for B+ tree) and whether the index is clustered (1 I/O per matching page) or unclustered (up to 1 I/O per matching tuple).
* Performance varies greatly.

## 6.5. Sort-Merge Join (SMJ)

* **Algorithm:**

  1. Sort both relations R and S on their respective join columns.
  2. Merge the sorted relations: Scan R and S simultaneously, advancing pointers, and outputting  <r, s> tuples when join attributes match.
* **Cost:** Cost(External_Sort_R) + Cost(External_Sort_S) + (NumPages(R) + NumPages(S)) (for merge).
* Refinement: Can combine final merging phase of sorting with the join merge.
* Particularly useful if inputs are already sorted or if the output needs to be sorted. Less sensitive to data skew than Hash Join.

## 6.6. Hash Join

* **Algorithm:**

  1. Partitioning Phase: Partition both relations R and

```
```
