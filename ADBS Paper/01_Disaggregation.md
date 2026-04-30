---
tags:
aliases:
created: 2026-03-13 14:17:50
modified: 2026-03-13 14:49:13
visit-later: true
parent:
uid:
---
### The "Composition" Layer
To make this work, a software layer (often called a **fabric orchestrator**) "composes" virtual servers on the fly. If an application needs high compute but low storage, the orchestrator carves out exactly those pieces from the pools and presents them to the OS as a single logical unit.

| **Feature**     | **Traditional (Hyperconverged)**      | **Disaggregated**                       |
| --------------- | ------------------------------------- | --------------------------------------- |
| **Scaling**     | Vertical (buy a whole server)         | Horizontal (buy only what is low)       |
| **Utilization** | Low (unused RAM stays idle)           | High (RAM is shared across the fabric)  |
| **Upgrades**    | Replace the entire server             | Replace only the outdated component     |
| **Cost**        | Higher CapEx due to over-provisioning | Lower long-term costs; granular scaling |

## 3. Disaggregation in Different Contexts

While often discussed in data centers, disaggregation is a massive trend in other tech sectors:
- **Cloud Computing:** Providers like AWS use disaggregated storage (EBS) so that if a compute instance fails, the data remains safely on a separate storage fabric.
- **Telecommunications (Open RAN):** Traditionally, cellular towers used proprietary hardware. **Disaggregated Radio Access Networks (Open RAN)** allow carriers to mix and match software from one vendor with hardware from another.
- **Database Engines:** Modern "cloud-native" databases (like Snowflake or Amazon Aurora) disaggregate **storage from compute**. This allows them to shut down expensive compute nodes when no queries are running while keeping the data persistent and cheap.

## Problems
This can mostly be considered in the context of Online Transaction Processing (OLTP)
## 1. The Network Wall (Latency vs. Elasticity)

In a traditional database, the CPU talks to the disk controller or local NVMe. In a disaggregated system, every I/O operation must traverse a network fabric (RDMA, RoCE, or standard Ethernet).

- **The Issue:** Even with ultra-fast interconnects, the round-trip time (RTT) is orders of magnitude higher than local bus speeds. For OLTP, where "log-flush" latency determines commit throughput, this is a bottleneck.
- **The Trade-off:** You sacrifice **raw single-thread latency** for **infinite elasticity**. You can spin up 100 "Read Replicas" in seconds because they don't need to copy data; they just attach to the shared storage tier.

## 2. The Cache Coherency Problem
In a disaggregated "Shared-Storage" architecture (like Amazon Aurora or PolarDB), multiple compute nodes access the same underlying pages.
- **The Issue:** If Node A updates a row and Node B wants to read it, how does Node B know its local cache is now "stale"?
- **The Trade-off:** You trade **architectural simplicity** for **complex distributed locking**. To solve this, systems implement complex cache invalidation protocols or "Log-as-the-Database" designs where only log records are shipped, reducing the data moved but increasing the CPU overhead for "replaying" logs on the compute nodes.

## 3. Storage "Intelligence" (Push-down vs. Pull-up)
If the storage is "dumb" (just blocks of data), the compute node must pull massive amounts of data over the network just to filter a few rows.
- **The Issue:** This saturates the network bandwidth (the "Data Movement" bottleneck).
- **The Trade-off:** You move toward **Smart Storage**. By pushing filters and aggregations down into the storage tier (Near-Data Processing), you save bandwidth but increase the cost and complexity of the storage nodes, making them look more like "mini-servers" than simple disks.

## 3. Storage "Intelligence" (Push-down vs. Pull-up)

If the storage is "dumb" (just blocks of data), the compute node must pull massive amounts of data over the network just to filter a few rows.
- **The Issue:** This saturates the network bandwidth (the "Data Movement" bottleneck).
- **The Trade-off:** You move toward **Smart Storage**. By pushing filters and aggregations down into the storage tier (Near-Data Processing), you save bandwidth but increase the cost and complexity of the storage nodes, making them look more like "mini-servers" than simple disks.

## 4. Resource Fragmentation and Bin-Packing
Serverless designs aim for 100% utilization, but disaggregation introduces new "leftover" resources.
- **The Issue:** You might have plenty of Compute units available in your cluster, but if the Memory fabric is saturated, those Compute units are useless.
- **The Trade-off:** You gain **Granular Scaling** (scaling RAM without scaling CPU) but face a **Multidimensional Scheduling** problem. Orchestrating these independent pools to ensure no single resource becomes a stranded "island" is a major open problem in cloud-native research.

