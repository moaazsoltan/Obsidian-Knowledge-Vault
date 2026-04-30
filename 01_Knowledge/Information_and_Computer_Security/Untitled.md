---
tags:
aliases:
created: 2025-11-25 00:28:43
modified: 2025-11-26 07:38:01
visit-later: true
parent:
UID:
---
# `= this.file.name`

Comprehensive Notes: Cryptographic Protocols and Key Establishment

Main Takeaway

This document provides a comprehensive overview of various cryptographic protocols, focusing on key exchange mechanisms like Diffie-Hellman and RSA, their underlying mathematical problems (discrete logarithm and factorization), and vulnerabilities like man-in-the-middle and offline attacks. It delves into advanced concepts such as forward secrecy, authenticated key exchange, and password-authenticated key exchange (EKE), highlighting the importance of robust protocol design for secure communication even with weak secrets.

​

1. Diffie-Hellman Key Exchange (DHKE)

• Invented: 1976

• Purpose: Provides a means for key exchange.

• Underlying Problem: Depends on the difficulty of the Discrete Logarithm Problem (DLP).

• Given x = g^y mod p, it is difficult to find y when x, g, and p are known.

• p is a single large prime number.

• Mechanism:

• Alice and Bob agree on public p and g.

• Alice generates private a, computes g^a mod p (public).

• Bob generates private b, computes g^b mod p (public).

• They exchange public values.

• Alice computes (g^b)^a mod p.

• Bob computes (g^a)^b mod p.

• Both arrive at the same shared secret key K = g^(ab) mod p.

• Properties:

• Forward Secrecy: If long-term secrets are compromised, past session keys remain secure.

• Vulnerability: Prone to Man-in-the-Middle (MitM) Attack if not authenticated.

2. RSA Cryptosystem

• Invented: 3 years after DHKE (1979).

• Underlying Problem: Depends on the difficulty of the Factoring Problem.

• Given a large composite number n, it is difficult to find its prime factors p and q (where n = pq*).

• Example: Factoring a 1024-bit number.

• Relationship with DLP: If factorization problem is solved, DLP can also be solved.

• Quantum computers with Shor's algorithm could solve both.

• Use in TLS 1.3: Less critical, sometimes used for recipients, not key exchange.

3. Cryptographic Problem Comparison

• Discrete Logarithm Problem (DLP): Based on finding exponent y in x = g^y mod p. p is a single prime.

• Factoring Problem: Based on finding prime factors p, q for n = pq*. n is a product of two primes.

• Interrelation: Solving one can often lead to solving the other.

4. ElGamal Encryption

• Developed: After 1985.

• Basis: Built upon the Discrete Logarithm Problem.

• Usage: Used for both encryption and digital signatures.

5. Man-in-the-Middle (MitM) Attack on Key Exchange

• Description: An attacker (Charlie/Trudy) intercepts and relays messages between two parties (Alice and Bob), making them believe they are communicating directly.

• Charlie can establish separate shared keys with Alice and Bob, then decrypt and re-encrypt all traffic.

• Weaknesses of Basic DHKE: Does not inherently provide authentication, making it vulnerable to MitM.

• Solution: Authentication.

• STS Protocol (Station-to-Station): An authenticated key exchange protocol designed to resist MitM.

• Involves signing the exchanged public keys (e.g., g^a, g^b) using certificates.

• Alice and Bob use digital signatures (e.g., S_A(g^a, g^b), S_B(g^a, g^b)) and certificates (cert_A, cert_B) to verify the other party's identity.

• A trusted third party (Certificate Authority) issues certificates, binding public keys to identities.

• Replay Attack: Attacker records a session and replays messages later.

• Defense: Use time-variant parameters (timestamps, random nonces, sequence numbers).

• Distance Bounding Protocols: Counteract relay attacks.

• Reflection Attack: Attacker reflects a challenge back to the originator.

6. Key Management Concepts

• Key Agreement: Both parties contribute to the shared secret. (e.g., Diffie-Hellman)

• Key Transport: One party generates the secret and securely sends it to the other. (e.g., RSA encryption of a symmetric key)

• Long-term Keys: Used for identity and authentication.

• Session (Data) Keys / Ephemeral Keys: Unique keys generated for each session, used for data encryption, destroyed after session.

• Forward Secrecy: Protects past session keys even if long-term keys are compromised.

• Key-use Confirmation: A final step to ensure both parties have derived the same secret key and are ready to use it for communication.

• Implicit vs. Explicit Authentication:

• Implicit: Key establishment is authenticated, implying participant presence.

• Explicit: Includes key confirmation, verifying active participation and shared key.

• Liveness: Ensures the other party is present in real-time. Important for anti-replay attacks.

7. Password-Authenticated Key Exchange (PAKE) / Encrypted Key Exchange (EKE)

• Purpose: To establish a strong session key using a weak secret (password), while protecting against offline attacks.

• Weaknesses of Passwords:

• Short length, prone to dictionary or brute-force attacks.

• Easily guessed or cracked if an attacker obtains hashes.

• Offline Attack: Attacker captures communication and attempts to guess the password by comparing hashes offline.

• Challenge-Response: Bob sends challenge rA to Alice. Alice sends H(rA, W) to Bob. Vulnerable to offline attacks if H(rA, W) is static or predictable.

• EKE General Approach:

• Alice and Bob share a weak secret W.

• They use W to encrypt parts of a strong key exchange protocol (e.g., Diffie-Hellman parameters).

• Goal: Prevent an attacker from testing password guesses offline. The attacker should not be able to differentiate a correct decryption from a random bitstring, even if they intercept all messages.

• Insecure Solution Example: Alice sends {K}W (strong key K encrypted with weak W). Bob decrypts K with W and sends {Timestamp}K.

• Vulnerability: Attacker intercepts {K}W. If K contains identifiable information (like a timestamp), the attacker can guess W, decrypt {K}W, check if the decrypted content is a valid K (by verifying the timestamp), and confirm if their guess for W was correct.

• DH-EKE (Diffie-Hellman EKE):

• Alice computes g^a and encrypts it with W as {g^a}W.

• Bob computes g^b and encrypts it with W as {g^b}W.

• Exchanged encrypted values are used to derive the session key.

• Resistance to Offline Attacks: An attacker trying to guess W will decrypt {g^a}W to g^a'. This g^a' (an invalid public key) will appear as a random bitstring, making it impossible to confirm the correct W without additional information.

• Partitioning Attack: A specific attack against some EKE variants (e.g., using RSA within EKE).

• If the structure of a valid encryption key is known (e.g., for RSA, keys must be relatively prime to modulus), an attacker can distinguish valid decrypted keys from invalid ones.

• This allows partitioning the password space and effectively conducting an offline attack.

• Solution for DH-EKE: g^x mod p can take any value between 1 and p-1, making it harder to discern valid vs. invalid decrypted public keys.

• Strong Password Protocols (Misnomer): Protocols that are strong even when a weak password is used.

• Secure Password Sharing for Registration: Typically uses a secure tunnel like TLS/SSL during the initial registration phase to share the weak secret W between client and server.

• Advanced PAKE: Protocols where the server doesn't even store W directly, but only a hash (H(W)), still allowing secure key exchange.

8. Operating System Security (Chapter 5)

• Textbook: "Operating Systems: Three Easy Pieces"

• Key Concepts:

• CPU Virtualization

• Memory Virtualization

• Persistence (File systems and related security)

• Relevance: Understanding OS fundamentals is crucial for topics like:

• Access Control: How permissions are implemented.

• File System Security: Directory permissions, linking (hard links, soft links).

• Software Security: Buffer overflow attacks (Chapter 6).

• Reference Monitor: An abstract but important security concept for access control.

• User vs. OS Designer Perspective: Users primarily interact with files and file system security, while OS designers focus on deeper memory protection issues.

9. Programming Languages for Cryptography

• Recommended Languages: C, C++, Rust, Go.

• Reason: Speed, direct hardware interaction, and established cryptographic libraries.

• Python: Generally not fast enough for core cryptographic implementations.