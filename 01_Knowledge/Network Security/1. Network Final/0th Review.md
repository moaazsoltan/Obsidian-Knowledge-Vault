---
tags:
aliases:
  - bd0be89:0a44a492f968e5452f0767d72
created: 2025-11-24 20:25:14
modified: 2026-02-09 14:21:13
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# `= this.file.name`


> - DH isn't an encryption algor! Just key exchange
## How to protect a netowrk
### Adversary Model
- Adversary learn encrypted data
- Modify encrypted data
- Sit between communication parties
- What is the computation power of adversary/
	- Short term or long term secrecy

### Protection Mechanisms or cybersecurity tools
- DDOS protection
- IDS / IPS
- Firewall
- Network Access control
## Approach
- Pentest
- Anomaly detection
- Compliance Checks
- Vulnerability management
- IDS / IPS
- Telemetry
### Communication with security models
- Secure channels established
- Broadcast communication
- Multicast communication

### Where to depoly security mechanisms
Application, transport, network or datalink layer

## Cryptography intro
- Kerckoff's Principle.
	- Key secrecy not algorithms
- Adversary Model
- Consider how long messaging confidentiality matters for to decide key sizes

### Types of attacker models
> Not really important
- Known plaintext attack
- COA
- CPA
- CCA
- Adaptive chose cipher text attack
### Security definition
- Information-theoretic security
- Computational Security
### OTP
P and K are the same. just XOR them. 
Cipher text should over no advantage to the attacker

### Redundancy Checks
- Can't check if data has been modified
### Freshness
- How to repvent replay attacks
	- use time stamps o message sequence numbers


## Symmetric Key Crypto
- Same key for encryption and decryption.
- Blocker cipher
	- Same key for each block
	- Leaks information
- Stream ciphers
	- Issue with IV and key reuse
	- is practical but not perfectly secure

### CBC
![[Obsidian_Management/attachments/Pasted image 20251125233215.png|500]]
![[Obsidian_Management/attachments/Pasted image 20251125234229.png|500]]
- Modes of operation
	- Monochromatic
		- Independent of location of plain text sequence
	- Alphabetical depends on the place of the block

### Can hash functions be uesd for integrity
- Depends on how you use it


### Mac
- same as hash but it has a key

CBC MAC
## PKC
- Authentication
- Signature and verification diagram. Slide 5
- RSA based on factorisation problem
- computing big N RSA is no longer secure
	- I need to work on this a bit
- RSA signature issue slide 20
- Speed comparisons
- Questions about signature and encryption

## CA Models
- Monopoly
	- monopoly with registration authoritier
- delegated CA
- Oligarchy
	- Many root CAs
	- model of web security
	- 
- Anarchy
## Revocation
Revocation
• Mechanisms to cancel certificates compromised before expiration
• Certificate Revocation List (CRL): list of revoked certificates, published periodically by the CA
• Delta CRLs: Only the changes since the last issue are published
• Online Revocation Servers: No CRL
X.509: Certificate data structure
## Key Management
- MitM attack against DH
- MitM attack against RSA
- CA is used to verify user public keys
- DH with certificates
- Revocation is important 15th slide
- X.509 certificate. Fields. machines need to parse information

## KDC VS CS

| KD                        | CA                       |
| ------------------------- | ------------------------ |
| Symmetric key             | public key               |
| can lsiten if compromised | Compromised can't listen |
| must be online            | can be offline           |
| faster                    | not disclosure sensitive |
## Authentication
- Non Cryptographic
	- Password
		- Offline password guessing:
			- Exhaustive Key Search
			- Dictionary Attack
			- Pre-Computed table
	- Biometric
	- Address based
- Cryptographic
	- Pre-shared symmetric key
	- KDC
	- Public key

## Symmetric key chalenge response
- Receive challenge
- Provide response using secret key pr private key if pk approach

## Mutual authentication
- Reflection attack
- Solution
	- Different keys for alice and bob
	- Formatted challenges
## WEP
- Old Wifi protocols
- Security Problems
	- Weak stream cipher
	- Small IV: bad for stream cipher
	- CRC-32: weak cipher

## public key response
- Signatures
- Obob acrypts with alice public key and alice decrypts it and sends it back to bob as proof
## nonces
- Freshness



