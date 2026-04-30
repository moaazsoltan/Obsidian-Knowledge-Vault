---
aliases: 15cbe195-5eac-4313-a1e1-a649ae48e4b3
modified: 2026-02-04 17:25:16
---
## Public and Private Keys
Public and private keys can be used to **lock** and are **unlocked** by each other
Public Key: $K_a^+$   -> Open to everyone
Private Key: $K_a^-$ -> Secret to Alice

> Something encrypted by a private key can only be decrypted by a public key, and something encrypted by a public key can only be decrypted by a private key. This **Also handles user authentication!**

![[Obsidian_Management/attachments/Pasted image 20241103150246.png| 650]]
### Cryptographic Methods

1. **Symmetric Key Cryptography**
   - Uses same key for encryption/decryption
   - Requires secure key establishment
   
2. **Asymmetric Key Cryptography**
   - Uses public/private key pairs
   - Public key available to all, private key kept secret
   - Used for key establishment and authentication
### Key Establishment Process
1. Sender encrypts with receiver's public key
2. Receiver decrypts with private key
3. Additional authentication possible by sender using private key

## Cryptography and Security Concepts

![[Obsidian_Management/Archived/University Classes/Cryptography/Foundations#Cryptographic Primitives]]


---
## Key Spaces
- Key space is the possible number of keys that would decrypt a ciphered message.
- The key space of a caeser cipher is 25 $\#S_k = 25$

## Key Spaces based on bits
- 128 bits allow us 39 digits
- 256 bits allow us 78 digits
- 512 bits allow us 155 digits

![[Obsidian_Management/Archived/University Classes/Cryptography/Finding the biggest number of digits possible based on bits]]

To Simplify calculations on a calculator just do $128*log_{10}(2)+1$

---
### Caesar Cipher
- **Caesar Cipher**: Basic substitution with 25 possible keys
- **Modified XOR Cipher**: 
  - break m (binary string message) into K units then off set by K (caesar cipher but with bits)
  - Uses 128-bit blocks
  - Much larger key Space $2^{128} - 2$
  - More resistant to brute force

### Prime Numbers in Cryptography
- Fundamental to many cryptographic schemes
- Key sizes range from 256 to 2048 bits
- 512-bit primes have approximately 155 decimal digits
- Distribution calculated using Prime Number Theorem: π(X) ≈ X/ln(X)

## Mathematical Foundations

### Key Theorems
1. **Divisibility Properties**
   - If d divides a and b, it divides their linear combinations [^2]
   - Every integer has a prime divisor

2. **Prime Number Theorems**
   - Infinite number of primes (Euclid's proof) [^1]
   - Distribution formulas for counting primes

### Proofs and Methods
- Direct proofs
- Proof by contradiction
- Mathematical induction
- Linear combinations

## Security Considerations
- Large key spaces crucial for preventing attacks
- Hardware capabilities influence algorithm design
- Balance needed between security and practicality

This summary consolidates the key concepts while eliminating redundancies from the original text, maintaining the essential information about cryptography, mathematics, and security principles.
[^1]: tomato 
[^2]: This is the second footnote text. [Prime Number Theorem]


