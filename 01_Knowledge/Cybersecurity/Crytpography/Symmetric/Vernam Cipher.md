---
tags:
aliases: 50fb0faf-fc0f-4160-bc58-99ff7e6e0f08
created: 2025-11-22 15:55:22
modified: 2026-02-09 14:21:13
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# `= this.file.name`

a [[01_Knowledge/Information_and_Computer_Security/One Time Pad|One Time Pad]] Cipher

![[Obsidian_Management/attachments/Pasted image 20251122160029.png]]

- Vernam cipher, in its basic form, is a type of stream ciphers where we generate a keystream to be XOR’ed with the plaintext bits. 
- Decryption involves XOR operation with the same keystream and the ciphertext.
- Unlike block ciphers, it is not required plaintext messages are multiples of block size (eg. 128 bits).