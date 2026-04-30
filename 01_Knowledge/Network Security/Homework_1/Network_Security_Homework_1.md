---
tags:
aliases: d64814ed-7fed-4055-9df2-f7fde7eeb165
created: 2025-11-12 23:54:33
modified: 2026-02-09 14:21:13
visit-later: true
parent:
uid: 88efe49d-5cd7-4e3b-bf29-321e840e4038
updated: 2025-11-25T01:02
---
# Network_Security_Homework_1

## Questions
1.       (20 pts) What are the types of symmetric key cryptographic algorithms? Explain them by describing the input and output parameters, the functionality and the properties.
2.       (20 pts) Compare OTP and stream ciphers in terms of security and usability in practice.
3.       (20 pts) What are the main steps in developing security for a given network architecture?
4.       (20 pts) Show a man-in-the-middle attack by an active attacker in the Diffie-Helman key exchange protocol if no certificates are used.
5.       (10 pts)  Compare RSA encryption and El-Gamal encryption algorithms.
6.       (10 pts) Compare symmetric key and public key cryptographic algorithms.

## Question 1: What are the types of symmetric key cryptographic algorithms? Explain them by describing the input and output parameters, the functionality and the properties.

A symmetric key cryptograph algorithm is an algorithm where both sides of a communication channel are encrypting and decryption correspondence with the same key, hence it being "symmetric".  There are two types of symmetric key cryptographic algorithms. Block ciphers and stream ciphers.

The types of symmetric key algorithms we covered in class are: Block Ciphers, Stream ciphers,  Hash Functions, MAC (Integrity Protection Algorithm), Authenticated Encryption (AE) Algorithm, AE with Authenticated Data (AEAD).

### Block Ciphers
**Input**: Plain text and Key
**Output**:  Cipher text
**Functionality**: Encryption of data in blocks
**Properties**: Generally leaks information when the same key is reused. Also identical blocks will have the same cipher text which once again leaks information. Padding becomes necessary. In some modes an initialization vector is utilised to tackle information leaks. IV is the same size the unit blocks

![[Obsidian_Management/attachments/Pasted image 20251123231926.png|750]]

### Stream Ciphers
**Input**: Plain text, Key and IV
**Output**:  Cipher text
**Functionality**: Encryption of data of arbitrary size No longer block based.  CFB, CTR, OFB modes
**Properties**: There are a variety of stream ciphers some utilise blocks ciphers in stream-like modes that enable stream cipher behaviour. The primary Difference is that a key generator exists which uses the IV, K and nonce as a seed to generate a psuedo-random key stream then XOR the plain text against it to generate the cipher text.

![[Obsidian_Management/attachments/Pasted image 20251123232345.png]]

### MACs
**Input**: message, key
**Output**:tag 
**Functionality**: integrity Protection and Authenticity verification
- Sender and receiver share a **secret key K**.
- Sender computes the MAC tag T over the message and sends (M,T).
- Receiver recomputes the MAC using the same key:
    - If the tag matches → message is authentic and unmodified.
    - If not → reject.
**Properties**: MACs are a tool to verify whether data has been tampered. The message is arbitrary size while the tag is fixed size. It is almost comparable to hash functions in terms of functionality with added authenticity as the K is only shared between intended parties.

![[Obsidian_Management/attachments/Pasted image 20251123232943.png]]

### Authenticated Encryption Algorithms
**Input**: Plain text, Key, Nonce
**Output**: Cipher text, tag
**Functionality**: Confidentiality + integrity + authenticity
- AE scheme can be outlined as follow:
1. Encrypts the plaintext to hide it (like a normal cipher),
2. Authenticates the ciphertext to detect tampering (like a MAC).
**Properties**: **All-or-nothing decryption**
- If verification fails → no plaintext is returned at all.
- Prevents attackers from getting partial information from malformed ciphertexts.

![[Obsidian_Management/attachments/Pasted image 20251123233356.png|750]]
### Authenticated Encryption with Assocaited Data
**Input**: Plain text (P), key, Nonce, Associated Data (not encrypted but authenticated)
**Output**: Cipher text, tag
**Functionality**: Confidentiality + integrity + authenticity
- AEAD scheme can be outlined as follow:
1. Encrypt and Authenticate P
2. Authenticate but not encrypt Associated data (meta data / headers)
**Properties**: Intercity over encrypted text and associated data
Confidentiality for P

![[Obsidian_Management/attachments/Pasted image 20251123233747.png|750]]
## Question 2: Compare OTP and stream ciphers in terms of security and usability in practice.
### OTP
OTP is considered to be  information theoretic perfect secure. However, in practice it isn't ideal because it requires extremely long keys and keys can only be used once. This is because the keys must be the same length as the plain text being encrypted. 

General Application of OTP
Encryption: $C=P \oplus K$
Decryption: $P=C \oplus K$
___
Using the same key for OTP on the other hand can lead to an attacker being able to decrypt cipher text.
$C_1 = P_1 \oplus K_0$
$C_2 = P_2 \oplus K_0$

The attacker can compute:
$C_1\oplus C_2=(P_1 \oplus K) \oplus (P_2 \oplus K_0)=P_1 \oplus P_2$
This in turn does leak information. In conclusion, So long as the keys are unique an attacker cannot decrypt the text. 

### Stream Ciphers
Stream ciphers do utilise the same logic as OTP in essence but they do have the means to mitigate the short comings of OTP.  Unlike OTP, Stream ciphers offer **computational security**, relying on the hardness of distinguishing the keystream from random. Misuse (key/nonce reuse) can break them, but with correct use they are considered more  than OTP, in practice.
Stream ciphers are more efficient and scalable than OTP as they use short keys, can encrypt large data and are easily integrated into modern protocols which is why are are more widely used.

## Question 3: What are the main steps in developing security for a given network architecture?

1. Understand the network and assets
    - Map the architecture, services, data flows, and identify what’s important to protect
2. Set security requirements and policy
    - Decide what “secure enough” means: access rules, acceptable use, authentication, logging, etc.
    - Look at similar network application in a similar problem domain and use their existing models to fortify the one we're designing
3. Threat modeling and risk assessment
    - Figure out who might attack, how they could get in (attack surface / vectors), and which risks matter most.
    - This could be done using check lists, attack trees and threat diagrams 
	    - Attack and threat Diagrams and trees and look at leaf nodes to distinguish potentially edge use cases
    - Consider what kind of security is feasible after risk quantitative and qualitative risk assessment but estimating potential damages that could result from specific security failures
4. Design and implement controls
    - Apply secure design principles: segmentation, firewalls, VPNs, strong authentication/authorization, hardening configs, least privilege principle etc.
    - Security can only be defined by policy. Policy can and should be iteratively developed and refined with the changes reflected in the security implementation.
    - Access and Identity Management
5. Test, monitor, and improve
    - Security design is an iterative process that constantly evolves because Software and tech are constantly evolving and falling behind is a means of introducing vulnerabilities within itself.
    - Do scans/tests, fix issues, monitor logs/alerts, and update the design as the network and threats change.
    - Implement ID and IP systems as needed
    - Pen testing
    - incident review to prevent future repetition of similar incidents

## Question 4: Show a man-in-the-middle attack by an active attacker in the Diffie-Helman key exchange protocol if no certificates are used.
![[Obsidian_Management/attachments/Pasted image 20251123225140.png]]
### Classic DH Setup
- Public parameters: large prime $p$, generator $g$ of a large subgroup of $\mathbb{Z}_p$.
- Alice picks a random generated secret $a$, sends $A = g^a \bmod p$.
-  Bob picks secret $b$, sends $B = g^b \bmod p$.
- **Shared secret:** $S = g^{ab} \bmod p = A^b \bmod p = B^a \bmod p$.

Cecil (assuming she also isn't getting middle manned) essentially establishes 2 separate secure channel; one with Alice and one with Bob. And is hence able to intercept decrypt all their communication
## Question 5: Compare RSA encryption and El-Gamal encryption algorithms.

| **Property**                 | RSA                                                                                         | EL-Gamal                                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Cryptographic Basis          | Based on factorisation being computationally expensive                                      | Based on discrete Logarithm Problem                                                                     |
| Forward security             | Textbook RSA Lacks forward security. Padding variations exist which ensure forward escurity | Has forward built-in forward Secrecy as it naturally implements ephemeral secret keys for each sesison. |
| Time Complexity & Efficiency | Relatively more efficient than EL-Gamal<br>                                                 | Either just as efficient or less efficient than RSA                                                     |
| Application                  | Securely Exchange Session Keys, Digital Signature                                           | Securely Exchange Session Keys, Digital Signature                                                       |

## Question 6: Compare symmetric key and public key cryptographic algorithms.

| Property         | Symmetric Key                                         | Asymmetric key                                                                                                                          |
| ---------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Key              | Same key for **encryption** and **decryption**.       | **Different** keys: a public key for encryption / verification and a private key for decryption / signing.                              |
| Confidentiallity | Anyone with the key can both encrypt and decrypt data | Knowing the public key does _not_ let you derive the private key. (Shor's algorithm being a theoretical Exception)                      |
| Examples         | AES                                                   | RSA, Diffie-Hellman, El-Gamal                                                                                                           |
| Time Complexity  | Generally **much faster** and more efficient          | **Slower** and more computationally expensive                                                                                           |
| Scalability      | Not feasible                                          | More feasible scaling                                                                                                                   |
| Application      | Actual encryption of Data                             | Establishing keys (key exchange), Digital signatures, Encrypting _small_ pieces of data (like a symmetric session key), not large files |
| Security         | Confidentiality                                       | Confidentiality, Authentication and non repudiation                                                                                     |

### Scalability
The core difference between symmetric and public key cryptographic algorithms is scalability. 
If we had a group of n people and wanted to ensure all would have a secure means of communication that would be each person would require 1 unique secret key with each person. Ultimately $\frac{n(n-1)}{2}$
Whereas for public key cryptography we'd only require $2n$. A private and a public key for each person.

### Implementation of Hybrid Cryptography (symmetric and asymmetric)
Symmetric key algorithms by themselves cannot be effectively used over a zero-trust network. This is where asymmetric algorithms come into play. They allow the communication of an symmetric key that is used for a specific session. The long term public and private keys are generally used for
- Exchanging session key
- Digital Signature and authentication algorithms

## Efficiency
The reason we don't exclusively use asymmetric algorithms is because they are considered inefficient on the whole compared to symmetric algorithms when it comes to encryption. Whereas symmetric algorithms are more efficient and versatile and with sessions keys not over exposing public / private keys tend to be more secure on the whole.

