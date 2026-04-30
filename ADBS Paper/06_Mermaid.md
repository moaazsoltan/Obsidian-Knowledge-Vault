---
tags:
aliases:
created: 2026-04-05 17:00:39
modified: 2026-04-06 09:52:58
visit-later: true
parent:
uid:
---


```mermaid
flowchart LR
  CP[Serverless control plane\n- autoscaler\n- placement/packing\n- admission/QoS\n- cost & policy]
  subgraph Compute["Ephemeral / elastic compute tier"]
    W[Writer / coordinator]
    R[Read replicas / query workers]
    LC[Local cache / buffer pool]
  end
  subgraph Shared["Disaggregated shared services"]
    LOG[Durable log service\n(optional separate tier)]
    ST[Shared storage\n(page store, block store, object store)]
    MEM[Remote cache / disaggregated memory\n(optional)]
    META[Metadata & coordination\n(optional)]
  end
  CP --> Compute
  Compute <--> ST
  W <--> LOG
  R <--> LOG
  Compute <--> MEM
  Compute <--> META
```