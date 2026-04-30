---
tags:
aliases: d715eb0c-743e-4112-a753-3adac4c61400
created: 2025-11-20 22:00:10
modified: 2026-02-17 11:35:09
visit-later: true
parent:
---
# `= this.file.name`
# Network Security – Week 1 (Intro)

## 1. What is network security?

- **Network security** = protection of computer networks against attacks.
- To design protections, we must know:
  - The **network architecture** (how things are connected)
  - The **possible threats** to that architecture

---

## 2. Example threats & the CIA triad

Think in terms of **C**onfidentiality, **I**ntegrity, **A**vailability (CIA):

- **DoS / DDoS attacks** → mainly **availability**
- **Unauthorized access** to network devices, servers, PCs → **confidentiality**
- **Malware injection** (malicious software on hosts) → **C, I, A**
- **Unauthorized access to stored data** → **confidentiality**
- **Unauthorized modification / deletion of data** → **integrity, availability**
- **Ransomware / data destruction** → **availability**
- **Unauthorized config changes** on network devices & servers → **integrity, availability**
- **Eavesdropping on data in transit** → **confidentiality**
- **Misuse of resources** (botnets, crypto-mining, etc.)
- **Social engineering** → can affect **C, I, A**

---

## 3. Adversaries & protection requirements

We **can’t** deploy every possible defence everywhere (cost, complexity, usability).

So we must reason about:

- **Adversaries’ capabilities**
  - Passive vs active
  - Insider vs outsider
  - Their goals and power
- **Protection requirements** for each asset:
  - Confidentiality, integrity, replay protection
  - Non-repudiation
  - Prevention of malicious use / unauthorized access

If there is **no sensitive data**, strong **encryption may be unnecessary** (adds cost, delay, power use).

---

## 4. Generic approach: control all “doors” of the network

Idea: **take all input and output doors under control**:

- Emails
- Internet-facing applications
- Employees / visitors
- Physical access to the network & data center
- File / data transfers with other companies
- USB sticks and removable media
- Printers
- Integration with other networks
- Physical documents, PII, employee devices
- Side-channel / electromagnetic information leakage

---

## 5. Prevention / defence mechanisms

### Physical mechanisms

- Perimeter security, cameras, guards
- Fire prevention systems
- Backup & disaster recovery centers

### Cyber / technical mechanisms

- Firewalls, **WAF**
- **IDS/IPS**
- **SIEM**
- **DDoS protection**
- **IDM**, **NAC**
- Endpoint Detection & Response (**EDR**)
- **SOAR**
- Vulnerability management, penetration testing
- Anti-virus
- Anomaly detection
- Compliance checks, etc.

### Administrative mechanisms

- Security policies
- Procedures
- User training and awareness

---

## 6. Why cryptography is still needed

Even with all the tools above, **cryptography is necessary** to protect data:

- When it **leaves the network**
- When it is **in transit**
- When it is **at rest** (stored)

Crypto & secure communication provide:

- Confidentiality
- Integrity
- Authentication
- Non-repudiation, etc.

Examples:

- Symmetric: **AES**
- Asymmetric: **RSA**, **Diffie–Hellman**
- Hash / MAC: **SHA-1, SHA-2**
- Digital signatures, **PKI**
- Protocols: **SSL/TLS (HTTPS)**, **IPsec**, **SFTP/FTPS**, **DNSSEC**, **PGP**, **S/MIME**

Course focus: **communication security** (crypto + protocols).

---

## 7. Communication security model

Basic model:

- Host A sends a **message** to Host B over an **insecure channel** with a possible adversary.
- To secure this:
  - Apply a **security transformation** at the sender (encrypt, sign, MAC).
  - Apply the **inverse transformation** at the receiver.
  - Use shared or related **secret information** (key) at both ends.
- Because the opponent does **not** know the secret, they should not be able to break the security.
- This creates a **secure channel** over an insecure network.

Variants:

- **Hop-by-hop security**: protection between each pair of nodes, not true end-to-end.
- **Multicast**: one sender → many receivers; key management per-receiver or per-group.
- **Broadcast**: everyone can receive; confidentiality may not matter, but integrity/authentication still can (e.g. authenticated broadcasts).

---

## 8. Security requirements & attack types

Before designing security:

- Define **risks**
- Define the **opponent** and their **capabilities**
- Decide needed properties: **confidentiality, integrity, authentication, etc.**

### What can the opponent do?

**Passive attacks**

- Eavesdropping / unauthorized access to information
- Traffic analysis

**Active attacks**

- **Impersonation** (masquerade)
- **Replay** (capture and resend)
- **Message modification**
- **Denial of Service (DoS)**
- **Repudiation** (denying having sent a message)

---

## 9. Where to deploy security (layers)

Using a 4-layer TCP/IP view:

- **Application layer**
- **Transport layer**
- **Network layer**
- **Data link layer**

Examples of where security lives:

- **TLS** → **transport layer**
- **PGP** → **application layer** (email)
- **IPsec** → **network layer**

These mappings are important to remember: *which protocol secures which layer*.
