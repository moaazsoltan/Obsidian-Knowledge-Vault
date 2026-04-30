---
tags:
aliases: 56ba8e41-9f8d-4a4e-b9c4-9a827831a57a
created: 2025-11-20 17:43:35
modified: 2025-11-25 01:18:53
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# `= this.file.name`
## Role of Crypto
Cryptography by itself is fairly useless. Cryptography takes on the role of the lock: it has to distinguish between “good” access and “bad” access.

## Kerckhoff’s Principle
The security of the encryption scheme must depend only on secrecy of the key and not on the secrecy of the algorithms.
Reasons:
1. Algorithms are hard to change and secrets are hard to keep.
2. It is very easy to make a small mistake and design a cryptographic algorithm that is weak.

## Exhaustive Key Search


## Computation Security
Today, most encryption methods used in practice only support computational security. 
- We protect against an adversary modelled to be only having finite computational resources. 
- He cannot try all the keys in the key search space, after all.
## Information Theoretic Security
