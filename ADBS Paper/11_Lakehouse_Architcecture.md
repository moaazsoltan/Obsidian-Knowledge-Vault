---
tags:
aliases:
created: 2026-04-05 18:47:03
modified: 2026-04-06 09:52:59
visit-later: true
parent:
uid:
---
The **lakehouse architecture** is a modern design that unifies data warehousing and advanced analytics into a single open platform. It is characterized by a specialized **metadata layer** that sits between the compute and storage layers.

In a disaggregated cloud database, this architecture functions as follows:

- **Metadata Management**: The metadata layer supports essential database functions such as transaction management, data quality enforcement, and data governance.
    
- **Bridge Layer**: It acts as a middle layer that can handle operations closely tied to storage that are difficult to push directly into the storage service itself.
    
- **Unified Storage**: It typically involves high-performance ACID (Atomicity, Consistency, Isolation, Durability) table storage built over standard cloud object stores like S3.
    
- **Efficiency**: Similar to a computation pushdown layer, it helps manage data organization without requiring a full migration from existing storage systems.