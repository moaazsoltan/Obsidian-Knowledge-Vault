---
tags:
aliases:
created: 2026-01-11 17:55:04
modified: 2026-02-17 11:35:08
visit-later: true
parent:
uid:
---
## Wireless Security
Alice -> Mobile Phone
Bob -> Mobile network operator (gnb, core network)
- Principles : Secret key shouldn't be used in many places to not increase attack surface
	- Key hierarchy, many keys
	- long term key in the core network which is also injected in the UE
	- otherwise must constantly communicate with core network which is expensive
		- Drive a key for each interface
	- A key known by one base station is not used by another base station.
	- Each entity has its own key for the UE. Biggest challenge for mobile network
Air interface, N1 and N2 and N3 stratum all have different keys.
- Ephemeral Diffie Hellman key is used

## Roaming
- Go to Sweden
- Operator has no information about UE or the Long term key
- UE connected to serving network which connects to Home network
	- Home network doesn't give key to server network

## Threats
- Spoofing: Impersonation
- Tempering: Data integrity
- Information disclosure: Confidentiality

## How a 5G connection is Established
- SUPI -> SUCI : protect subscriber's identity. 
-  Encrypt SUPI using home network public key (ECEIS)
- DH is used and UE generates ephemeral DH keys
- So UE does two things:
	- UE generates session key
	- Performs symmetric key operation and sends then SUCI

## Registration and subscriber authentication and key agreement
- Happen Together
	- Identification
	- Authentication
	- Key agreement
	
## Why 3 different crypto algorithms
- Crypto Agility
- Comparability with different networks, standards
- Backups in case an algorithm is broken / compromised. (Defence in depth)

## 5G  connection establishment operation
1. UE -> gNB -> AMF
2. Send SUCi which is a protected mapping to SUPI to prevent eaves dropers.
	1. No crypto yet
3. AMF uses SUCI to raech the right home network
4. Home network betwork retrives SUPI based on SUCI and fetches their respective symmetric key
5. Authentication challenge generated to UE using K (5g AKA EAP AKA')
6. UE sovles challenge
7. UE authenticates the network using AUTC / MAC
8. Sessions keys derivation
	1. Integrity
	2. Encryption

## Security in the user and control plane stacks
- Access stratum (UE and Base station): PDCP
- UE -> core netowkr: NAS layer
