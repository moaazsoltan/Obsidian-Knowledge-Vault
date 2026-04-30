---
aliases: 76e84057-f76a-450c-bac8-6e1b8277001f
modified: 2026-02-04 17:00:37
---
# Internet Layer Protocols

## ARP
- Used to identify the MAC address
- The host knows the IP address of the target device
- Broadcast the ARP message with the given IP address. 
- The device with tat IP address, reply with its MAC address. 
- This information will be saved in the ARP table
- In terminal type arp –a to see the ARP table

![[01_Knowledge/Cybersecurity/TCP/attachments/Pasted image 20250608105356.png|750]]
## Reverse Address Resolution Protocol (RARP)
- MAC is used to find the IP address

## IP
- Two versions
	- IPv4
	- IPv6
## ICMP
Stands for **Internet Control Message Protocol**.
- Is a tool to solve problems
- Reports communication errors between host. 
- For example, if the router or host is overloaded, ICMP can send a message to slow down the transfer rate.
- It is also used in ping program. 
- Diagnose network connection. 
- Let’s you check if there is a connection between the hosts. 
- Measures the number of packets lost and delays in their transmission
- Ping sends an ICMP packet to the host provided
- Open terminal and type 
- Ping IP address / or website (/t)
