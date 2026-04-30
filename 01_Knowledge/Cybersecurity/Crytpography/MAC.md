---
tags:
aliases: 09b5d18c-0cc5-498d-bf22-6c4a23a17f12
created: 2025-11-22 17:01:05
modified: 2026-02-09 14:21:13
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# `= this.file.name`


- MAC is a number that is appended to a digital message.
	- The purpose is not secrecy but only to authenticate the message e.g. to verify that an email is really coming from your advisor. Assume you and your advisor share a secret key k.  
Your advisor computes a MAC of the message P with the shared secret key k yielding an output MAC M1k. 
He then sends P as well as M1k to you. 
When you get P, you also compute a MAC by using k and obtain the MAC M2k. 
If M2k is as same as M1k, the message is really coming from your advisor, otherwise not. 

Message Authentication Codes:
Inputs: A fixed lengths key (K), an arbitrary length message (M) 
Output: A fixed length tag (t) value. 
Some properties: 
- Obtaining a message for a given tag value without the knowledge of the used key should be computationally unfeasible. 
- For a given (M,t) pair, obtaining another message resulting in the same tag value without the knowledge of the used key should be computationally unfeasible. 
- Used for integrity protection. 
- Generally M and t are sent to the receiver so that the receiver computes the tag value from the M and K and compares the received tag value with the computed tag value.


## Mac Generation and Verification
![[Obsidian_Management/attachments/Pasted image 20251122170306.png|750]]