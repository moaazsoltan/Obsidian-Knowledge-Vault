---
tags:
aliases:
created: 2026-04-06 10:58:09
modified: 2026-04-06 11:05:22
visit-later: true
parent:
uid:
---
To understand quorum-based voting, it helps to think of it as a **democratic system for data**. Instead of requiring every single copy of data to be updated at once (which is slow) or only one copy (which is risky), you require a "majority" or a specific number of "votes" to consider an action successful.

### The Core Components

The protocol uses three main variables to manage consistency:

- **$V$**: The total number of copies (replicas) of the data.
    
- **$V_w$**: The **Write Quorum**. This is the minimum number of nodes that must acknowledge a write for it to be considered "durable" or finished.
    
- **$V_r$**: The **Read Quorum**. This is the minimum number of nodes you must check when you want to read the data.
    

---

### The Two Golden Rules

For the system to stay consistent and avoid data errors, it must follow these two mathematical rules:

#### 1. The Overlap Rule ($V_r + V_w > V$)

This rule ensures that your **Read** set and your **Write** set always share at least one node in common.

- **Why it matters:** If you write to $V_w$ nodes and later read from $V_r$ nodes, and the sum of those two groups is greater than the total number of nodes available ($V$), there is no way for the two groups to be completely separate.
    
- **The Result:** At least one node in your read group is guaranteed to have the "newest version" from the last write.
    

#### 2. The Conflict Rule ($V_w > V/2$)

This rule states that a write quorum must be more than half of the total nodes.

- **Why it matters:** This prevents a "split-brain" scenario where two different writers could update different halves of the system at the same time without knowing about each other.
    
- **The Result:** Only one "majority" can exist at a time, ensuring that every write is aware of the previous most recent write.
    

---

### Real-World Example: Standard vs. Aurora

The paper notes that while many systems use a simple $2/3$ model, they found it insufficient for cloud-scale failures:

|**Feature**|**Standard "3-Copy" Model**|**Amazon Aurora Model**|
|---|---|---|
|**Total Votes ($V$)**|3|6|
|**Write Quorum ($V_w$)**|2|4|
|**Read Quorum ($V_r$)**|2|3|
|**Resilience**|Can lose 1 node.|Can lose an entire Data Center (AZ) + 1 node without losing data.|

By using $V=6$, Aurora ensures that even if an entire Availability Zone (2 nodes) goes offline, they still have 4 nodes left to reach a write quorum, or 3 nodes to reach a read quorum.