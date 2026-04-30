---
tags:
aliases: 0c634987-ae0d-40c8-b5c0-91f6703d03a3
created: 2025-11-21 15:06:22
modified: 2026-02-09 14:21:13
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# Diffie–Hellman
- Based on the Discrete Logarithm Problem where if g, p and $g^a$  are public it is computationally infeasible to compute a.
> **Security note:** Bare DH is unauthenticated ⇒ vulnerable to [[Obsidian_Management/Buffer/MITM]]; add authentication (signature).

![[Obsidian_Management/attachments/Pasted image 20251122002909.png|500]]

## Classic (Finite-Field) DH Setup
- Public parameters: large prime $p$, generator $g$ of a large subgroup of $\mathbb{Z}_p$.
- Alice picks a random generated secret $a$, sends $A = g^a \bmod p$.
-  Bob picks secret $b$, sends $B = g^b \bmod p$.
- **Shared secret:** $S = g^{ab} \bmod p = A^b \bmod p = B^a \bmod p$.
- Derive key: $K = \mathrm{KDF}(S \,\|\, \text{context})$.

> **Security note:** Bare DH is unauthenticated ⇒ vulnerable to MITM; add authentication.

---
## 4) Ephemeral vs Static Keys
- **Static DH (long-term):** reuse key pair (identity); **no forward secrecy** if used alone.
- **Ephemeral DH (DHE/ECDHE):** fresh per session ⇒ **forward secrecy**.
- **Authenticated Ephemeral:** ephemeral DH + signatures/PSK or mixed static keys (e.g., TLS, Noise/Signal).


---

## Security Notes
- **MITM risk (bare DH):** must authenticate exchange.
- **Forward secrecy:** requires **ephemeral** secrets.

---

## Common Pitfalls/Attacks
- No auth ⇒ MITM.
- Small-subgroup confinement (FFDHE) if subgroup checks are skipped.
- Invalid-curve/point attacks (ECDH) without validation.
- Reusing ephemeral keys (breaks unlinkability/FS).

## Tiny Toy Example (FFDHE, insecure sizes)
- $p=23,\ g=5$; Alice $a=6 \Rightarrow A=5^6 \bmod 23=8$; Bob $b=15 \Rightarrow B=5^{15} \bmod 23=19$.
- Shared $S = 8^{15} \bmod 23 = 19^6 \bmod 23 = 2$.
- Key: $K = \mathrm{KDF}(2 \,\|\, \text{context})$. *(Toy only!)*

---

## 10) Where You’ll See It
- **TLS 1.2/1.3:** ECDHE + signatures; HKDF key schedule (TLS 1.3).
- **Noise/Signal/WireGuard:** mixes of static/ephemeral DH with HKDF.
- **SSH:** (EC)DH for key agreement; server host key authenticates.

---

## 11) Moderm Impelementation
- Use **ECDHE** with $\text{X25519}$, $\mathrm{HKDF\text{-}SHA256}$, and AEAD (AES-GCM/ChaCha20-Poly1305).
- Authenticate via long-term signing cert (TLS) or PSK/static DH (Noise).
- Always bind nonces, roles, and transcript into the KDF context.
