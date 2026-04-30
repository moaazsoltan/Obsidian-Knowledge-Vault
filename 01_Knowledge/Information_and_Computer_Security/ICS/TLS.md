---
tags:
aliases:
created: 2026-01-10 22:08:07
modified: 2026-01-10 22:08:07
visit-later: true
parent:
uid:
---
## TLS (Transport Layer Security) — quick clean summary

- **Where it sits:** between the **Application** and **Transport** layers.
- **What it gives apps (e.g., HTTPS):**
  - **Confidentiality** (encryption)
  - **Integrity + authenticity** (authenticated encryption / MACs)
  - **Peer authentication** (usually server, optionally client)
- **Deployment:** often handled inside apps/libraries (e.g., browsers, servers). No special OS feature needed.

---

## TLS has two main parts

### 1) Handshake (sets things up)
Goal: **agree on parameters + establish shared secrets + authenticate**
- **Negotiation:** pick TLS version + cipher suite + supported algorithms.
- **Key exchange:** typically **(EC)DHE** (ephemeral Diffie–Hellman) → creates a shared secret used to derive **symmetric keys**.
  - *Note:* (EC)DHE is **key agreement**, not “symmetric encryption” itself.
- **Authentication:**
  - Usually **server certificate + digital signature**
  - Client certificate is **optional** and **rare** on the public web.
- **Confirmation:** both sides send a **Finished** message (a MAC over the handshake transcript) to prove they derived the same keys and to detect tampering.

### 2) Record Layer (protects data)
After the handshake:
- Encrypts + authenticates application data using the agreed keys (e.g., **AES-GCM** or **ChaCha20-Poly1305**).
- Sends **Application Data** securely until the connection closes (often with a **close_notify** alert).

---

## TLS key exchange options (high level)
Purpose: establish secrets used to derive session keys.

1. **(EC)DHE** (ephemeral Diffie–Hellman)
   - ✅ **Forward secrecy**
2. **PSK** (pre-shared key / resumption)
   - ✅ faster / fewer round trips
   - ❌ forward secrecy only if combined with (EC)DHE
3. **(EC)DHE + PSK**
   - ✅ **Forward secrecy** + uses PSK for efficiency / resumption

Authentication can be done via:
- **Certificates + signatures** (RSA/ECDSA/EdDSA depending on suite)
- **PSK** (identity based on the shared secret)

---

## TLS 1.3 handshake (simplified flow)
1) **ClientHello (plaintext)**
- offers: supported versions, cipher suites, extensions
- includes: **key_share (for (EC)DHE)** and/or **PSK identities**

2) **ServerHello (plaintext)**
- selects: version + cipher suite
- replies with: **server key_share** and/or **selected PSK**
→ from here, handshake keys are derived and the rest is encrypted

3) **Authentication + confirmation (encrypted)**
- Server: **Certificate + CertificateVerify (signature)** (if using cert auth)
- Server: **Finished**
- Client: (optional client Certificate + signature if requested)
- Client: **Finished**

4) **TLS channel established**
- **Application Data** flows using authenticated encryption
- Connection ends with alerts (often **close_notify**)
