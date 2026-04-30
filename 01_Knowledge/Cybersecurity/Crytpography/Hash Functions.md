---
tags:
aliases: c5792160-2ec9-4296-9d7e-65c6563b3ac9
created: 2025-11-22 16:44:16
modified: 2026-02-09 14:21:12
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# `= this.file.name`
> [!quote]
> Hash functions are the Swis Knight of Cryptography


- A hash function is a function that takes as input an arbitrary long string of bits and produces a fixed-size result. A secure checksum, essentially.
- There are several requirements for a hash function:
	- It must be a **one-way** (pre-image resistance) function: given a message m it is easy to compute h(m) but given a value x it is not possible to find an m such that h(m)=x
	- **Second pre-image resistance** (weak collision resistance) property: For a given value x, it is computationally infeasible to find x’ such that h(x)=h(x’)
	- **Collision resistance** property: It is computationally infeasible to find two different pairs x,y such that h(x)=h(y)


![[Obsidian_Management/attachments/Pasted image 20251122164611.png|750]]

## Applications
File Integrity Protection
Password Verification
Digital Signatures
### Signature with hashing functions
![[Obsidian_Management/attachments/Pasted image 20251122165002.png|750]]

## The birthday paradox
Hash functions map many inputs to a fixed-size output, so collisions are inevitable; the _birthday paradox_ tells us that for an `n`-bit hash, collisions appear after about $2^{\frac{n}{2}}$ trials, which is why the collision security of hash functions is “half the bit-length


## Merkle Hash

A **Merkle hash tree** is a binary tree where each node is a hash of its children, giving a single **root hash** that securely represents a large collection of data and allows **efficient integrity proofs** for individual pieces.