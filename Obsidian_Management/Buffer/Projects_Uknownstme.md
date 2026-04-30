---
tags:
aliases:
created: 2026-01-13 04:07:28
modified:
visit-later: true
parent:
uid:
---
```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    A->>B: 1. Hello (Handshake Request)
    B-->>A: 2. Here is my Public Key
    A->>B: 3. Here is my Public Key
    Note over A,B: Both now calculate Shared Secret
    A->>B: 4. {Encrypted Message}
```

```mermaid
classDiagram
    class IConnection {
        <<interface>>
        +Connect(ip)
        +Send(data)
    }
    class TcpConnection {
        +Connect(ip)
        +Send(data)
    }
    class EncryptionService {
        +Encrypt(data)
        +Decrypt(data)
    }
    
    IConnection <|-- TcpConnection : implements
    TcpConnection --> EncryptionService : uses
```
