# Lecture 5a: Network Layer by AI

## 1.1 DHCP trace
> ![](assets/trace.png)

Which four DHCP messages are exchanged, and in which order? (1 point)

### Answer
Discover, Offer, Request, ACK

## 1.2 DHCP trace
> ![](assets/trace.png)

Which IP address is the client offered, and for how long? (1 point)

### Answer
192.168.50.23, for 1 day (86,400 seconds).
Where to look: Your (client) IP address, and the IP Address Lease Time option.

## 1.3 DHCP trace
> ![](assets/trace.png)

Which three other pieces of information about the network does the client get in the selected packet? (1 point)

### Answer
The subnet mask (255.255.255.0), the router (192.168.50.1) and the DNS server (192.168.50.53).

## 1.4 DHCP trace
> ![](assets/trace.png)

Why is packet 1 sent from 0.0.0.0 to 255.255.255.255? (1 point)

### Answer
The client has no IP address yet, and it does not know the address of the DHCP server, so it has to broadcast.

## 1.5 DHCP trace
> ![](assets/trace.png)

Which transport layer protocol does DHCP use, and why not the other one? (1 point)

### Answer
UDP. Without an IP address, the client cannot do a TCP handshake, and TCP does not support broadcast.

## 1.6 DHCP trace
> ![](assets/trace.png)

How many usable host addresses does the client's subnet have? (1 point)

### Answer
254
The mask 255.255.255.0 is a /24, so $2^{8} - 2 = 254$. The network and broadcast addresses cannot be used.

## 2.1 Forwarding
> Forwarding table: 10.0.0.0/8 → port 0, 10.20.0.0/16 → port 1, 10.20.30.0/24 → port 2, 10.20.30.64/26 → port 3, default → port 4.

Which output port is used for each destination? a) 10.20.30.100 b) 10.20.30.130 c) 10.20.31.5 d) 10.21.0.1 e) 192.168.1.1 (2 points)

### Answer
a) **Port 3:** the /26 covers .64 to .127.
b) **Port 2:** outside the /26, inside the /24.
c) **Port 1:** only the /16 and the /8 match.
d) **Port 0:** only the /8 matches.
e) **Port 4:** the default.

## 2.2 Forwarding
What is longest prefix matching? Explain in one sentence. (1 point)

### Answer
When several entries match the destination address, the one with the longest prefix is used, as it is the most specific.

## 2.3 Forwarding
What is the difference between the data plane and the control plane of a router? (1 point)

### Answer
The data plane forwards each packet from input to output port, in nanoseconds. The control plane computes the routes that fill the forwarding table, in milliseconds or slower.

## 2.4 Forwarding
What is head-of-the-line blocking at an input port? (1 point)

### Answer
The first datagram in the queue has to wait for its output port, and thereby holds back the ones behind it, even if their output ports are free.

## 3.1 Addressing & NAT
You need a subnet with at least 100 usable addresses. What is the smallest one that is enough? Show why. (1 point)

### Answer
A /25: $2^{7} - 2 = 126$. A /26 only has $2^{6} - 2 = 62$.

## 3.2 Addressing & NAT
> The laptop 192.168.1.23 sends from port 50123 to 130.225.157.1:443. The NAT router has the public address 87.52.10.4 and chooses port 62001.

Which source address and port does the server see, and what does the router store? (2 points)

### Answer
The server sees **87.52.10.4:62001**.
The NAT table stores (87.52.10.4, 62001) ↔ (192.168.1.23, 50123), so that replies can be sent back to the laptop.

## 3.3 Addressing & NAT
Give one advantage of NAT and one point of criticism. (1 point)

### Answer
**Advantage:** many devices share one public address. Also valid: addresses inside can be changed freely.
**Criticism:** a network layer device changes port numbers, which belong to the transport layer. Also valid: outside clients cannot directly reach a server behind NAT.

## 4.1 IPv6
Name two fields from the IPv4 header that IPv6 left out, and one reason for it. (1 point)

### Answer
Two of: checksum, fragmentation fields, options. The header becomes simple with a fixed length of 40 bytes, so routers can process it faster.

## 4.2 IPv6
How can IPv6 datagrams cross a part of the network that only supports IPv4? (1 point)

### Answer
By tunnelling: the whole IPv6 datagram is carried as the payload of an IPv4 datagram.

## 5.1 IPsec
What does ESP provide that AH does not? (1 point)

### Answer
Confidentiality, since ESP encrypts the content.

## 5.2 IPsec
> Eve sits between two routers that use IPsec with ESP in tunnel mode.

Can she a) read the content, b) see the original IP addresses, c) change bits without being noticed, d) replay a datagram? Explain briefly. (2 points)

### Answer
a) No, it is encrypted.
b) No, the whole original datagram is encrypted. She only sees the addresses of the two routers.
c) No, the MAC reveals it.
d) No, the sequence numbers reveal duplicates.
