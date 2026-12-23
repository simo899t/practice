# Lecture 2: Networking Fundamentals by AI

## Networking Basics
What is found at the network edge?

- [x] The hosts
- [ ] The backbone routers
- [ ] The Internet Exchange Points
- [ ] The tier-1 ISPs

## Networking Basics
Circuit switching differs from packet switching in that it…

- [x] reserves a dedicated end-to-end path for the whole session
- [ ] shares link resources dynamically between all senders
- [ ] handles bursty traffic with the least wasted capacity
- [ ] drops packets whenever a router buffer is full

## Networking Basics
What usually causes packet loss in the network core?

- [x] Router buffers fill up during congestion, so excess packets are dropped
- [ ] Routers forget the connection state of long-running sessions
- [ ] The transmission delay exceeds the propagation delay on a link
- [ ] Packets take different routes and arrive in the wrong order

## Networking Basics
Which set lists Cerf and Kahn's internetworking principles?

- [x] Minimalism/autonomy, best effort, stateless routing, decentralised control
- [ ] Guaranteed delivery, central control, stateful routing, encryption
- [ ] Minimalism, guaranteed bandwidth, authentication, stateless routing
- [ ] Autonomy, circuit reservation, best effort, central control

## Networking Basics
A 10 Kbit packet is sent over a 100 Mbit/s link. What is the transmission delay?

- [x] 0.1 ms
  > $L/R = 10^4 / 10^8 = 10^{-4}$ s.
- [ ] 1 ms
- [ ] 0.01 ms
- [ ] 10 ms

## Networking Basics
Which delay depends on the physical length of the link?

- [x] Propagation delay
  > Length divided by propagation speed, $d/s$.
- [ ] Transmission delay
  > This is $L/R$: packet length over link rate.
- [ ] Queueing delay
- [ ] Processing delay

## Networking Basics
The links on a path have rates 100, 900 and 500 Mbit/s. What is the bottleneck rate?

- [x] 100 Mbit/s
- [ ] 500 Mbit/s
- [ ] 900 Mbit/s
- [ ] 1500 Mbit/s

## Networking Basics
Forwarding vs. routing: which is right?

- [x] Forwarding is a local move from input to output link; routing determines the end-to-end path
- [ ] Forwarding determines the end-to-end path; routing is a local move from input to output link
- [ ] Forwarding is done by hosts at the edge; routing is done by switches inside a single LAN
- [ ] Forwarding applies to TCP segments only; routing applies to UDP segments only

## Networking Basics
What is encapsulation?

- [x] Wrapping data in a layer's own header before handing it to the next layer
- [ ] Encrypting the payload so that lower layers cannot read its content
- [ ] Splitting a large file into equally sized chunks at the application
- [ ] Combining several physical links into one faster logical link

## Network Attacks & STRIDE
Match packet sniffing, IP spoofing and denial of service to STRIDE.

- [x] Information disclosure, Spoofing, Denial of service
- [ ] Tampering, Repudiation, Denial of service
- [ ] Spoofing, Information disclosure, Elevation of privilege
- [ ] Information disclosure, Tampering, Repudiation

## Network Attacks & STRIDE
What is IP spoofing?

- [x] Injecting packets with a false source address
- [ ] Reading packets that pass on a shared medium
- [ ] Flooding a server until it cannot respond
- [ ] Scanning a host to find which ports are open

## Structure & Layers
What are the five layers of the Internet protocol stack, from the top?

- [x] Application, Transport, Network, Link, Physical
- [ ] Application, Network, Transport, Link, Physical
- [ ] Transport, Application, Network, Physical, Link
- [ ] Application, Transport, Link, Network, Physical

## Structure & Layers
What is the data unit called at the transport, network and link layers?

- [x] Segment, datagram, frame
- [ ] Datagram, segment, frame
- [ ] Frame, datagram, segment
- [ ] Segment, frame, datagram

## Structure & Layers
On which layer do these protocols belong: DNS, UDP, IP, Ethernet?

- [x] Application, Transport, Network, Link
- [ ] Network, Transport, Network, Physical
- [ ] Application, Network, Transport, Link
- [ ] Transport, Transport, Link, Physical

## Structure & Layers
What does a protocol define?

- [x] Format and order of messages, and the actions taken on sending or receiving them
- [ ] Speed and price of a connection, and the penalties if the provider fails to deliver
- [ ] Type and length of the cables, and the voltage used for sending ones and zeros
- [ ] Names and roles of the users, and the resources each of them is allowed to access

## Structure & Layers
Cable or DSL: which statement is right?

- [x] Cable is shared access; DSL has a dedicated line to the central office
- [ ] Cable has a dedicated line to the central office; DSL is shared access
- [ ] Both are shared with the neighbours all the way to the Internet provider
- [ ] Both are dedicated lines, and upstream and downstream are always equal

## Structure & Layers
Why do content providers such as Google run their own networks and nodes?

- [x] To be closer to the customer
- [ ] To avoid using the IP protocol
- [ ] To replace all of the tier-1 ISPs
- [ ] To make packet loss impossible

## Performance
A packet must cross 3 links with store-and-forward. L = 12,000 bits and R = 10 Mbit/s on each. What is the total transmission delay?

- [x] 3.6 ms
  > 1.2 ms per link, and the whole packet must arrive before it is sent on.
- [ ] 1.2 ms
- [ ] 0.4 ms
- [ ] 36 ms

## Performance
The arrival rate of bits La/R exceeds 1. What happens to the queue?

- [x] It grows without bound, until packets are dropped
- [ ] It stays at a constant length, as service keeps up
- [ ] It empties, because the router speeds up its link
- [ ] It is moved over to another router automatically

## Performance
A caravan of 10 cars passes a toll booth at 12 s per car, then drives 100 km at 100 km/h. When is it lined up before the next booth?

- [x] After 62 minutes
  > 120 s "transmission" + 1 hour "propagation".
- [ ] After 60 minutes
- [ ] After 72 minutes
- [ ] After 70 minutes

## Performance
Ten connections share a 1 Gbit/s backbone link fairly. Each client has 200 Mbit/s and each server 300 Mbit/s. What is the throughput per connection?

- [x] 100 Mbit/s
  > min(300, 200, 1000/10).
- [ ] 200 Mbit/s
- [ ] 300 Mbit/s
- [ ] 1 Gbit/s

## Performance
How does traceroute find router i on the path?

- [x] It sends packets with TTL i, and router i replies when the TTL expires
- [ ] It asks the DNS server for a list of all routers between the two hosts
- [ ] It sends one large packet, which each router signs before passing it on
- [ ] It logs on to each router and reads the forwarding table it finds there

## Written
Why are there security problems in all layers of the Internet? Refer to its original design.

### Answer
The Internet was designed for "a group of mutually trusting users attached to a transparent network". Security was not a goal, so there was no built-in authentication, encryption or integrity check. Protocol designers have been catching up since, layer by layer. The open, decentralised, stateless design makes it scalable and resilient, but also makes spoofing, sniffing and DoS possible.

## Written
Describe encapsulation for a web request, from the browser until it leaves the computer.

### Answer
The application creates an HTTP message.
The transport layer adds a TCP header: a **segment**.
The network layer adds an IP header: a **datagram**.
The link layer adds its header (and trailer): a **frame**.
The physical layer sends the bits. The receiver unpacks in the opposite order.
