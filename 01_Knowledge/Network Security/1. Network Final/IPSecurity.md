---
tags:
aliases:
created: 2026-01-11 18:08:27
modified: 2026-02-09 14:21:13
visit-later: true
parent:
uid:
---
## Basic

| Level | **Layer**                 | Protocols                       | **Functionality**                                                                                       | **Hardware** |
| ----- | ------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------ |
| 5     | **Application**           | HTTP, HTTPS, SSH                | Provides services directly to user applications.                                                        |              |
|       | <-------------->          | TLS / SSL                       |                                                                                                         |              |
| 4     | **Transport**             | TCP, UDP, QUIC, Ports (App2App) | Leave complexity out of network so transport layer handles it.<br>Realiability,                         | <br>         |
| 3     | **Network**               | IP, ICMP - IPSec                | handles global addressing and routing. Enables machine-to-machine communication. TTL changes per router | Router L3    |
|       | <-------------->          | ARP                             |                                                                                                         |              |
| 2     | **Link (Ethernet, WIFI)** | MAC                             | Local, Medium Acces Control                                                                             | Switch L2    |
| 1     | **physical**              |                                 | transmission of bits (e.g., electrical signals, optical pulses)                                         |              |

## Specification
IETF defines the communication protocls

- Functionality
	- Authentication
	- Confidentiality
	- Integrity
- Main components
	- IKE: IPSec Key Exchange Protocol
	- ESP: Encapsulating Secure Payload
	- AH: Authentication header. IP Packet authentication
	- Doesn't Specify which Crypto algorithm to use
- IP is connection-less but IPSec is connection oriented


## Usage: IPSec Modes

- Transport Mode:
	- Host to Host
	- IPSec is applied to transport layer packet
- Tunnel Mode:
	- Getway applies IPSec to Ip packet of a host from the network (IP in IP Tunnel) 
	- Host to network : Remote access to network - host to gateway
	- network to network: VPN GW-2-GW 

![[Obsidian_Management/attachments/Pasted image 20260111190304.png|750]]

___

## Security Policy Database
- Specify  what kind of protection should be applied to packets
	- Encryption
	- Integirt proteciton
	- What kind of algos
- Security association identified by Security Parameter Index
	- Agreement between 2 entties, what algorithms, protocols, modes. Etc
	- Has a life time


## IPS Processing
- Outbound Packets
	- Security Policy Data base -> SA and SPI are retrieved
	- UPSec protection
- Inbound Packets
	- SPI -> SA is found
	- IPSec auth / decryption is performed
	- Packet passed to upper layer protocol
   
![[Obsidian_Management/attachments/Pasted image 20260111192141.png]]

## Session key Establishment
- Packets are authenticated and encrypted with a session Key ECDHE
	- Perfect forward secrecy
- Session keys are exchanged using long term keys
- Compromise of ession key shouldn't compromise other sessions
- Desired features
	- Fresheness guarantee 
		- Key replay attack
	- Perfect Forward Secrecy
	- DoS Protection

## DoS 
### Cookie Based
- Client asks to start a session.
- Server replies with a **cookie** (a challenge value).
- Client must **echo the same cookie back** to continue.
	- If an attacker **spoofs an IP**, the cookie is sent to the spoofed address (victim), so the attacker **can’t see it** and **can’t reply correctly**.

**Stateless cookie idea:**  
Server doesn’t store anything. It makes the cookie as:
- `cookie = H(client_IP, server_secret_K)`
Later it recomputes and checks it.

✅ Stops **spoofed-source** DoS (forcing “prove you can receive”).  
❌ Doesn’t stop attackers using **real IPs** (e.g., botnets).


### Puzzle
Client has to solve a puzzle but server doesn't. Reluctant allocation

![[Obsidian_Management/attachments/Pasted image 20260111203119.png]]



## Certificate pinning

Certificate pinning is when an app “pins” (hard-codes or stores) the expected TLS certificate or public key for a server and rejects the connection if the certificate presented during HTTPS doesn’t match. It helps prevent man-in-the-middle attacks even if a CA is compromised, but it can cause outages if the server rotates certificates/keys and the app isn’t updated.

