---
tags:
aliases:
created: 2025-12-24 20:02:52
modified: 2025-12-24 23:45:04
visit-later: true
parent:
uid:
---
# Question 1
# 5G Security: SUCI vs. SUPI FAQ

### 1. Why is the SUCI sent before authentication?
The **SUCI (Subscription Concealed Identifier)** is sent first primarily to protect **user privacy**. 

In older generations (like 4G), the device sent its permanent ID (IMSI) in plain text. This allowed "IMSI Catchers" (Stingrays) to track users. In 5G, the UE encrypts the permanent ID (SUPI) using the **Home Network’s Public Key** before sending it. This ensures that only the intended home network can decrypt it, preventing attackers from identifying or tracking the user during the initial connection.

---

### 2. Why can't the UE authenticate the network first?
This is a "chicken-and-egg" problem. 

To authenticate the network, the UE needs to verify a cryptographic challenge. However, the network cannot generate that specific challenge until it knows **who** the user is. 
* Authentication in cellular networks is based on **symmetric keys** shared between the SIM card and the Home Subscriber Server (HSS/UDM).
* If the network doesn't have an identity (SUCI/SUPI), it doesn't know which secret key to use to prove its identity to the UE.



---

### 3. What changes would be needed to send SUPI after network authentication?
To flip the process, the 5G architecture would need to move away from user-specific symmetric keys for the initial handshake. Required changes would include:

* **Public Key Infrastructure (PKI) for Base Stations:** Every cell tower (gNB) or core access function (AMF) would need a digital certificate signed by a trusted authority. The UE would verify the network's certificate (similar to how a browser verifies a website via HTTPS).
* **Anonymous Key Exchange:** The UE and the Network would need to perform an anonymous Diffie-Hellman exchange to establish a secure tunnel *before* any identity is exchanged.
* **Heavy Computational Overhead:** Processing certificates for millions of devices at the "edge" would require significantly more processing power in the base stations and might increase the time it takes to connect to a cell (latency).

___
## Homework 2 — Model Answers (Obsidian)

## Question 1

### (1) Why must SUCI be sent before first authentication?
At first contact the UE has no security context and the radio link is observable/forgeable. Sending the permanent identity $SUPI$ in the clear enables IMSI-catcher/rogue base-station style tracking. 5G therefore sends $SUCI$ (a concealed form of $SUPI$) so the network can identify the subscriber (and route to the correct home network) without revealing $SUPI$ over the air.

### (2) Why can’t the UE authenticate the network first and then send SUPI inside a secure channel?
Because the “secure authenticated channel” (NAS/AS protection) is established using keys derived from the authentication run (key hierarchy culminating in $K_{AMF}$ and NAS Security Mode). Before 5G-AKA / EAP-AKA’ completes, UE and network do not share the integrity/ciphering keys needed to protect $SUPI$.

### (3) What would need to change to send SUPI only after the UE authenticates the network?
You would need a new pre-AKA bootstrapping step that provides (i) network authentication and (ii) key establishment *before* revealing subscriber identity. Concretely, this implies:
- A PKI / certificate-based mechanism (or equivalent trust anchor) so the UE can authenticate the network pre-AKA.
- An ephemeral key exchange (e.g., Diffie–Hellman style) to create an initial confidential+integrity-protected channel.
- Then send $SUPI$ inside that protected channel.
This is a fundamental redesign because current 5G establishes protection only after AKA-derived keys are available (e.g., via $K_{AMF}$ and subsequent NAS/AS security setup).
