---
aliases: ec2b7208-e201-4377-8461-6a9ec1296d94
modified: 2026-02-09 20:57:51
---
## **IP Addresses are 32 bits**

- An IPv4 address looks like this: **192.168.1.1**
- It’s actually 32 **binary bits**, divided into **4 octets** (groups), each octet is 8 bits:
    - Example: 192 → 11000000
    - 168 → 10101000
    - 1 → 00000001
    - 1 → 00000001

- So yes, **every octet is 8 bits**, and 4 octets × 8 bits = 32 bits total.

## **Network bits vs Host bits**

Your 32-bit IP address is split into two parts:
- **Network bits**: These bits identify the network your device belongs to.
- **Host bits**: These bits identify your specific device (host) within that network.

The split depends on the **subnet mask**.

## Subnet Mask
- A subnet mask is also 32 bits. It looks like:
    - 255.255.255.0 (for example) or in bits:
    - 11111111.11111111.11111111.00000000
	- The **1s** represent the network bits.
- The **0s** represent the host bits.