---
tags:
aliases:
created: 2026-04-06 10:34:29
modified: 2026-04-06 12:17:11
visit-later: true
parent:
uid:
---
## Data
[[ADBS Paper/18_Data_base_Cache_miss|18_Data_base_Cache_miss]]

Another source iof interference is transaction commitment when applying the 2 phase commit protocol. Where a block amplified by the latency resulting from   distribution across multiple data centers.


![[Obsidian_Management/attachments/Pasted image 20260406103913.png||550]]

One measure of durability is the ability of a database to self-heal / repair in failure states. This could be a specific sotrage unit, a node


## Part 1: Review of Related Papers

**Verbitski, Alexandre, et al. "Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases." _SIGMOD '17: Proceedings of the 2017 ACM International Conference on Management of Data_, May 2017, pp. 1041-1052.**

### Summary

Traditional relational databases were designed for an era where compute and storage were physically tethered, leading to significant bottlenecks when moved to the cloud. In these monolithic setups, scaling or recovering from failure required moving massive amounts of data across the network, which is slow and expensive. Amazon Aurora addresses this by introducing a "log-is-the-database" philosophy, where the core innovation is pushing redo log processing down to a purpose-built, multi-tenant storage tier. By decoupling the database engine from the storage layer, Aurora only sends redo log records over the network instead of full database pages, which reduces network I/O traffic by an order of magnitude.

Aurora replicates data six ways across three Availability Zones (AZs) to ensure high durability. It uses a 4/6 write quorum and a 3/6 read quorum, allowing the system to survive the loss of an entire AZ plus an additional node without losing data. To manage the overhead of this massive replication, the storage layer is segmented into 10GB chunks that repair themselves independently and asynchronously. This architecture eliminates the need for traditional, heavy-weight operations like checkpointing and synchronous page writes, resulting in near-instant crash recovery. Benchmarks show that Aurora can achieve up to 5x the throughput of standard MySQL while maintaining significantly lower replica lag.

### Strengths and Drawbacks

The primary strength of the paper is its clear demonstration of how offloading the "lower quarter" of the database engine to a smart storage tier solves the network bottleneck inherent in cloud environments. It provides compelling empirical evidence, showing a 35x increase in transaction throughput compared to traditional mirrored MySQL configurations. Furthermore, the system’s ability to perform "Zero-Downtime Patching" by spooling application state is a major practical advantage for real-world SaaS applications.

However, a drawback of the paper is that it focuses exclusively on a single-writer architecture. While it scales reads effectively through replicas, it does not address the complexities of multi-writer horizontal scaling for writes, which is a common requirement for global-scale applications. Additionally, while the paper discusses the theoretical benefits of the quorum model, it provides limited detail on the specific costs or performance penalties incurred when a storage node actually becomes a "hot" outlier or when a full AZ failure occurs in a production environment.

### Novelty

At the time of publication, Aurora's novelty lay in its aggressive move away from the "shared-nothing" or "shared-disk" architectures common in distributed databases. While earlier systems decoupled storage, they often still treated the storage layer as a "dumb" block device. Aurora was unique in making the storage layer "database-aware" by offloading the log applicator itself. This shifted the consensus and recovery logic from the database engine to the storage fleet, effectively turning the log into the primary data source and making the data pages merely a cached materialization of that log.

---

**MLA Citation for Bibliography:**

Verbitski, Alexandre, et al. "Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases." _SIGMOD '17: Proceedings of the 2017 ACM International Conference on Management of Data_, ACM, 2017, pp. 1041-52. _ACM Digital Library_, [https://doi.org/10.1145/3035918.3056101](https://doi.org/10.1145/3035918.3056101).

Would you like me to summarize another paper using this same format?
___

### Summary
Traditional relational databases were designed for an era where compute and storage were physically tethered, leading to significant bottlenecks when moved to the cloud. In these monolithic setups, scaling or recovering from failure required moving massive amounts of data across the network, which is slow and expensive. Verbitski et al. (2017) the authors pose that the network is the bottleneck in distributed Databases  and design Amazon Aurora to address this by introducing a "log-is-the-database" philosophy, where the core innovation is pushing redo log processing down to a purpose-built, multi-tenant storage tier. The storage nodes apply these logs asynchronously to reconstruct pages, offloading crash recovery, backup, and page materialization entirely from the database engine. By decoupling the database engine from the storage layer, Aurora only sends redo log records over the network instead of full database pages, which reduces network I/O traffic by an order of magnitude. 

- In the context of Amazon Aurora, redo refers to a stream of log records that describe specific changes made to the data, which are sent to a "smart" storage tier that independently replays those instructions to keep the database pages up to date instead of directly touching the storage file.
- An Availability Zone (AZ) is an isolated location within a geographic region that has its own independent power, cooling, and networking infrastructure to ensure that a failure in one zone (such as a fire or flood) does not affect the others

Aurora replicates data six ways across three Availability Zones (AZs) to ensure high durability. It uses a 4/6 write quorum and a 3/6 read quorum, allowing the system to survive the loss of an entire AZ plus an additional node without losing data. To manage the overhead of this massive replication, the storage layer is segmented into 10GB chunks that repair themselves independently and asynchronously. This architecture eliminates the need for traditional, heavy-weight operations like checkpointing and synchronous page writes, resulting in near-instant crash recovery. Benchmarks show that Aurora can achieve up to 5x the throughput of standard MySQL while maintaining significantly lower replica lag.

Verbitski et al. (2017) report that Aurora sustains 35 times more transactions than mirrored MySQL in benchmarks, with 7.7 times fewer I/Os per transaction, while recovering from crashes in under 10 seconds even under heavy write loads.

### Drawbacks
 A drawback of the paper is that it focuses exclusively on a single-writer architecture. Only one primary instance can process writes at any time, with up to 15 read replicas sharing the storage volume.
 While it scales reads effectively through replicas, it does not address the complexities of multi-writer horizontal scaling for writes, which is a common requirement for global-scale applications. Technically, instead of resolving the bottle neck we simple re shifted it to being writes instead of network. Additionally, while the paper discusses the theoretical benefits of the quorum model, it provides limited detail on the specific costs or performance penalties incurred when a storage node actually becomes a "hot" outlier or when a full AZ failure occurs in a production environment.

### How this paper is different
Aurora's contribution is foundational but self-contained; it describes one system, not a landscape. My survey addresses this by positioning Aurora as a baseline and systematically comparing it against systems that emerged in response to its limitations.