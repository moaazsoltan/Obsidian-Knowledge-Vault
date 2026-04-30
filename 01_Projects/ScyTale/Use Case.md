---
tags:
aliases:
created: 2026-01-14 02:23:50
modified: 2026-01-14 02:30:00
visit-later: true
parent:
uid:
---
```mermaid
stateDiagram-v2
    [*] --> Disconnected

    Disconnected --> Connecting : ConnectAsync() called
    Connecting --> Handshaking : TCP Socket Connected
    Connecting --> Disconnected : Connection Failed

    state Handshaking {
        [*] --> SendingPublicKey
        SendingPublicKey --> WaitingForPublicKey
        WaitingForPublicKey --> DerivingSecret
    }

    Handshaking --> Secure : Secret Derived Successfully
    Handshaking --> Disconnected : Handshake Failed / Bad Key

    Secure --> Disconnected : Socket Closed / Error
```


That is a textbook "System Design" move. You can't design the internal states (the _How_) until you define the behaviors (the _What_).

In a P2P End-to-End Encrypted system, Use Cases are slightly more complex because every "User Action" usually triggers a hidden "System Action" (like the handshake).

Here are the Core Use Cases for **Project Scytale (MVP)**.

### 1. The Actors

- **User (You):** The person typing commands.
- **Peer (The Remote Entity):** The instance of Scytale running on the other machine.
- **Network:** The unreliable transport layer (The Internet).

### 2. High-Level Use Case Diagram

Since you are whiteboarding, draw a box representing your "System Boundaries." The User stands outside the box.

Here is the Mermaid code for your Obsidian notes:

Code snippet

```
useCaseDiagram
    actor User
    actor Peer as "Remote Peer"
    
    package Scytale_System {
        useCase "Start Hosting (Listen)" as UC1
        useCase "Connect to Peer" as UC2
        useCase "Exchange Keys (Handshake)" as UC3
        useCase "Send Message" as UC4
        useCase "Receive Message" as UC5
        useCase "Disconnect" as UC6
    }

    User --> UC1
    User --> UC2
    User --> UC4
    User --> UC6

    UC2 ..> UC3 : <<include>>
    UC4 --> Peer
    Peer --> UC5
```

### 3. Detailed Use Cases (The "Functional Requirements")

We need to define exactly what happens in each scenario. This tells us what methods our `ConnectionManager` needs.

#### Use Case 1: Start Hosting (The Server Role)

- **Trigger:** User types `/host <port>`
- **System Action:**
    1. Opens a TCP Listener on the specified port.
    2. Waits for incoming connections
- **Design Implication:** `ConnectionManager` needs a `StartHostingAsync(int port)` method.

#### Use Case 2: Connect to Peer (The Client Role)
- **Trigger:** User types `/connect <ip> <port>`
- **System Action:**
    
    1. Attempts TCP connection.
    2. **IF** successful $\rightarrow$ Immediately triggers **Use Case 3 (Handshake)**.
    3. **IF** failed $\rightarrow$ Retries or informs user.
- **Design Implication:** `ConnectionManager` needs `ConnectToPeerAsync(string ip, int port)`.
    

#### Use Case 3: The Secure Handshake (Automatic)

- **Trigger:** TCP Connection Established.
    
- **System Action (The Protocol):**
    
    1. **Local:** Generate ephemeral keys (Public/Private).

    2. **Send:** Transmit Public Key to Peer.
    
    3. **Wait:** Receive Peer's Public Key.
        
    4. **Compute:** Derive Shared Secret.
        
    5. **Verify:** (Optional for MVP) Send a "Challenge" to prove keys match.
        
- **Design Implication:** This is where your **State Machine** lives. You can't allow users to chat until this finishes.
    

#### Use Case 4: Send Message

- **Trigger:** User types text and hits Enter.
    
- **System Action:**
    
    1. Check if connection is `Secure`.
        
    2. Encrypt text with Shared Secret.
        
    3. Wrap in Packet (Header + Length).
        
    4. Send bytes.
        
- **Design Implication:** `IConnection` needs `SendAsync(string plaintext)`.
    

### 4. Edge Cases (The "Unhappy" Paths)

Good design anticipates failure.

- **Peer Disconnects:** If the socket closes, the `ConnectionManager` must remove that peer from the active list and notify the UI.
    
- **Handshake Fails:** If the keys don't match or the packet is malformed, the connection must be **terminated immediately** for security.
    

### How this informs your Design

Looking at these Use Cases, we can now confidently verify our previous decisions:

1. **Facade:** The **User** interacts with `Start Hosting` and `Connect`. The `ConnectionManager` (Facade) is the perfect place for these methods.
    
2. **State Machine:** Use Case 3 (Handshake) proves we need a `Handshaking` state. If the user tries to **Send Message** (UC4) while the system is in **Handshake** (UC3), the system must block it.
    

Next Step:

Now that we know what the system does, are you ready to map out the State Machine for that critical "Handshake" phase? That is the most complex part of the logic.