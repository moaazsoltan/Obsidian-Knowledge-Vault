---
tags:
aliases:
created: 2026-04-10 16:07:17
modified:
visit-later: true
parent:
uid:
---
**Reviews of related papers**

**Paper**: Yu - Disaggregation: A New Architecture - VLDB 2025

**Summary**

Traditional pre-disaggregation database and cloud systems were heavily monolithic. Instead of having on-premise hardware you would essentially rent the equivalent from a cloud service provider. If you wished to scale at all you would essentially have to buy a second machine or a more powerful to match your needs; also known as vertical scaling. In these systems compute and storage were tightly coupled. The first step towards disaggregation was to decouple storage and compute. Compute is easier to decouple due to its stateless nature but more expensive. Compute demands tend to vary more frequently compared to storage. The fact that compute is not inherently stateful makes it easier to scale compare to storage. Whereas storage demands tend to vary gradually and don't require/ demand immediate elasticity. Disaggregation ultimately enables elasticity which is the ability to scale resources as needed as per demand. Providing better cost for customers as they use a pay-as-you-go model

Modern systems went even further disaggregating granularity such that memory & CPU scale independently. This is done by having software-based architecture that integrates these disaggregated clusters together to abstract away what used to be a physical connection. While disaggregation comes with many advantages it does introduce other challenges such as network overhead and subsequently, latency.

Yu strongly implies that finding the balance between network overhead and disaggregation is critical to maintain feasible and non-costly performance. This is why for different purposes different aggregation strategies are deployed. Disaggregation should not be done if the network overhead cannot be justified. Yu thoroughly talks about this by discussing core protocols (2PC, Cronus and Marlin). Additionally, he outlines other techniques such as dis aggregating the query engine to exploit Computation pushdown (PushdownDB, FlexPushdownDB).

Yu states that each component (storage, compute and memory) is its own independent rich disaggregated system. This allows for greater versatility and customisability. Many algorithms and techniques were specifically invented and implemented to counter the short comings of disaggregated systems (a few of them aforementioned in the previous paragraph).

Yu concludes that disaggregation remains in its early stages, with open challenges including finer-grained component disaggregation, multi-cloud adaptation, and new hardware integration. He also states that many other database functions (e.g., indexing, concurrency control, query optimization, statistics management, materialized view, etc.) remain unresearched in this space.

**Drawbacks**

Yu does not address or reference existing literature on disaggregated database systems. The paper does not provide a direct or clear comparison of how different industry standard systems preform for different scales. While it does address the short coming of disaggregation and what existing means exist to circumvent them, it doesn't clearly consider the cost of circumvention or the complexity of the implementation. There is no quantitative data present for comparison or to develop a sense how certain limitations affects performance. The closest paper got to offering any quantitative data was loosely discussing network overhead being a bottle neck and that it can impose a 10x throughput degradation compared to a shared nothing database.

**How my paper differs**

My planned survey directly addresses the gaps in the drawbacks section by systematically reviewing and comparing how major production cloud database systems implement disaggregation and serverless design, analysing architectural trade-offs across systems, and summarising the current state of resource management techniques in serverless databases. I am also hoping to be able to use some bench marking papers to offer more measurable comparison where possible.

  
  

**Paper**: Dong et al. - Cloud-Native Databases: A Survey - IEEE 2024

**Summary**

Dong et al. provides a comprehensive exploration of the evolution and subsequent transformation from "cloud-hosting" to "cloud-native" database architectures. While cloud-hosting essentially involves moving traditional monolithic databases to virtual machines in the cloud, cloud-native systems are built to leverage and exploit cloud-specific features like high elasticity and availability. The core innovation discussed is the disaggregation of compute and storage, which allows resources to scale independently (compute, storage and memory). Dong et al. (2024) categorises these developments into two primary fields: Online Transaction Processing (OLTP) and Online Analytical Processing (OLAP).

In an OLTP system, the goal is concurrency (handling many users at once) and atomicity (making sure a transaction doesn't fail halfway through). While in an Online Analytical Processing (OLAP) the goal is to allow users to analyse information from multiple database systems at the same time.

For OLTP, the authors identify three distinct architectural tiers: disaggregated compute-storage, compute-log-storage, and compute-buffer-storage. They highlight techniques such as "the log is the database," where write amplification is reduced by only sending redo logs to the storage layer. However, when it comes to OLAP , the survey distinguishes between two-layer compute-storage models and three-layer models that include a shuffle memory pool to handle complex joins more efficiently. The paper further explored advanced techniques including metadata-based optimizations (like zero-copy cloning and time-traveling), serverless computing models (FaaS vs. database instances), and the integration of machine learning to optimize database kernels (AI4DB). Dong et al. (2024) conclude that while cloud-native databases have evolved, challenges remain in multi-writer support, fine-grained serverless scaling, and cross-cloud data services

**Drawbacks**

Quite like Yu, even though the survey is technically exhaustive in its taxonomy, it lacks empirical or quantitative comparisons between the systems it describes. For instance, while it notes that compute-buffer-storage architectures like PolarDB provide better read performance, it does not provide benchmark data to illustrate the specific latency trade-offs compared to simpler disaggregated models. Additionally, the discussion on machine learning integration is shallow; the authors acknowledge that many implementation details for ML-driven data selection in commercial systems like AlloyDB remain propriety and therefore undisclosed.

**How my paper differs**

Dong et al. (2024) provide a broad, horizontal survey of the entire cloud-native landscape, covering both OLTP and OLAP systems and a wide range of secondary features like data protection and ML. In contrast, my planned research is more specialized, focusing specifically on the architectural trade-offs of disaggregation and serverless design within OLTP & OLAP environments. While Dong et al. (2024) categorise general architectures, my work will analyse the specific performance implications of resource management techniques in serverless databases, synthesizing how production systems balance elasticity against the performance.

  
  

**Paper**: PolarDB Serverless: A Cloud Native Database for Disaggregated Data Centers – 2024

Summary

Cao et al. (2021) present PolarDB Serverless, developed by Alibaba Group, is the first cloud-native database built specifically for disaggregated data centers. The paper builds on addressing that CPU and memory are tightly coupled in existing serverless databases. This means they must scale together as a fixed unit, eliminating the possibility of fine-grained elasticity.

PolarDB Serverless solves this by decoupling all three resource types - compute, memory, and storage into independent pools connected via a high-speed RDMA network. This in turn allows each to scale independently on demand. The memory pool is shared across multiple database nodes, eliminating the need for each read replica to maintain its own private memory copy, significantly reducing memory costs. However, this come at a hefty price of remote memory access. To mitigate this inherent issue, the authors introduce several optimisations index-aware prefetching (BKP) to hide remote I/O latency, optimistic locking to reduce the cost of global page latches under high concurrency, and page materialisation offloading to minimise network traffic during dirty page flushing,

The paper evaluates that PolarDB Serverless achieves 5.3 times faster failure recovery compared to monolithic architectures, with a performance overhead of less than 18.5% even under minimal local memory configurations.

Cao et al. (2021) conclude that disaggregation enables new opportunities for serverless database design but identify offloading transaction state to shared memory and supporting multiple write nodes as open directions for future work.

  
  

  
  

  
  

  
  

  
  

  
  

**Drawbacks**

While PolarDB Serverless demonstrates strong results within Alibaba's infrastructure, the evaluation is conducted exclusively on proprietary hardware using RDMA-enabled Mellanox networking, which is by no means a stand for cloud-native disaggregated databases. This ultimately limits the applicability of its findings and only makes it comparable to servers that use similar hardware architecture.

The paper does not compare its architecture against other serverless systems such as Aurora Serverless or Azure SQL Serverless, making it difficult to assess relative performance trade-offs across vendors. Additionally, the multi-writer (multi-RW node) configuration — a natural extension of the disaggregated architecture — is explicitly left out of scope, which represents a significant gap for workloads requiring high write throughput. The auto-scaling transparency mechanisms, while promising, remain partially implemented, with transaction lock migration to shared memory deferred to future work.

**How this paper differs**

Cao et al. (2021) provide a deep architectural treatment of a single system — PolarDB Serverless — and its specific implementation choices. While their work is technically detailed, it does not offer a cross-system comparison of how different cloud database vendors approach disaggregation and serverless design. My planned survey addresses this gap by synthesizing and comparing the architectural trade-offs across multiple production systems including Aurora, Snowflake, Socrates, and PolarDB, examining how each balances elasticity, consistency, and performance penalties differently, and identifying where the field as a whole has yet to converge on solutions.

  
  

**Paper**: Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases

  
  

**Summary**

Traditional relational databases were designed for an era where compute and storage were physically tethered, leading to significant bottlenecks when moved to the cloud. In these monolithic setups, scaling or recovering from failure required moving massive amounts of data across the network, which is slow and expensive. Verbitski et al. (2017) pose that the network is the bottleneck in distributed Databases and design Amazon Aurora to address this by introducing a "log-is-the-database" philosophy, where the core innovation is pushing redo log processing down to a purpose-built, multi-tenant storage tier. The storage nodes apply these logs asynchronously to reconstruct pages, offloading crash recovery, backup, and page materialization entirely from the database engine. By decoupling the database engine from the storage layer, Aurora only sends redo log records over the network instead of full database pages, which reduces network I/O traffic by an order of magnitude.

  
  

In the context of Amazon Aurora, redo refers to a stream of log records that describe specific changes made to the data, which are sent to a specialised “smart” storage tier that independently replays those instructions to keep the database pages up to date instead of directly touching the storage file.

An Availability Zone (AZ) is an isolated location within a geographic region that has its own independent power, cooling, and networking infrastructure to ensure that a failure in one zone (such as a fire or flood) does not affect the others

Aurora replicates data six ways across three Availability Zones (AZs) to ensure high durability. It uses a 4/6 write quorum and a 3/6 read quorum, allowing the system to survive the loss of an entire AZ plus an additional node without losing data. To manage the overhead of this massive replication, the storage layer is segmented into 10GB chunks that repair themselves independently and asynchronously. This architecture eliminates the need for traditional, heavy-weight operations like checkpointing and synchronous page writes, resulting in near-instant crash recovery. Benchmarks show that Aurora can achieve up to 5x the throughput of standard MySQL while maintaining significantly lower replica lag.

Verbitski et al. (2017) report that Aurora sustains 35 times more transactions than mirrored MySQL in benchmarks, with 7.7 times fewer I/Os per transaction, while recovering from crashes in under 10 seconds even under heavy write loads.

**Drawbacks**

A drawback of the paper is that it exclusively focuses on a single-writer architecture. Only one primary instance can process writes at any time, with up to 15 read replicas sharing the storage volume.

While it scales reads effectively through replicas, it does not address the complexities of multi-writer horizontal scaling for writes, which is a common requirement for global-scale applications. Technically, instead of resolving the bottle neck we simply shifted it to being writes instead of network. Which is a critical trade-off. Additionally, while the paper discusses the theoretical benefits of the quorum model, it provides limited detail on the specific costs or performance penalties incurred when when a full AZ failure occurs in a production environment.

  
  

**Paper**: The Snowflake Elastic Data Warehouse

**Summary**

Dageville et al. (2016) present Snowflake, a cloud-native data warehouse built from scratch specifically for OLAP heavy databases, designed around a novel multi-cluster, shared-data architecture.

  
  

  
  

  
  

  
  

  
  

The central argument of the paper is that traditional shared-nothing data warehouses are fundamentally ill-suited for the cloud because they tightly couple compute and storage, making elastic scaling impossible without expensive data reshuffling. Snowflake's solution is to separate these concerns entirely. This way storage is handled by Amazon S3 as an infinite, durable, independently scalable layer, while compute is provided through ephemeral virtual warehouses (VWs). These VWs are clusters of EC2 instances that can be created, resized, or destroyed at any time without affecting stored data. This enabled multiple independent virtual warehouses querying the same shared data simultaneously, providing workload isolation without data duplication. Each worker node maintains a local SSD cache using consistent hashing to maximize cache hit rates. This is where files always go to same nodes so the cache stays warm and useful. Additionally file stealing mechanism is employed to handle straggler nodes during query execution. This is where fast nodes take work from slow nodes to keep everyone busy and finish queries faster.

The query execution engine is columnar, vectorized, and push-based, optimized for analytical workloads. Dageville et al. (2016) also introduce time travel and zero-copy cloning features built on MVCC snapshots, and describe a hierarchical end-to-end encryption model. The system runs millions of queries per day over multiple petabytes of data in production. Dageville et al. (2016) also introduce time travel and zero-copy cloning features built on MVCC snapshots, and describe a hierarchical end-to-end encryption model. The system runs millions of queries per day over multiple petabytes of data in production.

**Drawbacks**

Snowflake is built purely for OLAP and struggles with high-frequency transactional workloads. A drawback of Snowflake is that while compute and storage are decoupled, memory is not; it remains tightly bound to compute nodes within virtual warehouses and cannot scale independently. Systems like PolarDB Serverless later addressed this directly. Additionally, using S3 as the storage layer introduces latency that more specialised storage services avoid. The paper also provides limited benchmarking against other cloud warehouse systems making direct comparisons difficult

**How this paper differs**

Snowflake decouples compute and storage. However, memory stays locked to compute nodes within virtual warehouses and can't be scaled on its own. That's a real limitation that systems like PolarDB Serverless directly respond to. Using S3 also comes with a latency trade-off that dedicated storage tiers avoid. Beyond that, the paper doesn't benchmark against other cloud warehouses so cross-system comparison is left to the reader.

  
  

  
  

  
  

  
  

  
  

**Paper**: Socrates: The New SQL Server in the Cloud

**Summary**

Antonopoulos et al. (2019) present Socrates, Microsoft's cloud-native OLTP database that powers Azure SQL DB Hyperscale. The motivation behind the paper is that Microsoft's existing High Availability And Disaster Recovery (HADR) architecture was hitting a wall. HADR required four full copies of the database, capped databases at 4TB, and performed backup and recovery operations that scaled linearly with database size, making it increasingly expensive and impractical at cloud scale.

Socrates tackles these limitations by going further than Aurora. Where Aurora separates compute and storage, Socrates adds two more separations: the database log is pulled out into its own dedicated service called XLOG, and durability is explicitly treated as a separate concern from availability.

The resulting architecture has four tiers stateless Compute nodes that handle: query processing, the XLOG service that manages log durability and distribution, Page Servers that store partitioned copies of the database and serve pages on demand, and XStore which is Azure's cheap durable blob storage used for long term persistence.

This allowed Socrates to support databases up to 100TB because Compute nodes and Page Servers only cache data rather than storing full copies. Additionally, storage overhead from is cut from four full copies down to two. This essentially makes backups a constant-time snapshot operations regardless of how large the database is. In terms of results, Socrates achieves 60% higher log throughput than HADR under write heavy workloads and brings commit latency below 0.5ms.

**Drawbacks**

Just like Aruora the biggest issue when it comes to Socrates is that it doesn't fix is the single-writer problem. Only the Primary node handles writes which limits how far you can scale horizontally. The benchmarking is also a bit of a feeble; they only compare against their own HADR architecture using Microsoft's internal CDB benchmark so you can't really draw any conclusions about how it stacks up against other systems.

n top of that Socrates was still in preview when the paper came out and was actually 5% slower than HADR on the default workload. That being said, the authors blame cache tuning rather than the architecture itself which is fair enough but still worth noting.

Lastly, for what my survey is specifically looking at, the bigger gap is that Socrates doesn't really touch serverless scaling or fine-grained resource management at all which are becoming pretty fundamental expectations for cloud databases today.

  
  

  
  

  
  

  
  

  
  

**How this paper differs**

Socrates introduced a novel approach that goes further than Aurora in terms of architectural decomposition , explicitly separating log, compute, storage, durability and availability into their own independently managed tiers. The limitation though is that it's entirely focused on Microsoft's own implementation with no attempt to compare how these same separations play out across different vendors or workload types.

  
  

  
  

**Part 2: How to write a survey paper**

**First**: Initial prospection

Starting off the first thing to do is to do some generic research and understand what are the keywords in the existing literature that are closely tied or directly correlated with the project proposal . Then we try and find articles or papers (surveys starting off are generally an excellent starting point) with those keywords. Naturally, it is better to prioritise more highly cited papers and papers that come from reputable venues. Conference papers in particular tend to excel at introducing new topics while building good, foundational mental models.

Papers should not be entirely read word for word starting off. Generally, the Abstract, introduction conclusion are a sufficient start. However, you should still skim over the other sections to get a more wholistic view of the paper’s content

After that we start reading selected papers and based on your acquired knowledge one of following things happen:

1- You either change the scope of your research as it becomes broader on narrower based based on the open problems in existing literature to differentiate your paper

2- You might realise that you need some different papers

3- The papers you are using are ideal for your research so you proceed to read them more thoroughly scan their content full to begin writing your survey paper

**Example**: Dong et al. begin their survey by establishing cloud-native databases as their domain before narrowing to specific architectural patterns.

**Second**: Systematic Literature Search (PRISMA)

PRISMA stands for Preferred Reporting Items for Systematic Reviews and Meta-Analyses. It provides a systematic framework for identifying, screening, and selecting papers. The outline of the approach:

1- Define search terms and keywords

2- Search databases (Google Scholar or IEEE Xplor)

3- Apply inclusion and exclusion criteria

4- Screen results

5- Final selection

For example, for my curent paper my keywords were: disaggregation, coud-native database, serverless database and compute-storage separation.

**Third**: Organising the Survey

This is generally standardised but can vary based on domain. But the general layout it: Introduction, Background, Taxonomy, System Comparisons, Open problems and Conclusion.

Papers should be grouped based on content not chronologically.

**Example**: Dong et al. organise their survey around an OLTP/OLAP taxonomy rather than publication year, making architectural comparisons much clearer.

**Fourth**: Compiling the papers into a survey

One good approach to start is to contrast each paper to show how it responds to the limitations of a previous paper. This allows a clear explanation of the literature progress on the topic. A good survey papers use consistent terminology throughout and define key terms and acronyms early in the paper to ensure the reader’s understanding and ability to follow.

Example: In my survey, Aurora establishes compute-storage separation, Socrates responds by adding log separation, and PolarDB Serverless responds to both by adding memory disaggregation. Each paper builds on the limitations of the previous.