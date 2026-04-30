---
aliases: ab03e610-e64f-40c3-a507-c17fab5c834d
---
## Digital Communication Fundamentals
- Email and digital communications flow through multiple components (switches, routers, ISPs)
- All transmission channels should be considered public and vulnerable
- Previously used single ISP model but still had security concerns

## Security Requirements
#### Cryptographic Primitives
- **Confidentiality**: Ensuring data is only readable by intended receivers
- **Authentication**: Confirming identities of communicating parties
- **Integrity**: Protecting data from unauthorized modifications 
#### Services related
- Non-repudiation: Prevent denial of message receipt
- Availability: Ensure service accessibility

## Cryptographic Concepts
- Messages (M) represented as binary strings/integers
- Plain text: Unencrypted message
- Cipher text (C): Encrypted message
- Encryption requires message and key inputs
- Mathematical operations used for encryption/decryption

## Types of Cryptography

### Symmetric Key
- Same key for encryption/decryption
- Handles ~95% of internet encryption
- Requires prior secure key exchange
- Example: Caesar Cipher (historically important but insecure)
- Used for ongoing data transmission

### Asymmetric Key
- Different keys for encryption/decryption
- Enables communication without prior contact
- Primary uses:
  - Establishing secure channels
  - Authentication
  - Key exchange for symmetric encryption
- Introduced by Diffie-Hellman
- Generally most costly than symmetric therefor only used to initially establish a secure connection
#### Example
- Two Kings. King A and King B
- King A send a chest with his lock to King B. When King B receives the chest he adds his own lock
- King B sends chest Back to King A
- King A then removes his lock and send it back to King B
- King B then uses his key to open his lock and receive an additional key to king's A lock.
## Mathematical Foundations
- Prime numbers fundamental to cryptography
- Used especially in asymmetric systems
- Abundant supply of large primes available
- Divisibility concepts important for understanding
- 128-bit security requires ~38-digit numbers

## Modern Implementation
- Hybrid approach common:
  - Asymmetric for initial connection/key exchange
  - Symmetric for ongoing communication
- Digital channels require robust security
- All communication treated as potentially public
- Smart cards and digital systems use prime numbers

This maintains all key information while eliminating redundancies and organizing the content more clearly.
### Divisibility
- This means a divides b where b modulus a = 0$$a \mid b$$
- This means a doesn't divide b where b mod a =/= 0 $$a \nmid b$$
