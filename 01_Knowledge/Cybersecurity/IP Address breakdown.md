---
aliases: 09b15337-2f4e-4aaf-883b-18efb32df50d
modified: 2026-02-04 17:00:36
---
# `=this.file.name`
# IP Address
- Each network should have unique address
- 192.168.10/24
- And each node/host in the network should have IP address
- 192.168.1.10 or 192.168.1.12
- The bytes of IP addresses classified into two parts : 
- Network part and host part
- 192.168.1.10  Network / host
- Network part : unique number of the network
- Same for all hosts in the network
# Host part :
-  IP address of each host in that network
- Subnet mask is used to define these two parts
- Because the part of host and network is not fixed another information is required
- 32-bit number
- Assigned along with IP address
- Displayed in dotted decimal format e.g. 255.255.255.0
- Specifies which part is network and which part is host
- 1s network , 0s host
- Examples 
- 192.168.1233.132 / 24 OR 255.255.255.0  24 means 24 1s and the rest 0s
- Binary mask 11111111.11111111.11111111.00000000
- IP address     11000000.10101000.01111011.10000100
![[01_Knowledge/Cybersecurity/attachments/Pasted image 20250608133557.png]]