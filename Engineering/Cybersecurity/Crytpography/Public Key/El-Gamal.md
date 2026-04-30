---
tags:
aliases: d3237e72-b856-47f1-82fb-6e21435e8ac3
created: 2025-11-21 15:13:36
modified: 2026-01-16 11:43:01
visit-later: true
parent:
updated: 2025-11-25T01:18
---
## ElGamal Theoretical Outline

### 1. Key Generation

1. Pick a large **prime**:  
   $p$

2. Pick a **generator** of the multiplicative group modulo $p$:  
   $g \in \{1, \dots, p-1\}$  
   → $g$ generates a large cyclic group in $(\mathbb{Z}_p^{*} , \cdot)$.

3. Pick a random **secret exponent**:  
   $x \in \{1, \dots, p-2\}$

4. Compute the public group element:  
   $y = g^x \bmod p$

**Public key:** $(p, g, y)$  
**Private key:** $x$

Security is based on the hardness of the **discrete logarithm problem**:  
Given $g$ and $y = g^x \bmod p$, it is computationally hard to recover $x$.

---

### 2. Encryption / Decryption

Assume the message $m$ is an element of the group $\{1, \dots, p-1\}$ (in practice, the plaintext is encoded into this group).

- **Encrypt (using receiver’s public key $(p, g, y)$):**
  1. Pick fresh random **ephemeral** $k \in \{1, \dots, p-2\}$
  2. Compute:
     - $c_1 = g^k \bmod p$
     - $c_2 = m \cdot y^k \bmod p$
  3. **Ciphertext:** $(c_1, c_2)$

- **Decrypt (using private key $x$):**
  1. Recompute the shared secret:
     - $s = c_1^x \bmod p = (g^k)^x = g^{kx} \bmod p$
  2. Compute the modular inverse $s^{-1} \bmod p$
  3. Recover the message:
     - $m = c_2 \cdot s^{-1} \bmod p$

Because

$$
c_2 \cdot s^{-1}
= (m \cdot y^k) \cdot (g^{kx})^{-1}
= m \cdot (g^{x})^k \cdot (g^{kx})^{-1}
= m \bmod p,
$$


only someone who knows $x$ (and thus can compute $s = c_1^x$) can decrypt.

---
### 3. Digital Signatures

As with RSA, in practice you sign a **hash** of the message:  
Let $h = H(m)$, where $H$ is a cryptographic hash function.

- **Sign (using private key $x$):**
  1. Choose random $k$ such that  
     $1 \le k \le p - 2$ and $\gcd(k, p - 1) = 1$
  2. Compute:
     - $r = g^k \bmod p$
  3. Compute the modular inverse of $k$ modulo $p - 1$:  
     $k^{-1} \bmod (p - 1)$
  4. Compute:
     \[
     s = k^{-1} \cdot (h - x r) \bmod (p - 1)
     \]
  5. **Signature:** $(r, s)$

- **Verify (using public key $(p, g, y)$):**
  1. Recompute $h = H(m)$
  2. Compute:
     - $v_1 = y^r \cdot r^s \bmod p$
     - $v_2 = g^h \bmod p$
  3. Accept the signature if:
     \[
     v_1 \equiv v_2 \pmod p
     \]

The verification equation essentially checks that $(r, s)$ satisfies the relation derived from

$$
s \equiv k^{-1}(h - x r) \pmod{(p - 1)},
$$

which only someone knowing the secret key $x$ (and using a fresh valid $k$) can produce.
