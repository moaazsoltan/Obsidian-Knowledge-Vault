```mermaid
sequenceDiagram
    autonumber
    participant S as Sender
    participant A as Attacker (MITM)
    participant R as Receiver

    Note over S,R: Shared Keys: K1, K2. Attacker knows neither.

    rect rgb(240, 248, 255)
    Note over S: 1. Compute T = M(P)
    Note over S: 2. Encrypt: C = (P || T) XOR G
    S->>A: Send Ciphertext (C)
    end

    rect rgb(255, 240, 240)
    Note over A: 3. Intercepts C
    Note over A: 4. Create Mask: F = (delta || M(delta))
    Note over A: 5. Forgery: C' = C XOR F
    A->>R: Send Altered Ciphertext (C')
    end

    rect rgb(245, 255, 245)
    Note over R: 6. Decrypt: C' XOR G
    Note over R: Result: (P XOR delta) || (T XOR M(delta))
    Note over R: 7. Integrity Check:
    Note over R: M(P XOR delta) == T XOR M(delta)
    R-->>R: MATCH: Message Accepted
    end
```
