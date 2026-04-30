---
aliases: e33447e2-1200-4019-9765-0ddb0eeb3cd5
modified: 2026-02-09 20:58:00
---
# TCP
- A highly reliable and connection-oriented protocol.
- Requires a logical connection to be established between the two processes before data is exchanged
- The connection must be maintained during the entire time that communication is taking place
- The process is much like a telephone call, where a virtual circuit is established--the caller must know the person's telephone number and the phone must be answered--before the message can be delivered.
- With orderly release, any data remaining in the buffer is sent before the connection is terminated. 
- It is based on 3-way handshake principle. 


# Connections Establishment
- SYN – The device sends a message to the server, “I want to connect with you.”
- SYN / ACK – When the server receives the message, it will reply that it is ready for communication.
- ACK – The device sends confirmation of receiving the response from the server and that it is ready for communication.
- TCP also provides data delivery in order.
- Each sent packet is numbered.
- Although packets may still arrive out of order,
- TCP will arrange them in order before sending them to the application.
