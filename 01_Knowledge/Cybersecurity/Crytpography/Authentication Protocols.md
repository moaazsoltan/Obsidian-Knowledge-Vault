---
tags:
aliases:
created: 2026-01-11 21:42:08
modified: 2026-02-09 14:21:12
visit-later: true
parent:
uid:
---
## Basic Unilateral Authentication
![[Obsidian_Management/attachments/Pasted image 20260110145245.png|750]]
## Challenge response
![[Obsidian_Management/attachments/Pasted image 20260110145411.png|750]]
- ! Attacker can do an offline attack for a precomputed password has

## key Distribution VS Key tansfer
- **KDC (Key Distribution Center):** The **server generates** the session key KABK_{AB}KAB​ and sends an **encrypted copy** to Alice and an **encrypted copy** to Bob (using their long-term keys with the server).
- **KTC (Key Translation/Transfer Center):** **Alice generates** the session key KABK_{AB}KAB​; the server **re-encrypts / wraps** it so **Bob can decrypt it** (since Alice and Bob don’t share a long-term key).

| KD                        | CA                       |
| ------------------------- | ------------------------ |
| Symmetric key             | public key               |
| can lsiten if compromised | Compromised can't listen |
| must be online            | can be offline           |
| faster                    | not disclosure sensitive |

## Mutual Authentication
![[Obsidian_Management/attachments/Pasted image 20260110150550.png|500]]![[Obsidian_Management/attachments/Pasted image 20260110150604.png|500]]

- ! Prone to a reflection attack
- $ Countermeasures: Nonce data, direction information, unique password for each

## RSA Authentication (challenge–response)

- **Alice picks a random nonce** $r_A$ (a fresh challenge).
- **Alice → Bob:** sends
  - $H(r_A)$ (a check value for the nonce),
  - her identity $A$,
  - and $E_B(r_A, A)$ = “$r_A$ and $A$ encrypted with **Bob’s public key**”.
- **Bob decrypts** $E_B(r_A, A)$ using **Bob’s private key** and recovers $r_A$.
- **Bob → Alice:** sends back $r_A$.
- **Alice checks** the returned $r_A$ matches what she chose (compare to her stored $r_A$, or verify against $H(r_A)$).

> **Key idea:** If Bob can return $r_A$, he must have decrypted $E_B(r_A, A)$ → proof he has Bob’s private key (authentication of Bob).

## Unique Identifiers for nonce data
1. Random numbers
2. Sequence numbers
3. Timestamps
4. Context

## Station to Station Protocol
![[Obsidian_Management/attachments/Pasted image 20260110154108.png|750]]


## Password-Authenticated Encryption - PAKE

![[Obsidian_Management/attachments/Pasted image 20260110154304.png|750]]


![[Obsidian_Management/attachments/Pasted image 20260110154250.png|Vulnreable of offline password guessing attacks|750]]


## Encrypted Key exchange

![[Obsidian_Management/attachments/Pasted image 20260110154332.png|still vulnerable to password guessing attacks|750]]

- ! Single point of failure which is computing
- $ really strong password
## DH-EKE
![[Obsidian_Management/attachments/Pasted image 20260110154437.png|750]]

