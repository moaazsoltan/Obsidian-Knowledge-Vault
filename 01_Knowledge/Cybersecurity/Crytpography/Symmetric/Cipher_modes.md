---
tags:
aliases:
  - 3dbb8389-7f54-4953-8e89-0821c7440c1b
created: 2025-10-31 11:57:00
modified: 2026-02-09 14:21:13
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# Cipher_modes

## Common truths for all Block Cipher Modes
- The block size regardless of the AES variation is 128-bits
- The IV is always the same size as the block size. Meaning, regardless of the AES variation we are using the IV will always be 128 bits.
- Padding shows up as **extra bytes** in block modes (ECB/CBC), while stream-like modes (CFB/OFB) don’t pad at all. I used the size to decide whether padding has taken place or not

## Summary

| Mode                          | Type        | Uses IV           | Parallelizable   | Error Propagation | Typical Use                      | Padding      |
| ----------------------------- | ----------- | ----------------- | ---------------- | ----------------- | -------------------------------- | ------------ |
| Electronic Codebook **ECB**   | Block       | ❌                 | ✅ (encryption)   | 1 block           | Simple, random data              | ✅ Required   |
| Cipher Block Chaining **CBC** | Block       | ✅                 | ❌ (enc), ✅ (dec) | 2 blocks          | File encryption                  | ✅ Required   |
| Counter **CTR**               | Stream-like | ✅ (nonce/counter) | ✅                | 1 bit             | High-speed / parallel encryption | ❌ Not needed |
| **CFB**                       | Stream-like | ✅                 | ❌                | Several bytes     | Data streams                     | ❌ Not needed |
| **OFB**                       | Stream      | ✅                 | ✅                | 1 bit             | Real-time comms                  | ❌ Not needed |
- Monoalphabetic: Decryption of plaintext block is not dependant on its position
- Polyalphabetic: Decryption Dependant on position
### Quick Insights
- **ECB**: simplest but insecure for patterns  
- **CBC**: secure and common, but not parallelizable  
- **CTR:** block-cipher-based stream mode; **highly parallelizable**, random access, no padding; nonce/IV **must never repeat with same key**
- **CFB**: self-synchronizing stream mode  
- **OFB**: pure stream mode; error-tolerant but needs unique IVs

Think of **CFB/OFB** as _“stream adapters”_ for block ciphers.  
They don’t change what AES or DES fundamentally is, but they change **how you use** it — converting it from block-based to continuous streaming behaviour.
___
## ECB (Electronic Codebook Mode)
![[Obsidian_Management/attachments/Pasted image 20251123155250.png|250]]
**How it works:**
- Divides plaintext into fixed-size blocks (e.g., 128 bits).
- Each block is encrypted independently with the same key.

```
Plaintext1 ─► Encrypt ─► Ciphertext1  
Plaintext2 ─► Encrypt ─► Ciphertext2  
...
```

**Pros**
- Simple and fast  
- Errors don’t propagate (each block stands alone)

**Cons**
- Identical plaintext blocks produce identical ciphertext blocks → leaks patterns  
- Not secure for images, structured, or repeating data. Leaks Information

**Use case**
- Only safe for short, random, non-repetitive data (e.g., encrypting random keys)
___
## CBC (Cipher Block Chaining Mode)
![[Obsidian_Management/attachments/Pasted image 20251123155350.png|250]]
**How it works:**
- Each plaintext block is XORed with the previous ciphertext block before encryption.
- The first block uses an Initialization Vector (IV).

```
IV ─► XOR ─► Encrypt ─► C1  
C1 ─► XOR ─► Encrypt ─► C2  
C2 ─► XOR ─► Encrypt ─► C3  
...
```

**Decryption**
```
Decrypt(C1) XOR IV = P1  
Decrypt(C2) XOR C1 = P2
```

**Pros**
- Hides plaintext patterns  
- Commonly used for file and message encryption

**Cons**
- Encryption cannot be parallelized (depends on previous block)  
- Corruption in one ciphertext block affects two plaintext blocks  
- Requires random, unique IV

**Use case**
- General-purpose encryption (files, archives, communications)
___
# CTR ( Counter Mode)
**How it works**
- In essence a block cipher but behaves like a stream cipher
- It turns that block cipher into a **synchronous stream cipher**: you generate a keystream and XOR it with the plaintext, just like a stream cipher / OTP.

![[Obsidian_Management/attachments/Pasted image 20251123160642.png|500]]

**Pros**
- Highly **parallelizable** (each counter block independent).
- No padding needed (can truncate keystream for last partial block).
- Supports **random access**: can jump to block `i` by using counter `i`.
- Bit errors in ciphertext affect only the **corresponding bit** in plaintext (no propagation).
- Clean “block cipher → stream cipher” construction.

**Cons**
- **Never reuse the same (key, nonce, counter sequence)** → becomes a two-time pad (leaks `P1 ⊕ P2`).
- Not self-synchronizing: losing or inserting bits/blocks breaks alignment.
- Requires careful implementation of counters and nonces (must be unique, correctly incremented).
---
## CFB (Cipher Feedback Mode)

**How it works:**
- Converts block cipher into a self-synchronizing stream cipher.
- Encrypts the previous ciphertext (or IV), then XORs with plaintext.

```
Encrypt(IV) ─► XOR with P1 ─► C1  
Encrypt(C1) ─► XOR with P2 ─► C2  
...
```

**Pros**
- No need for padding  
- Works with smaller data units (bytes or bits)  
- Self-synchronizing after transmission errors
**Cons**
- Bit errors propagate for several blocks  
- Not parallelizable
**Use case**
- Real-time or streaming encryption (variable-length data)
___
## OFB (Output Feedback Mode)

**How it works:**
- Converts block cipher into a synchronous stream cipher.
- Continuously encrypts the previous output, not the ciphertext.

```
Encrypt(IV) ─► Output1 ─► XOR with P1 ─► C1  
Encrypt(Output1) ─► Output2 ─► XOR with P2 ─► C2  
...
```

**Pros**
- Errors don’t propagate (bit errors only affect corresponding bit)  
- Keystream can be precomputed  
- Parallelizable

**Cons**
- Never reuse the same IV with the same key → leaks plaintext XORs  
- Not self-synchronizing (loss of bits breaks sync)

**Use case**
- Real-time communication, secure streams, or low-latency systems

___

