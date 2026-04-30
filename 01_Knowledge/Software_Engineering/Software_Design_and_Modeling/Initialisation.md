---
tags:
aliases:
created: 2025-12-29 15:25:16
modified: 2025-12-29 15:25:16
visit-later: true
parent:
uid:
---
# New Note


```mermaid
sequenceDiagram
    actor Init as System/Initializer
    participant st as st:Store
    participant pc as pc:ProductCatalog
    participant reg as :Register
    participant ps as ps*:ProductSpecification (many)

    Init->>st: create()
    st->>pc: <<create>> ProductCatalog()

    pc->>pc: loadProdSpecs()

    loop for each product record
        pc->>ps: <<create>> ProductSpecification(id, price, description)
        pc->>pc: specifications.put(id, ps)
    end

    st->>reg: <<create>> Register(pc, st)
```

