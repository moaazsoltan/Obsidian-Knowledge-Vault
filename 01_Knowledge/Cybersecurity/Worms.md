---
aliases: fd216f78-3d85-46c6-b7d6-83e91cefc1f8
modified: 2026-02-09 20:58:06
---
# Malware: Worms

## Definition
- A **worm** is a standalone malware program that:
  - Self-replicates across networks
  - Exploits OS vulnerabilities
  - Requires no user interaction to propagate

## Key Characteristics
- **Autonomous Spread**: No host file or user action needed
- **Network-Based Propagation**: Moves through connected systems
- **High Velocity**: Rapid infection capability
- **Payload Delivery**: Often carries destructive secondary code

## Common Payload Actions
1. File deletion or corruption
2. Data encryption (for ransomware)
3. Information theft
4. Botnet creation
5. Backdoor installation

## Infection Mechanism
```mermaid
graph TD
    A[Exploits Vulnerability] --> B[Gains Access]
    B --> C[Self-Replicates]
    C --> D[Spreads to New Systems]
    D --> E[Executes Payload]
```

## Example
**SQL Slammer** was a well-known computer worm that did not use traditional distribution methods. Instead, it generated random [IP addresses](https://www.kaspersky.com/resource-center/definitions/what-is-an-ip-address) and sent itself out to them, looking for those not protected by antivirus software. Soon after it hit in 2003, the result was more than 75,000 infected computers unknowingly involved in [DDoS attacks](https://www.kaspersky.com/resource-center/threats/ddos-attacks) on several major websites. Though the relevant security patch has been available for many years now, SQL Slammer nevertheless experienced a resurgence in 2016 and 2017.