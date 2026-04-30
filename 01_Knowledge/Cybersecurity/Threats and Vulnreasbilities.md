---
aliases: 619b309c-4425-4383-b5ed-437e4a105f5e
modified: 2026-02-09 20:57:48
---
# Security Fundamentals: Protection Focus

## What We Protect Against
Protecting our and our stakeholders' information from:
### 1. Threats
**Definition:**  
Any circumstances or events that can potentially harm an information system by:
- Destroying the system  
- Disclosing stored information  
- Adversely modifying data  
- Making the system unavailable  

### 2. Vulnerabilities  
**Definition:**  
Weaknesses in an information system or its components that could be exploited.  
**Characteristics:**  
- Often undiscovered until exploited  
- Can exist in hardware, software, or processes  
- Require patching/mitigation strategies  

## Threat-Vulnerability Relationship
```mermaid
graph TD
    A[Vulnerabilities] -->|Can be exploited by| B[Threats]
    B --> C[Security Incidents]