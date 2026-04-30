---
tags:
aliases: dc776f39-55fa-4115-9d7d-8a679342ccac
created: 2025-11-20 18:03:37
modified: 2025-11-20 18:03:37
visit-later: true
parent:
---
# `= this.file.name`

In cryptography, **OTP usually means One-Time Pad** (a theoretically _perfectly secure_ cipher).

**Idea:**

- You have a **plaintext** message and a **key** that is:
    
    - truly random
        
    - at least as long as the message
        
    - used only once
        
- You convert plaintext and key to bits.
    
- You encrypt by doing **XOR** (⊕) of each plaintext bit with the corresponding key bit:  
    [  
    C = P \oplus K  
    ]
    
- To decrypt, you XOR the ciphertext with the same key:  
    [  
    P = C \oplus K  
    ]
    

**Why it’s special:**

- If the key is truly random, as long as the message, and never reused, the ciphertext gives **zero information** about the plaintext in theory → **perfect secrecy**.
    

**Main problems (why it’s not widely used in practice):**

- You must **share a huge random key** securely in advance.
    
- You must **never reuse** a key (reusing it breaks security badly).
    
- Managing and distributing such keys is very impractical for most real systems.
    

If you like, next we can walk through a tiny numeric example to see the XOR in action.