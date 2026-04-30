---
aliases: e011dffe-df3f-48df-b721-da57d6291e24
modified: 2026-02-04 17:00:36
---
![[01_Knowledge/Cybersecurity/attachments/Pasted image 20250504223513.png|1000]]## Protocol Attacks

- Also known as **state-exhaustion attacks**  
- Utilize weaknesses in **Layer 3** and **Layer 4** of the protocol stack to render the target inaccessible  
- Over-consume server resources and/or the resources of network equipment like firewalls and load balancers  
- Exploit the **TCP handshake** — the sequence of communications by which two computers initiate a network connection  
  - The attacker sends a large number of **TCP “Initial Connection Request” SYN packets** with spoofed source IP addresses  
  - The target responds and waits for the final step in the handshake, which never occurs  
  - This exhausts the target’s resources

