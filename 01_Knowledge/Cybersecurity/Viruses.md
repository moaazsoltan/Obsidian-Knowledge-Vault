---
aliases: d452274c-17ed-4538-9660-a0cafece1635
modified: 2026-02-09 20:58:03
---
# Malware: Viruses

## Definition
- A **virus** is a malicious piece of code that:
  - Inserts itself into legitimate applications
  - Executes when the host application runs
  - Requires user action to initially propagate

## Characteristics
- **Replication**: Can self-replicate once activated
- **Dormancy**: Often lies inactive until triggered
- **Delivery Mechanisms**:
  - Infected websites
  - File sharing networks
  - Email attachments
  - Infected removable media

## Capabilities
Once activated, viruses can:
1. Steal sensitive data
2. Launch DDoS attacks
3. Conduct ransomware attacks
4. Corrupt or delete files
5. Spread to other systems

## Infection Lifecycle
```mermaid
graph LR
    A[Delivery] --> B[Infection]
    B --> C[Dormancy]
    C --> D[Activation]
    D --> E[Execution]
    E --> F[Propagation]
```

## Example
**Stuxnet** – Stuxnet appeared in 2010 and was widely believed to have been developed by the US and Israeli governments to disrupt Iran’s nuclear program. Spread via a USB thumb drive, it targeted Siemens industrial control systems, causing centrifuges to fail and self-destroy at a record rate. It’s believed that Stuxnet infected over 20,000 computers and ruined one-fifth of Iran's nuclear centrifuges – setting its program back years.