---
tags:
aliases:
created: 2026-04-05 22:43:23
modified: 2026-04-06 09:53:01
visit-later: true
parent:
uid:
---
### Core Characteristics of the Serverless Design

- **Independent Auto-scaling**: The system can "pop up" or shrink CPU, memory, and storage resources independently based on the actual workload.
- **Auto-pause and Fast Resumption**: It can release compute resources during inactive periods to save costs, while retaining key data in the remote memory pool to ensure the database resumes almost instantaneously when traffic returns.
- **Pay-as-you-go Model**: Users are billed based on their actual consumption of individual resource types rather than paying for over-provisioned, idle hardware.
- **Migration Transparency**: When the database scales across different physical nodes, a proxy layer keeps client connections alive and pauses active transactions for only a few seconds, preventing application-side errors or disconnections.