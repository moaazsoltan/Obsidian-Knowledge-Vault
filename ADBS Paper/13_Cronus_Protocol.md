---
tags:
aliases:
created: 2026-04-05 19:32:50
modified: 2026-04-06 09:52:59
visit-later: true
parent:
uid:
---
## Gemini said

The **Two-Phase Commit (2PC)** is a protocol used to ensure that a transaction involving multiple databases (or nodes) either finishes completely everywhere or doesn't happen at all. The **blocking problem** is its "Achilles' heel."

To understand why it happens in a **shared-nothing architecture**, imagine a group project where one person is the **Coordinator** and everyone else is a **Participant**.

### Phase 1: The Vote

The Coordinator asks everyone, "Are you ready to save this data?" Each participant checks their local status and replies "Yes" or "No."

### Phase 2: The Decision

If everyone said "Yes," the Coordinator writes a "Commit" decision in their private log and tells everyone to finalize the work.

---

### The "Blocking Problem" Explained

The problem occurs if the **Coordinator crashes** after receiving the votes but **before** telling the participants the final result.

1. **Inaccessibility**: In a traditional "shared-nothing" setup, the Coordinator’s log is stored on its own local disk. When that node goes down, that disk—and the "Commit" or "Abort" decision written on it—is trapped and cannot be read by anyone else.
    
    +1
    
2. **The Uncertainty**: The participants are now stuck. They have already voted "Yes" and are holding **locks** on the data (preventing anyone else from changing it).
    
3. **The Wait**: Because they don't know if the Coordinator decided to Commit or Abort, they cannot move forward or release those locks. They are "blocked" until the Coordinator eventually reboots and recovers its log.
    
    +1
    

### How Disaggregation Fixes This

The paper points out that in a **storage disaggregation** architecture, this problem disappears. Because the storage is a separate, highly available service, a Coordinator’s log isn't trapped on a dead machine.

+2

If the Coordinator fails, another active server can simply reach into the **disaggregated storage**, read the failed node's log, and finish the transaction on its behalf. This is the core logic behind the **Cornus** protocol mentioned in your text.

+2