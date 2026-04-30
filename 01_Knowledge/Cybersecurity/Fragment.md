---
aliases: 9a5754cb-ef3b-4bb8-be6c-4d3c06049aed
modified: 2026-02-04 17:00:36
---
- In each network, there is a maximum size of the data to be transmitted called the MTU (Maximum Transmitted Unit).
- Packets can often be larger than the maximum size, so each packet is also divided into smaller pieces of data called fragments.
- Fragmentation of packets is necessary for the transmission since each network has its own MTU capacity
- The receiver reassembles the IP fragments into the packet and forwards them to the higher layer.
- 
> - When the network layer receives a packet, it first compares the packet’s length with the outgoing interface’s **MTU** (Maximum Transmission Unit).
>- If the packet is larger than the MTU, it inspects the **Don’t Fragment (DF)** flag:
>  - **DF = 1** → The packet is dropped (usually with an ICMP *Fragmentation Needed* error).
>  - **DF = 0** → The network layer calculates an appropriate fragment size, creates new IP headers with fragment offsets, encapsulates each fragment, and hands them off to the data-link layer.


![[01_Knowledge/Cybersecurity/attachments/Pasted image 20250608002618.png]]