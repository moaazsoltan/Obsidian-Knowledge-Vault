---
tags:
aliases: 88b6b91a-1c54-4790-a2e0-031bdb73fc70
created: 2025-11-23 23:26:01
modified: 2025-11-25 01:18:54
visit-later: true
parent:
updated: 2025-11-25T01:18
---
# Symmetric Crypto Algorithms Comparison

This is a general Comparison of Symmetric Functions,

| Type              | Main goal                           | Inputs (core) | Outputs  | Key properties                                          |
| ----------------- | ----------------------------------- | ------------- | -------- | ------------------------------------------------------- |
| **Block cipher**  | Confidentiality (per block)         | (K, P)        | (C)      | PRP, invertible, used in modes (CBC, CTR, GCM, …)       |
| **Stream cipher** | Confidentiality (streaming)         | (K, N, P_i)   | (C_i)    | Pseudorandom keystream, no reuse, low error propagation |
| **MAC**           | Integrity + authenticity            | (K, M)        | Tag (T)  | Unforgeability, fixed-length tag                        |
| **AE**            | Conf. + integrity + authenticity    | (K, N, M)     | ((C, T)) | Single primitive for enc + MAC, rejects on tampering    |
| **AEAD**          | AE + authenticated headers/metadata | (K, N, A, M)  | ((C, T)) | Authenticates both (A) and (C), encrypts only (M)       |
| Hash Functions    | Integritch                          | (M)           | H        | Fixed length hash to compare for integrity              |
