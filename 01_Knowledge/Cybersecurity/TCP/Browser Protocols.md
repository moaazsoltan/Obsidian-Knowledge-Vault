---
aliases: 87291907-6074-4da4-bcc3-031d26d7699e
modified: 2026-02-04 17:00:37
---
# Browser Protocols

## HTTP/HTTPS (HyperText Transfer Protocol)
- HTTPS extends HTTP functionality with data encryption protocols.
- Responsible for how the browser (client) communicates with the server.
- Precisely defines the communication format between them
![[01_Knowledge/Cybersecurity/TCP/attachments/Pasted image 20250608124509.png]]

## A stateless protocol
- Server and the client don’t store information about any previous requests made to them.
- Every request needs to have all of the required information.
- Cookies avoid HTTP being stateless. 
- Communication between a client and server is based on an HTTP request and an HTTP response

## HTTP
- For every request,
- the client includes HTTP headers,
- and likewise, the server appends headers to each response
- Header-name : header-value

## Cache
- Is a mechanism that allows web pages to load faster
- Some of the resources are stored in your browser memory.
![[01_Knowledge/Cybersecurity/TCP/attachments/Pasted image 20250608125829.png]]

## Methods
- Help distinguish requests made to the server
- So we know what actions have been performed on resources


![[01_Knowledge/Cybersecurity/TCP/attachments/Pasted image 20250608130158.png]]