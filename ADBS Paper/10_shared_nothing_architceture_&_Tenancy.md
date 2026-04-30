---
tags:
aliases:
created: 2026-04-05 18:09:46
modified: 2026-04-06 09:52:59
visit-later: true
parent:
uid:
---
## 1. Shared-Nothing Architecture

A **Shared-Nothing (SN)** architecture is a distributed computing design where each node (server) is completely independent and self-sufficient. There is no single point of contention like shared memory or shared disk storage.

### How it Works

- **Isolation:** Each node has its own CPU, memory, and disk.
    
- **Communication:** Nodes communicate with each other over a high-speed network to coordinate tasks.
    
- **Data Partitioning (Sharding):** Data is split into chunks and distributed across the nodes. When you run a query, the system knows which node holds the relevant data.
    

### Key Benefits

- **Linear Scalability:** To handle more data or traffic, you simply add more nodes. Since nodes don't fight over the same hardware resources, performance usually scales predictably.
    
- **Fault Tolerance:** If one node fails, the rest of the system stays up (though the data on the failed node must be replicated elsewhere for availability).
    
- **Elimination of Bottlenecks:** Unlike "Shared-Disk" systems (where all CPUs talk to one giant storage array), there is no central bottleneck waiting to be overwhelmed.

## 2. Tenants (Multi-tenancy)

In cloud computing, a **Tenant** is a group of users (typically a single customer or organization) who share common access with specific privileges to a software instance. **Multi-tenancy** is an architecture where a single instance of a software application (and often the underlying database) serves multiple tenants.

### The Levels of Multi-tenancy

In database architecture, "tenancy" is usually handled in one of three ways:

|**Model**|**Description**|**Pros/Cons**|
|---|---|---|
|**Database-per-Tenant**|Each customer gets their own physical database instance.|Highest isolation/security; Most expensive to scale.|
|**Schema-per-Tenant**|Tenants share a database instance but have their own private tables/schemas.|Good middle ground; easier to manage than separate instances.|
|**Shared Schema**|All tenants live in the same tables. A `TenantID` column is used to filter data.|Cheapest and most scalable; highest risk of "noisy neighbors" or data leaks.|

### Why it Matters

- **Resource Pooling:** The cloud provider can pack many small "tenants" onto one large server, significantly lowering the cost per user.
    
- **The "Noisy Neighbor" Problem:** A major challenge in multi-tenant cloud databases is when one tenant runs a massive query that hogs all the CPU, slowing down the database for everyone else. Modern architectures use **Resource Quotas** to prevent this.
    

---

## How They Intersect

Modern cloud-native databases (like Snowflake, Google Spanner, or Amazon Aurora) often evolve these concepts. For example, many are moving toward **Shared-Storage** (disaggregating compute from storage) while maintaining a **Shared-Nothing software layer**. This allows them to scale compute and storage independently while still providing strict isolation for different **tenants**.