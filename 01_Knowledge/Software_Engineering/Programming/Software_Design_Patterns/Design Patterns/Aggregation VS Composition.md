---
tags:
aliases:
created: 2025-12-27 23:15:29
modified: 2026-02-17 11:15:08
visit-later: true
parent:
uid:
---
# New Note
## Quick rule of thumb

Ask: **“If I delete the whole, should the part be deleted too?”**
- Yes → **composition**
- No → **aggregation**
## Aggregation (weak “has-a”)
- The **part can exist independently** of the whole.
- The **whole does not “own”** the part’s lifetime.
- Parts can often be **shared** between wholes.

**Example:**  
`Team` —◇ `Player`


## Composition (strong “owns-a”)
- The **part’s lifetime depends on the whole**.
- The whole **owns** the part: if the whole is destroyed, the parts are destroyed too.
- Parts are **not shared** (typically belong to exactly one whole at a time).

**Example:**  
`House` —◆ `Room`