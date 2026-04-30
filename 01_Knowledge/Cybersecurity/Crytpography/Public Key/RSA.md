---
tags:
  - "#crytpography"
  - "#public_key"
aliases: af84ed6c-1f05-4b28-9317-58b10add0c3d
created: 2025-11-21 14:44:28
modified: 2026-01-10 13:53:59
visit-later: true
parent:
updated: 2025-11-25T01:18
---
## RSA Theoretical Outline

### 1. Key Generation
1. Pick two large primes (unique to each side, remains private):  
   $p$ and $q$
2. Compute:  
   $n = p \times q$
   → $n$ is part of both the public and private keys.
3. Compute **Euler’s Totient** (number of elements in the group):  
   $\varphi(n) = (p - 1)(q - 1)$
4. Pick a number $e$ such that:  
   $1 < e < \varphi(n)$  
5. e is generally **65537** (17 for demonstration purposes)
   $\gcd(e, \varphi(n)) = 1$
   → This becomes the **public exponent**.
6. Compute $d$, the modular inverse of $e$:  so *modinv*(e,$\varphi(n)$ )
   $d \times e \equiv 1 \pmod{\varphi(n)}$
   → $d$ is the **private exponent**.
**Public key:** $(e, n)$  
**Private key:** $(d, n)$

---
### 2. Encryption / Decryption
- **Encrypt:**  
  $c = m^e \bmod n$
- **Decrypt:**  
  $m = c^d \bmod n$
Because $d$ was chosen as the modular inverse of $e$,  
$m^{ed} \bmod n = m$

---
### 3. Digital Signatures
- **Sign:**  
  $s = m^d \bmod n$
- **Verify:**  
  $m = s^e \bmod n$
Same maths, just reversed roles of $e$ and $d$.
___
## RSA — Compact Obsidian Outline

### 1) Key Generation
- Choose large random primes: p, q (similar bit-length, safe generation)
- Compute modulus: n = p·q
- Compute totient: φ(n) = (p−1)(q−1)  *(or λ(n) = lcm(p−1, q−1))*
- Choose public exponent: e with 1 < e < φ(n) and gcd(e, φ(n)) = 1  
  *Common: e = 65537*
- Compute private exponent: d ≡ e⁻¹ mod φ(n)
- (CRT params for speed)  
  dₚ = d mod (p−1), d_q = d mod (q−1), q_inv ≡ q⁻¹ mod p

**Public key:** (e, n)  
**Private key:** (d, n)  *(usually stored with p, q, dₚ, d_q, q_inv)*

---

### 2) Core Operations (textbook RSA — do **not** use raw in practice)
- **Encrypt:** c = m^e mod n  
- **Decrypt:** m = c^d mod n
- **Sign:**   s = h(m)^d mod n    *(hash first)*  
- **Verify:** h(m) ?= s^e mod n

Correctness: ed ≡ 1 mod φ(n) ⇒ m^(ed) ≡ m mod n.

---

### 3) Real-World Use (Padding/Modes)
- **Encryption:** RSAES-OAEP (PKCS#1 v2.2)  
  *Hybrid KEM: RSA encrypts a random symmetric key; bulk data via AES/ChaCha20.*
- **Signatures:** RSASSA-PSS (with hash = SHA-256/384, random salt)
- **Avoid:** textbook RSA, deterministic “raw” signatures, PKCS#1 v1.5 for new designs

---

### 4) Parameter & Security Notes
- **Key sizes:** 2048-bit (baseline), 3072/4096-bit (longer-term)
- **Primes:** generated with strong RNG; never reuse primes; validate n length
- **Side-channels:** use blinding, constant-time ops, CRT with checks
- **Hashing:** sign hashes (e.g., SHA-256), not raw messages
- **Message size:** OAEP-encoded input must be < |n|; don’t encrypt large payloads directly
- **Authentication:** RSA signatures provide auth; RSA encryption alone does not

---

### 5) Common Pitfalls/Attacks to Know
- **Bleichenbacher (PKCS#1 v1.5 oracle):** use OAEP; no padding oracles
- **Håstad’s broadcast/low-e attacks:** mitigated by OAEP
- **Common-modulus / reused primes:** catastrophic if keys share factors or n
- **Timing/fault attacks:** enable blinding & CRT consistency checks
- **Deterministic signatures:** use PSS with random salt

---

### 6) Mini “How to Use” (conceptual)
- **Encrypt (hybrid):**  
  1) Generate random symmetric key K  
  2) C₁ = RSA-OAEP_encrypt(pub, K)  
  3) C₂ = AEAD_encrypt(K, plaintext, aad)  
  → Send (C₁, C₂)
- **Sign:**  
  σ = RSASSA-PSS_sign(priv, SHA-256(msg))
- **Verify:**  
  RSASSA-PSS_verify(pub, SHA-256(msg), σ)
