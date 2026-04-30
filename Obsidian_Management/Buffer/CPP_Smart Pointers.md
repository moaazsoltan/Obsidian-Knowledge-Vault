---
tags:
aliases:
created: 2025-12-29 22:40:38
modified:
visit-later: true
parent:
uid:
---
### Quick rule of thumb
- **One owner** → `unique_ptr`
- **Many owners** → `shared_ptr`
- **Borrowing only** → raw pointer/reference