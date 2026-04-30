---
tags:
aliases:
created: 2025-12-24 19:52:25
modified: 2026-02-17 11:35:09
visit-later: true
parent:
uid:
---
# Question 3
## Question 3
### Answer (polished)

Let the sender transmit:
- $IV$
- $C = E_{K_2}(IV,\; P \Vert M_{K_1}(P))$

Since $E$ is a stream cipher, encryption is XOR with a keystream that depends only on $IV$:
$$C = G_{K_2}(IV) \oplus (P \Vert M_{K_1}(P))$$

---

#### Step 1: Attacker modifies the ciphertext
Let the attacker choose any bitmask $\Delta$ (same length as $P$), and modify the ciphertext as:
$$C' = C \oplus (\Delta \Vert M_{K_1}(\Delta))$$

---

#### Step 2: Receiver decrypts the modified ciphertext
The receiver decrypts using the same keystream $G_{K_2}(IV)$:
$$P_{\text{rec}} \Vert T_{\text{rec}} = C' \oplus G_{K_2}(IV)$$

Substitute $C'$:
$$= \big(C \oplus (\Delta \Vert M_{K_1}(\Delta))\big) \oplus G_{K_2}(IV)$$

Substitute $C = G_{K_2}(IV) \oplus (P \Vert M_{K_1}(P))$:
$$= \big(G_{K_2}(IV) \oplus (P \Vert M_{K_1}(P)) \oplus (\Delta \Vert M_{K_1}(\Delta))\big) \oplus G_{K_2}(IV)$$

The $G_{K_2}(IV)$ terms cancel:
$$= (P \Vert M_{K_1}(P)) \oplus (\Delta \Vert M_{K_1}(\Delta))$$
$$= (P \oplus \Delta) \Vert (M_{K_1}(P) \oplus M_{K_1}(\Delta))$$

So the receiver obtains:
- $P_{\text{rec}} = P \oplus \Delta$
- $T_{\text{rec}} = M_{K_1}(P) \oplus M_{K_1}(\Delta)$

---

#### Step 3: Integrity check still passes
The receiver recomputes the tag on the decrypted plaintext:
$$M_{K_1}(P_{\text{rec}}) = M_{K_1}(P \oplus \Delta)$$

Because $M$ is linear:
$$M_{K_1}(P \oplus \Delta) = M_{K_1}(P) \oplus M_{K_1}(\Delta)$$

But this equals the received tag:
$$T_{\text{rec}} = M_{K_1}(P) \oplus M_{K_1}(\Delta) = M_{K_1}(P \oplus \Delta) = M_{K_1}(P_{\text{rec}})$$

---

### Conclusion
The computed tag matches the received tag, so the receiver accepts the modified plaintext $P \oplus \Delta$ as authentic.  
This works because stream ciphers are malleable (bit flips in ciphertext cause predictable bit flips in plaintext) and the integrity mechanism is linear, allowing the attacker to adjust the tag consistently without knowing $K_1$ or $K_2$.

___

## Question 3 — MITM alters $P$ undetected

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



____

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

The receiver decrypts the modified ciphertext $C'$ using the same keystream $G$:
#### Step A: Decryption
$$P_{received} \parallel MAC_{received} = C' \oplus G_{K2}(IV, P)$$
Substituting $C'$:
$$= [C \oplus (\Delta \parallel M_{K1}(\Delta))] \oplus G_{K2}(IV, P)$$
Substituting the original $C$:
$$= [(G_{K2} \oplus (P \parallel M_{K1}(P))) \oplus (\Delta \parallel M_{K1}(\Delta))] \oplus G_{K2}$$
The $G_{K2}$ terms cancel out:
$$= (P \parallel M_{K1}(P)) \oplus (\Delta \parallel M_{K1}(\Delta))$$
$$= (P \oplus \Delta) \parallel (M_{K1}(P) \oplus M_{K1}(\Delta))$$

#### Integrity Check
The receiver now computes the MAC of the decrypted message $(P \oplus \Delta)$:
$$M_{K1}(P \oplus \Delta)$$
Because $M$ is linear, this equals:
$$M_{K1}(P) \oplus M_{K1}(\Delta)$$
### **Conclusion:**
The computed MAC matches the received MAC exactly. The receiver accepts the altered message $P \oplus \Delta$ as authentic and remains unaware of the modification because stream ciphers are malleable and the integrity mechanism is linear. Therefore  a malicious MITM actor an apply a chosen $\Delta$ to $P$ and adjust the transmitted tag consistently, causing the receiver to accept the modified message without detecting tampering. 

