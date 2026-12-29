# Lecture 2: Networking Fundamentals by AI

## 1.1 Traceroute trace
> ![](assets/trace.png)

What type of message is the selected packet, and which device sent it? (1 point)

### Answer
An ICMP message, Time-to-live exceeded, sent by the router 10.20.0.1.

## 1.2 Traceroute trace
> ![](assets/trace.png)

Why did the device send this message? (1 point)

### Answer
The TTL of the client's packet reached 0 at this router, so the router dropped it and told the sender.

## 1.3 Traceroute trace
> ![](assets/trace.png)

The client runs traceroute. Explain how it uses the TTL field to find the routers on the path. (1 point)

### Answer
It sends packets with TTL 1, 2, 3 and so on. Router number i drops the packet with TTL i and replies, which reveals its address and the round-trip time.

## 1.4 Traceroute trace
> ![](assets/trace.png)

How many routers are there between the client and the destination? (1 point)

### Answer
3 routers: 192.168.0.1, 10.20.0.1 and 198.51.100.9.
Packet 8 comes from the destination 203.0.113.200 itself.

## 1.5 Traceroute trace
> ![](assets/trace.png)

What is the round-trip time to the router that sent the selected packet? (1 point)

### Answer
9.8 ms
Packet 4 minus packet 3: 0.011400 − 0.001600 = 0.0098 s.

## 2.1 Structure of the Internet
What is the difference between circuit switching and packet switching? Explain in 1-2 sentences. (1 point)

### Answer
Circuit switching reserves a dedicated end-to-end path for the whole session. In packet switching, data is split into packets that share the links, and no resources are reserved.

## 2.2 Structure of the Internet
What is the difference between forwarding and routing? (1 point)

### Answer
Forwarding is local: moving a packet from a router's input link to the right output link. Routing determines the whole path from source to destination.

## 2.3 Structure of the Internet
Name two of Cerf and Kahn's internetworking principles, and explain each briefly. (1 point)

### Answer
Two of these:
**Minimalism, autonomy:** networks can be connected without internal changes.
**Best effort:** delivery is not guaranteed.
**Stateless routing:** routers do not keep track of connections.
**Decentralised control:** nobody controls the whole network.

## 2.4 Structure of the Internet
Why are there security problems in all layers of the Internet? Refer to its original design. (1 point)

### Answer
It was designed for a group of users who trusted each other, so authentication, encryption and integrity checks were not built in. Protocol designers have been catching up since.

## 3.1 Layers
Name the five layers of the Internet protocol stack from the top, with one protocol or technology for each of the top four. (2 points)

### Answer
**Application:** HTTP or DNS
**Transport:** TCP or UDP
**Network:** IP
**Link:** Ethernet or WiFi
**Physical:** bits on the wire

## 3.2 Layers
What is the data unit called at the transport, network and link layers? (1 point)

### Answer
Segment, datagram, frame

## 3.3 Layers
Describe encapsulation for a web request, from the browser until it leaves the computer. (1 point)

### Answer
The application creates an HTTP message. TCP adds its header (segment), IP adds its header (datagram), and the link layer adds its header and trailer (frame). The receiver unpacks in the opposite order.

## 4.1 Performance
What are the four sources of delay in a router, and which one varies the most? (1 point)

### Answer
Processing, queueing, transmission and propagation delay. Queueing delay varies the most, as it depends on the load.

## 4.2 Performance
A 10 Kbit packet is sent over a 100 Mbit/s link. What is the transmission delay? (1 point)

### Answer
$\frac{L}{R} = \frac{10^4}{10^8} = 10^{-4}$ s = 0.1 ms

## 4.3 Performance
> A packet of 12,000 bits crosses 3 links of 10 Mbit/s each, with store-and-forward.

What is the total transmission delay? (1 point)

### Answer
$3 \cdot \frac{12{,}000}{10^7} = 3.6$ ms
Each router must receive the whole packet before sending it on.

## 4.4 Performance
> Ten connections share a 1 Gbit/s backbone link fairly. Each client has a 200 Mbit/s link and each server a 300 Mbit/s link.

What throughput does each connection get, and where is the bottleneck? (1 point)

### Answer
100 Mbit/s. The backbone is the bottleneck: min(200, 300, 1000/10) = 100.

## 5.1 Attacks
Which STRIDE category does each belong to? a) Packet sniffing. b) IP spoofing. c) A flooding attack. (1 point)

### Answer
a) Information disclosure
b) Spoofing
c) Denial of service
