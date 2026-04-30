---
aliases: 1b5d38e0-4522-46d9-b6e8-7e4d9932966b
modified: 2026-02-09 20:58:08
---
# Malware: Ransomware

## Definition
- Malicious software designed to:
  - Block system access **or**
  - Encrypt critical data
- Demands payment (usually cryptocurrency) for restoration

## Types
1. **Locker Ransomware**:
   - Locks entire system access
2. **Crypto-Ransomware** (Crypto-malware):
   - Encrypts specific files/data
   - Often includes payment deadline

## Key Characteristics
- **Financial Motivation**: Primary attacker incentive
- **Asymmetric Encryption**: Uses strong crypto algorithms
- **Double Extortion**: Threatens data leak if unpaid
- **Rapid Evolution**: New variants constantly emerge

## Attack Vectors
```mermaid
graph LR
    A[Phishing Emails] --> B[Ransomware]
    C[Exploit Kits] --> B
    D[Remote Desktop] --> B
    E[Drive-by Downloads] --> B
```

## Example
**CryptoLocker** is a form of malware prevalent in 2013 and 2014 which cyber criminals used to gain access to and encrypt files on a system. Cybercriminals used social engineering tactics to trick employees into downloading the ransomware onto their computers, infecting the network. Once downloaded, CryptoLocker would display a ransom message offering to decrypt the data if a cash or Bitcoin payment was made by the stated deadline. While the CryptoLocker ransomware has since been taken down, it is believed that its operators extorted around three million dollars from unsuspecting organizations.

**Phobos malware** – a form of ransomware that appeared in 2019. This strain of ransomware is based on the previously known Dharma (aka CrySis) family of ransomware.