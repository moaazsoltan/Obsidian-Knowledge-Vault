---
tags:
aliases:
created: 2026-04-06 17:28:31
modified: 2026-04-06 17:28:31
visit-later: true
parent:
uid:
---
---

**Dageville et al. "The Snowflake Elastic Data Warehouse." SIGMOD '16, 2016.**

**Summary:** Dageville et al. (2016) present Snowflake, a cloud-native data warehouse built from scratch specifically for OLAP workloads, designed around a novel multi-cluster, shared-data architecture. The central argument is that traditional shared-nothing data warehouses are fundamentally ill-suited for the cloud because they tightly couple compute and storage, making elastic scaling impossible without expensive data reshuffling. Snowflake's solution is to separate these concerns entirely: storage is handled by Amazon S3 as an infinite, durable, independently scalable layer, while compute is provided through ephemeral virtual warehouses (VWs) — clusters of EC2 instances that can be created, resized, or destroyed at any time without affecting stored data. Multiple independent virtual warehouses can query the same shared data simultaneously, providing workload isolation without data duplication. Each worker node maintains a local SSD cache using consistent hashing to maximize cache hit rates, and employs a file stealing mechanism to handle straggler nodes during query execution. The query execution engine is columnar, vectorized, and push-based, optimized for analytical workloads. Snowflake additionally supports semi-structured data natively through a VARIANT type with automatic schema inference and columnar storage, enabling schema-less data to be queried at near-relational performance. Dageville et al. (2016) also introduce time travel and zero-copy cloning features built on MVCC snapshots, and describe a hierarchical end-to-end encryption model. The system runs millions of queries per day over multiple petabytes of data in production.

**Drawbacks:** Snowflake's architecture is designed exclusively for OLAP analytical workloads and is not suited for high-frequency OLTP transaction processing. While compute and storage scale independently, memory is not disaggregated — it remains coupled to compute nodes within virtual warehouses, meaning memory cannot be scaled independently from CPU. This is a limitation that more recent systems like PolarDB Serverless directly address. Additionally, Snowflake's reliance on Amazon S3 as its storage backend introduces higher access latency compared to purpose-built storage services, and the paper provides limited quantitative benchmarking against competing cloud warehouse systems. The paper also acknowledges that resource management and workload isolation across virtual warehouses were identified as areas requiring further development.

**How this paper differs:** Dageville et al. (2016) focus on the architectural design of a single OLAP system and its elasticity benefits, but do not address serverless resource management, memory disaggregation, or cross-vendor architectural comparisons. My planned survey covers both OLTP and OLAP disaggregated systems, positioning Snowflake as an early and influential example of compute-storage separation while comparing how later systems extended this model — particularly in serverless scaling and finer-grained resource disaggregation that Snowflake does not address.

---

One thing worth noting for your presentation: Snowflake is the clearest contrast to Aurora on your list. Aurora disaggregates storage for OLTP with a single writer, Snowflake disaggregates compute for OLAP with multiple independent clusters. That contrast will land well in your slides.