---
aliases: 5add866a-ffbb-4734-a11a-6d4f041a459d
---
```mermaid
graph LR
    A[Threat Evaluation] --> B{Confidentiality}
    A --> C{Integrity}
    A --> D{Availability}
    B --> E[Prioritization]
    C --> E
    D --> E
```

```mermaid
graph LR
  v1((v1))
  v2((v2))
  v3((v3))
  v4((v4))
  v5((v5))

  v1 ---|e1| v2
  v2 ---|e2| v3
  %% e3 (self-loop at v3) omitted—Mermaid limitation
  v3 ---|e4| v4
  v2 ---|e5| v4
  v4 ---|e6| v5
  v2 ---|e7| v5
  v2 ---|e8| v5
```



