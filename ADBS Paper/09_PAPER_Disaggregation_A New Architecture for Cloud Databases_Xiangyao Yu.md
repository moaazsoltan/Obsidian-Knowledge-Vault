---
tags:
  - academic_paper
aliases:
created: 2026-04-05 18:04:37
modified: 2026-04-07 09:08:53
visit-later: true
parent:
uid:
---
This paper, authored by **Xiangyao Yu** from the **University of Wisconsin-Madison**, explores the shift in cloud database architecture from traditional monolithic designs to **disaggregation**. Disaggregation involves separating database components—most notably **compute** and **storage**—into physically independent, loosely coupled services that can scale and be billed separately.

The paper's "gist" can be broken down into three key areas:

### 1. The Evolution and Benefits of Disaggregation

- **Initial Shift:** Early cloud-native databases (e.g., Snowflake, Aurora) focused on **storage disaggregation**, separating compute and storage to address mismatches in cost, volatility, and statefulness.
- **Generalized Disaggregation:** Recent designs further split components, including **further disaggregated storage** (logging, page cache), **computation pushdown**, **intermediate data caching**, **metadata layers**, and **memory disaggregation**.
- **Trade-off:** While disaggregation offers elasticity and modularity, it introduces **performance overhead** due to network communication between components.

| Component                         | Definition                                                                                                               | Benefit                                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **Further Disaggregated Storage** | Splitting storage into sub-services like a **logging service**, **page cache**, and **durable store**.                   | Allows using expensive, fast tech for logs and cheaper tech for long-term data.                                     |
| **Computation Pushdown**          | Moving query tasks (like filtering or counting) to a "serverless" layer sitting right in front of the storage.<br><br>+1 | Dramatically reduces the amount of data that needs to travel over the network to the main compute engine.<br><br>+1 |
| **Intermediate Data Caching**     | A dedicated layer for "spilling" temporary query results that don't need to be kept forever.                             | Provides lower latency and better cost-efficiency than saving temporary files to standard cloud storage.            |
| **Metadata Layer**                | A middle layer (often in "Lakehouse" designs) that handles transactions, data quality, and governance.                   | Manages rules and organization without slowing down the core storage or compute layers.                             |
| **Memory Disaggregation**         | Creating a shared pool of remote RAM that any compute node can access.                                                   | Improves resource utilization by allowing memory to scale independently of the CPU.                                 |
### 2. Research Efforts to Optimize the New Architecture

The author highlights several projects from their lab aimed at mitigating the performance and coordination challenges of disaggregation:
- **Rethinking Core Protocols:** **Cornus** optimizes the two-phase commit (2PC) protocol by leveraging the high availability of disaggregated storage to solve the "blocking problem". **Marlin** creates a cloud-native control plane, eliminating the need for external coordination services.
- **Optimizing the Query Engine:** Projects like **PushdownDB** and **FlexPushdownDB (FPDB)** use computation pushdown to execute selective operations (like filtering or aggregation) closer to storage, significantly reducing network traffic and runtime.
- **Enabling New Capabilities:** **Hermes** allows for real-time transactional/analytical processing (HTAP) on top of existing databases without requiring users to migrate to a new system.
    
### 3. Future Directions
The paper concludes that we are in the early stages of this architectural shift. Future research should focus on **disaggregating more functions** (e.g., indexing, query optimization), adapting for **multi-cloud** environments, and embracing **new hardware** like GPUs and RDMA


Traditional pre-disaggregation database and cloud systems were heavily monolithic. instead of having on-premise hardware you would essentially rent the equivalent from a service provider. IF you wished to scale at all you would essentially have to buy a second machine or a more powerful to match your needs. In These systems compute and storage were tightly coupled.

The first step towards disaggregation was to decouple storage and compute. Compute is easier to decouple due to its stateless nature but more expensive.
- Compute demands fluctuate more drastically while storage demands change slowly
- Compute can often be stateless and thus easier to scale in contrast to the inherently stateful storage service.

Modern systems went even further disaggregating compute more granularly. Such that memory & CPU scale independently. This is sone by have Software based architecture and integrates these disaggregated clusters together to abstract the physical disaggregation. While disaggregation come with many advantages it does introduce other challenges such as network overhead. 

This introduced elaticity which is the ability to scale resources as needed as per demand. Better charge for customers are they use pay-as-you-go model.
On a single physical unit before the phsyical distance between computation units and storage was taken for granted. However when it comes toc loud architecture this distance is much greater and does introduce latency which can introduce challenges

Memoryw hile disaggregatde can still be shraed for performance optimisation. Disaggregated is good to counter / prevent memory over promivision which overassigning memory for a process or assining identical memory multiple times for 2 processes happening. Optimising memory for parllelisation. (my obsevation)

Each component is a rich disaggregated system. Way more flexibiltiy and optimisation. Versitability.

should avoid disaggregating components when the resulting communication overhead cannot be justified

2 phase commit protocol (): 
2PC is a protocol for a distributed transaction to reach a final decision (i.e., commit or abort) across participating servers. Each participant logs its own vote (i.e., VOTE-YES or VOTE-NO) locally, and a coordinator logs the final decision, which determines the transaction’s outcome. If any participant votes no, the transaction must abort. Even if all participants vote yes, the outcome may still be an abort under certain failure scenarios—for example, if the coordinator times out while waiting for votes.

The block that happens if th ecoordiantors fails or doesn't return a response after approva a vote when all parcipants vote yes

Pushdown techniciques within the query engine:
- **PushdownDB** uses a serverless layer in front of cloud storage to execute database tasks like filtering and sorting directly where the data lives, which drastically reduces network traffic, runtime, and costs.
- **FlexPushdownDB (FPDB)** combines the benefits of both "pushdown" (processing at storage) and "caching" (storing data locally) by running queries on both local and remote data simultaneously and merging the results
- 

## Paper Summary
Traditional pre-disaggregation database and cloud systems were heavily monolithic. instead of having on-premise hardware you would essentially rent the equivalent from a service provider. IF you wished to scale at all you would essentially have to buy a second machine or a more powerful to match your needs. In These systems compute and storage were tightly coupled.

The first step towards disaggregation was to decouple storage and compute. Compute is easier to decouple due to its stateless nature but more expensive. Compute demands tend to vary more frequently compared to storage. The fact that compute is not inherently stateful makes it easier to scale compare to storage. Where as storage demands tend to vary gradually and don't require/ demand immediate elasticity.

Modern systems went even further disaggregating compute more granularly. Such that memory & CPU scale independently. This is done by having a Software based architecture and integrates these disaggregated clusters together to abstract the physical disaggregation. While disaggregation come with many advantages it does introduce other challenges such as network overhead and subsequently, latency.

Finding the balance between network overhead and disaggregation is critical to maintain feasible and non-costly performance. This is why for different purposes different aggregation strategies are deployed. Disaggregation should not be done if the network overhead cannot be justified. 

Disaggregation ultimate invented elasticity which is the ability to scale resources as needed as per demand. Providing better cost for customers as they use a pay-as-you-go model. On a single physical unit the short physical distance between computation units and storage was taken for granted. However when it comes to disaggregated cloud architecture this distance is much greater and does introduce latency which can introduce challenges. 

Each component (storage compute and memory) is its own independent rich disaggregated system. This allows for greater versatility and customizability.  

Many algorithms and techniques were specifically invested and implemented to counter the short coming of disaggregated systems
- FlexPushdownDB (FPD): runs results on both local and remote data simultaneously as a way to verifying results
- Two Phase Commit: A means for distributed trasnactions to reach a final decision using an inclusive-and computaiton where if all nodes don't respond positively the transaction is elminated
	- Block condition
		- The block that happens if th ecoordiantors fails or doesn't return a response after approva a vote when all parcipants vote yes
			- Countered by carrying the operations with the actual database storage units in case the coordaintor crashes

### Summary
Traditional pre-disaggregation database and cloud systems were heavily monolithic. instead of having on-premise hardware you would essentially rent the equivalent from a service provider. IF you wished to scale at all you would essentially have to buy a second machine or a more powerful to match your needs. In These systems compute and storage were tightly coupled.

The first step towards disaggregation was to decouple storage and compute. Compute is easier to decouple due to its stateless nature but more expensive. Compute demands tend to vary more frequently compared to storage. The fact that compute is not inherently stateful makes it easier to scale compare to storage. Where as storage demands tend to vary gradually and don't require/ demand immediate elasticity.

Modern systems went even further disaggregating compute more granularly. Such that memory & CPU scale independently. This is done by having a Software based architecture and integrates these disaggregated clusters together to abstract the physical disaggregation. While disaggregation come with many advantages it does introduce other challenges such as network overhead and subsequently, latency.

Yu strongly implies that finding the balance between network overhead and disaggregation is critical to maintain feasible and non-costly performance. This is why for different purposes different aggregation strategies are deployed. Disaggregation should not be done if the network overhead cannot be justified. Yu thoroughly talks about by discussing core protocols (2PC, Cronus and Marlin). Additionally he outlines other techniques such as disaggregating the query engine to exploit Computation pushdown (PushdownDB, FlexPushdownDB).

Disaggregation ultimately enables elasticity which is the ability to scale resources as needed as per demand. Providing better cost for customers as they use a pay-as-you-go model. On a single physical unit the short physical distance between computation units and storage was taken for granted. However when it comes to disaggregated cloud architecture this distance is much greater and does introduce latency which can introduce challenges. 

Yu states that each component component (storage compute and memory) is its own independent rich disaggregated system. This allows for greater versatility and customizability. Many algorithms and techniques were specifically invested and implemented to counter the short coming of disaggregated systems.

Yu concludes that disaggregation remains in its early stages, with open challenges including finer-grained component disaggregation, multi-cloud adaptation, and new hardware integration. He also states that many other database functions (e.g., indexing, concurrency control, query optimization, statistics management, materialized view, etc.) remain unresearched..
### Drawbacks
The papers fails to address existing literature of existing disaggregated database systems. It does not provide a direct or clear comparison of how different industry standard systems preform for different scales. While it does address the short coming of disaggregation and how existing means circumvent them it doesn't clearly consider the cost of circumvention. There is no quantitative data present for comparison or to develop a sense how certain limitations affects preformance. The closest way loosely discussing network overhead being a bottle neck and that it can impose a 10x throughput degradation compared to shared nothing database.
 
## How this paper differs
My planned survey directly addresses this gap by systematically reviewing and comparing how major production cloud database systems implement disaggregation and serverless design, analysing architectural trade-offs across systems, and synthesizing the current state of resource management techniques in serverless databases. 

