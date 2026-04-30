---
aliases: 6e7647d3-2e54-47a2-8b60-328009a3cf42
modified: 2026-02-09 20:58:06
---
# Malware: Trojans (Trojan Horse)

## Definition
- A **Trojan** is malicious software that:
  - Masquerades as legitimate software
  - Requires user execution to install
  - Provides backdoor access to systems

## Key Characteristics
- **Deceptive Nature**: Appears harmless or useful
- **Non-Self-Replicating**: Unlike viruses/worms
- **User-Dependent Activation**: Requires victim to execute it
- **Persistent Access**: Often maintains long-term control

## Common Attack Vectors
1. Fake software installers
2. Pirated/cracked applications
3. Malicious email attachments
4. Compromised legitimate downloads

## Capabilities Once Installed
```mermaid
graph TD
    A[Trojan Execution] --> B[Data Theft]
    A --> C[System Modification]
    A --> D[Botnet Enrollment]
    A --> E[Network Access]
    A --> F[Spyware Installation]
```

## Example
**Qbot malware**, also known as 'Qakbot' or 'Pinkslipbot', is a banking Trojan active since 2007 focused on stealing user data and banking credentials. The malware has evolved to include new delivery mechanisms, command and control techniques, and anti-analysis features.

**TrickBot malware** —first identified in 2016—is a Trojan developed and operated by sophisticated cybercrime actors. Originally designed as a banking Trojan to steal financial data, TrickBot has evolved into modular, multi-stage malware that provides its operators with a full suite of tools to carry out numerous illegal cyber activities.
