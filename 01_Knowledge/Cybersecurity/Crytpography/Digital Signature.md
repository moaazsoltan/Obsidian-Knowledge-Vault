---
tags:
aliases: a7531987-603b-4d2b-904e-d72fc78c39e7
created: 2025-11-22 16:35:54
modified: 2026-02-09 14:21:12
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# Digital Signature

Three security services it provides:
- **Authentication**: assurance of the identity of the signer.
- **Integrity**: assurance that the message is not altered after it is signed.
- **Non-repudiation**: blocking a sender’s false denial that he or she signed a particular message, thus enabling the receiver to easily prove that the sender actually did sign the message.

## keys
Public and private keys are reserved for encryption and decryption of data. For digital signatures the correct terminology should public-key operation and private-key operation.

Signatures are generally used with hash functions for efficiency purposes


![[Obsidian_Management/attachments/Pasted image 20260108231031.png|750]]

## MACs vs Digital Signatures

- A **MAC** _does_ give **integrity** **and** **authenticity** (more precisely: _message origin authentication_) **to someone who shares the secret key**.
- A MAC **cannot provide non-repudiation** because the sender and receiver **share the same key**, so **either of them could have created the MAC**. That means you can’t later prove to a third party “only Alice could’ve sent this.”
So:
- **MAC ⇒ integrity + (symmetric) authenticity, no non-repudiation**
- **Digital signature ⇒ integrity + authenticity + non-repudiation** (publicly verifiable; only the private-key holder can sign