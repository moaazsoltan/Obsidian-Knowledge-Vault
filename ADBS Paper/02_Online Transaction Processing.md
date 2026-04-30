---
tags:
aliases:
created: 2026-03-13 15:02:55
modified: 2026-03-13 15:39:43
visit-later: true
parent:
uid:
---
### 1. Core Characteristics: The "Many but Small" Rule

In an OLTP system, the goal is **concurrency** (handling many users at once) and **atomicity** (making sure a payment doesn't fail halfway through).
- **Workload:** Thousands or millions of "point" queries (e.g., `SELECT price FROM products WHERE id=123`).
- **Operations:** Heavy on **Writes, Updates, and Deletes** (Insert a new order, update a balance).
- **Data Volume:** Each individual transaction touches only a tiny sliver of the database (one row or a few related rows).
- **Response Time:** Needs to be sub-second (usually milliseconds). A customer won't wait 10 seconds for a credit card swipe to clear.

### 2. The Golden Standard: ACID Compliance

OLTP systems are defined by their strict adherence to **ACID** properties, which ensures the database remains "sane" even if the power goes out or two people buy the last item at the exact same millisecond:
- **Atomicity:** The whole transaction happens, or none of it does.
- **Consistency:** The database follows all rules (e.g., a bank balance can't be negative).
- **Isolation:** Transactions don't "see" each other's partial work.
- **Durability:** Once it’s committed, the data is safe on disk.
- 