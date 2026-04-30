---
aliases: bb9e81bf-65e5-4cf3-8d82-23ae9107de2c
modified: 2026-02-04 17:00:36
---
# `=this.file.name`
- XXX.XXX.XXX.XXX  (Dotted Decimal format )
- Any one of the numbers between dots
- 0-255
- Binary : 00000000 = 0
- Binary : 11111111 = 255
- 205.112.45.60
- 11001101.01110000.00101101.00111100
- A group of eight binary digits called Octet
- Each IP address belongs to a class of IP
- Depending on the number in the first octet
- The number 127 is not included
- Self reflecting number called a loopback address
- only the first three classes – A, B and C – are used by network administrators

![[01_Knowledge/Cybersecurity/attachments/Pasted image 20250608131427.png]]
## Class A (0–126)

- **Use**: Large networks with many hosts.
    
- **Format**: Network.Host.Host.Host
    
- **Example**: 34.126.35.125
    
- **Capacity**: Supports roughly 16 million hosts per network.
    

## Class B (128–191)

- **Use**: Medium-sized networks (universities, corporations).
    
- **Format**: Network.Network.Host.Host
    
- **Example**: 134.23.45.123
    
- **Capacity**: Approximately 65,000 hosts per network.
    

## Class C (192–223)

- **Use**: Small-sized networks, typically used by smaller organizations.
    
- **Format**: Network.Network.Network.Host
    
- **Example**: 212.11.123.3
    
- **Capacity**: Up to 254 hosts per network.
    

## Class D (224–239)

- **Use**: Multicast groups (used for streaming services, video conferencing).
    
- **Example**: 225.2.3.40
    
- **Note**: Does not host networks; reserved exclusively for multicast transmissions.
    

## Class E (240–255)

- **Use**: Experimental purposes, research, or reserved.
    
- **Example**: 245.192.1.123
    
- **Note**: Not used publicly; reserved for future use or experimental activities.
    

---

**Special Note**:

- The IP address starting with **127** (e.g., 127.0.0.1) is reserved as a loopback address. It’s used internally on a host for network testing and troubleshooting.
    

These classes help manage and allocate IP addresses efficiently, ensuring organized networking, routing, and scalability across diverse networks.