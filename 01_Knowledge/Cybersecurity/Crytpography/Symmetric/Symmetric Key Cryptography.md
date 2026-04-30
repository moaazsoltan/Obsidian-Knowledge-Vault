---
tags:
aliases: 40321f76-6d30-4349-9898-f4483714a15b
created: 2025-11-21 22:54:47
modified: 2025-11-25 01:18:55
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# Symmetric Key Cryptography
> The keys used in security-related transformations in sender and receiver sides are same. Same key used in encryption and decryption• 
> 
•  E: KxP → C
•  D: KxC → P
•  ∀p ∈ P, k ∈ K D k, E k, p = p

There are basically two ways to make a symmetric cipher:
- **Stream cipher**: The encryption rule depends on the plaintext symbol’s position in the stream of plaintext symbols.
	- e.g.: Vigenere, RC4, A5
- **Block** **cipher**: Encrypt several plaintext symbols at once in a block. 
	- e.g.: DES, AES, Twofish, RC6
## Block Ciphers VS stream ciphers
Block ciphers split data into blocks whereas stream ciphers encrypt the whole data as is

## Block Ciphers
- In block ciphers, we partition the plaintext into blocks and encrypt each block one by one.
- The most important parameters in block ciphers (in a blackbox model) is the block length and the key length.
- We apply padding if the size of the message is not exactly equal to the block size(s).
## Stream ciphers
Encrypt data of arbitrary lengths

## Message Expansion
- Symmetric ciphers typically protect the length.
- However, most of the time, to protect integrity, we add authentication tags to the encrypted messages.
- In addition, sometimes we need to reserve space for additional parameters (e.g., IVs, nonces).
## Modes of Operations
Both stream and block ciphers are different [[Modes of Operations]]. 