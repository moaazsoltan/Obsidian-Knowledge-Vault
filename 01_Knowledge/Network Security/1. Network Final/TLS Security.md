---
tags:
aliases:
created: 2026-01-11 18:08:32
modified: 2026-01-13 04:03:05
visit-later: true
parent:
uid:
---
## TLS (Transport Layer Security) & HTTPS

> TLS is a protocol suite

- Works between the Application and Transport Layers.
    
- Provides security for applications (e.g., HTTPS).
    
- Often integrated into applications (e.g., web browsers); requires no special OS installation.
    
- **Where it sits:** between the **Application** and **Transport** layers.
    
- **What it gives apps (e.g., HTTPS):**
    
    - **Confidentiality** (encryption)
    - **Integrity + authenticity** (authenticated encryption / MACs)
    - **Peer authentication** (usually server, optionally client)
- **Deployment:** often handled inside apps/libraries (e.g., browsers, servers). No special OS feature needed.
    
- & Handshake Layer
    

1. **Protocol negotiation (plaintext): ClientHello**
    - Client offers: protocol versions, algorithms list, client nonce, **client key-share and/or PSK label**
2. **Server selects parameters (plaintext): ServerHello**
    - Server sends: server nonce, **server key-share and/or selected PSK label**
    - Server selects: **connection options** (chosen version / algorithms)
        - Key Exchange ECDHE (symmetric), PSK or Both
        - Server Parameters (TLS version, cipher suite etc)
3. **Authentication + confirmation (encrypted): ClientAgain**
    - Server: certificate + signature (authenticates itself) > RSA, PSK or EC alternatives
    - Server: finished MAC with K
    - Client: (certificate + signature if requested) : Optional and rarely used.
    - Client: finished MAC with K

- $ Record Layer

## TLS vulnreabilities 
- Mlaiciou brwoser
- Corporation
	- Company eaves drop local communication
	- Analyse incoming data
	- Info leak outside the company
	- TLS  prevents that since they can't do any analyses at encrpyted data
	- go thru company proxy
	- my computer trusts the comapny CA
	- CA can perform Mitm attack 