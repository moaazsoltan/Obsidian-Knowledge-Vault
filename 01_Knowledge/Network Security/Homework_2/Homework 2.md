---
tags:
aliases:
created: 2025-12-24 15:24:34
modified: 2025-12-24 23:45:05
visit-later: true
parent:
uid:
---
# Homework 2

## Question 1
### Questions
1. In 5G, why is the SUCI required to be sent by the UE to the network prior to running authentication for the first time? 
2. Why cannot the UE first authenticate the network and send the SUPI in an authenticated secure channel? 
3. What kind of changes in the design of 5G network security would be required to send SUPI after the UE authenticating the network?
### Answers

1. At first contact the UE has no security context and the radio link is observable/forgeable. Sending the permanent identity SUPI in the clear enables IMSI-catcher/rogue base-station style tracking. 5G therefore sends SUCI (a concealed form of SUPI) so the network can identify the subscriber (and route to the correct home network) without revealing SUPI over the air.

2. Because the “secure authenticated channel” (NAS/AS protection) is established using keys derived from the authentication run (key hierarchy culminating in $K_{AMF}$ and NAS Security Mode). Before 5G-AKA / EAP-AKA’ completes, UE and network do not share the integrity/ciphering keys needed to protect $SUPI$.

3. To safely relay SUPI only after the UE authenticates the network, 5G security would need a  different pre-AKA protocol implementation that provides _network authentication + key establishment_ before revealing the subscriber identity. To successfully accomplish that the following is necessary:
	- a Pre -AKA protocol  which would authenticate then sending SUPI in a secure channel. Examples:
		- A Certificate system of sorts this would ultimately require a public authority or a mechanism to verify certificates
		- Public key cryptography implementations
	- A session (ephemeral) key exchange prior to sending SUPI
		- this would be similar to a Diffie-Hellman ephemeral key.
		-  This would first be used establish confidentiality/integrity, then to send SUPI inside that protected channel.
	- Fundamental redesign of 5G-AKA/EAP-AKA. 
		- The current 5G security model already has a key hierarchy which makes it hard to do this without a fundamental change. The secure channel and later protection are built _after_ AKA using keys like $K_{AMF}$ , and later security relies on this key hierarchy. So we'd essentially require  fundamental modification of how 5G approached initial contact, initial authentication and establishing a secure channel.

## Question 2

### Question
Show how an *active attacker* can obtain $SQN_B$ 

### Answer

**Assumption:** the attacker knows (or can estimate) the current $SQN_A$ within the $\delta$ freshness window (e.g., by having observed a previous successful run or by tracking state over time), so the offline search is over at most $\delta$ candidates.

#### Observation
The “encryption” is a reused XOR pad:
$$C = E(K_A,SQN_B)= f(K_A)\oplus SQN_B.$$
If an attacker learns one valid plaintext $SQN_B$ corresponding to one observed $C$, then:
$$f(K_A)=C\oplus SQN_B,$$
and thereafter every observed $SQN_B$ is recoverable as:
$$SQN_B = C\oplus f(K_A).$$

#### How an active attacker acquires $SQN_B$
1. The attacker repeatedly initiates runs with $B$ (by sending $E_{pk_B}(A)$) to force $B$ to output tuples $(R_i, MAC_i, C_i)$ while $SQN_B$ increments by 1 each run.
2. The attacker forwards one captured response to $A$. If $A$ accepts, then by the protocol’s freshness check:
$$SQN_A < SQN_B < SQN_A + \delta,$$
so the unknown $SQN_B$ lies in a window of size at most $\delta$.
3. Offline, the attacker brute-forces only that window. For each candidate $s\in(SQN_A, SQN_A+\delta)$, compute a candidate mask:
$$k = C\oplus s.$$
4. Use another ciphertext from the *next* run, $C'$, to validate the candidate via the “+1 per run” property:
$$C' \oplus k \stackrel{?}{=} s+1.$$
Only the correct $s$ makes the increment relation consistent.
5. Once $s$ is found, the attacker has obtained $SQN_B=s$, and also learns $f(K_A)=k$, enabling decryption of any other observed $SQN_B$ as $SQN_B=C\oplus f(K_A)$.

### Conclusion
This works because $f(K_A)$ is reused as a fixed XOR mask (pad reuse) and the protocol restricts valid $SQN_B$ to a small acceptance window, making the offline recovery feasible.


## Question 3
### Question Outline
Assume a protocol uses:
- Stream cipher $E$ for confidentiality:
  $E_{K_2}(IV, P) = G_{K_2}(IV) \oplus P$
  where $G$ is the keystream generator.
- Linear integrity algorithm $M$:
  $M_{K_1}(a \oplus b) = M_{K_1}(a) \oplus M_{K_1}(b)$.

**Protocol**:
- Sender sends $IV$ and $E_{K_2}(IV,\, P \Vert M_{K_1}(P))$.
- Receiver decrypts to get $P \Vert M_{K_1}(P)$, recomputes $M_{K_1}(P)$, and checks equality.

**Task:** Show that an active MITM attacker can alter $P$ without being detected, without knowing $K_1$ or $K_2$. 
### Answer
**Assumption**:  Although written as $M_{K_1}$, the integrity code is linear (CRC/LRC-style) and effectively forgeable . The attacker can compute $M(\Delta)$ directly.

Sender transmits $(IV, C)$ where:
$$C = E_{K_2}(IV,\, P \Vert M_{K_1}(P)) = G_{K_2}(IV)\oplus (P \Vert M_{K_1}(P)).$$

An active attacker chooses any $\Delta$ (same length as $P$) and flips the ciphertext as:
$$C' = C \oplus (\Delta \Vert M_{K_1}(\Delta)).$$
Receiver decrypts:
$$C' \oplus G_{K_2}(IV)
= (P\Vert M_{K_1}(P)) \oplus (\Delta \Vert M_{K_1}(\Delta))
= (P\oplus \Delta)\ \Vert\ (M_{K_1}(P)\oplus M_{K_1}(\Delta)).$$

Receiver recomputes the tag on the decrypted message:
$$M_{K_1}(P\oplus \Delta) = M_{K_1}(P)\oplus M_{K_1}(\Delta)$$
(using linearity), which matches the decrypted tag. Therefore the receiver accepts $P\oplus \Delta$ and does not detect tampering.
### **Conclusion:**
The computed MAC matches the received MAC exactly. The receiver accepts the altered message $P \oplus \Delta$ as authentic and remains unaware of the modification because stream ciphers are malleable and the integrity mechanism is linear. The uses utilises this linearity for his attack.

## Question 4

### Question
In this mutual authentication protocol, Alice and Bob use a shared secret key $K_{AB}$ and a function $F$ (e.g., a HMAC or a block cipher) to verify identities using challenges (nonces $R1, R2$). 

A **reflection attack** occurs when an attacker tricks the responder into solving its own challenge in a concurrent session.
### Answer
#### The Reflection Attack Scenario

In this attack, Eve ($E$) wants to impersonate Alice ($A$) to Bob ($B$). She does not know the secret key $K_{AB}$. To succeed, she opens two parallel sessions with Bob.

##### Session 1 (Eve initiates)
1. **$E(A) \rightarrow B$**: "I'm Alice", $R2$
2. **$B \rightarrow E(A)$**: $R1, F(K_{AB}, R2)$
   > Bob has proved his identity to "Alice," but now Bob expects "Alice" to prove her identity by returning $F(K_{AB}, R1)$. Eve cannot calculate this yet.

##### Session 2 (The "Reflection")
3. **$E(A) \rightarrow B$**: "I'm Alice", $R1$
   > Eve "reflects" Bob's own nonce $R1$ from Session 1 back to him in a new session.
4. **$B \rightarrow E(A)$**: $R3, F(K_{AB}, R1)$
   > Bob, acting as the responder in Session 2, calculates $F(K_{AB}, R1)$ and sends it to Eve.

##### Completing Session 1
5. **$E(A) \rightarrow B$**: $F(K_{AB}, R1)$
   > Eve takes the value provided by Bob in Session 2 and sends it to Bob in Session 1.
   
**Result:** Bob verifies the value in Session 1 and believes he is talking to Alice.

## Countermeasures

To prevent this attack, the protocol must ensure that a response generated by the responder cannot be reused as a valid response for the initiator. Some possible counter measures are
- Nonce Data 
	- Timestamps, sequence numbers
- Inclusion of identifiers
	- Defining to whom the a challenge is intended. For Example:  Bob $\rightarrow$ Alice: $R1, F(K_{AB}, \text{"Responder=Bob", } R2)$
- Directional Specific Keys 
	- Whether the key is "outgoing" from Bob or "incoming" so one is not able to trick Bob into solving his own key

___

