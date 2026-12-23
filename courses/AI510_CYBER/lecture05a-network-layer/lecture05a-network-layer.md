# Lecture 5a: Network Layer by AI

## Inside a Router
Which time frames fit the two planes of a router?

- [x] Data plane: nanoseconds. Control plane: milliseconds.
- [ ] Data plane: milliseconds. Control plane: nanoseconds.
- [ ] Data plane: seconds. Control plane: microseconds.
- [ ] Both planes: milliseconds, since both run in software.

## Inside a Router
A forwarding table has entries for 200.23.16.0/20 → link 1 and 200.23.18.0/23 → link 2. Where does a packet to 200.23.19.7 go?

- [x] Link 2
  > Both match (the /23 covers 200.23.18.0 to 200.23.19.255), and the longest prefix wins.
- [ ] Link 1
- [ ] Both links
- [ ] It is dropped

## Inside a Router
And a packet to 200.23.20.9, with the same table?

- [x] Link 1
  > Outside the /23, but inside the /20 (200.23.16.0 to 200.23.31.255).
- [ ] Link 2
- [ ] Both links
- [ ] It is dropped

## Inside a Router
Which switching fabric is limited by two system-bus crossings per datagram?

- [x] Switching via memory
- [ ] Switching via a bus
- [ ] Switching via a crossbar
- [ ] Multistage switching

## Inside a Router
What is head-of-the-line blocking at an input port?

- [x] A blocked datagram at the front of the queue holds back those behind it
- [ ] A high-priority datagram jumps the queue and delays all of the others
- [ ] A corrupt datagram has to be corrected before the port can continue
- [ ] A full output buffer makes the router discard the oldest datagram

## Inside a Router
What does tail drop do?

- [x] Drops the arriving packet when the buffer is full
- [ ] Drops the oldest packet when the buffer is full
- [ ] Drops the packet with the lowest priority class
- [ ] Drops the last fragment of a large datagram

## Inside a Router
Which scheduling policy guarantees each class a minimum share of bandwidth by weight?

- [x] Weighted fair queueing
- [ ] First come, first served
- [ ] Priority scheduling
- [ ] Round robin

## Inside a Router
Which statements about scheduling are true?

- [true] FCFS is also known as FIFO.
- [true] Priority scheduling uses FCFS within a class.
- [false] Round robin always empties one class queue before moving to the next.
  > It sends one packet per class in turn.

## Inside a Router
Why did the EU court rule against zero-rating certain streaming services in mobile plans?

- [x] It breaks net neutrality: services left out are at a systematic disadvantage
- [ ] It breaks the GDPR: providers have to inspect the content of each customer
- [ ] It breaks best effort: streaming must not be given guaranteed bandwidth
- [ ] It breaks copyright: streaming data must be counted for royalty payments

## IPv4 & Addressing
How long are IPv4 and IPv6 addresses?

- [x] 4 bytes and 16 bytes
- [ ] 4 bytes and 8 bytes
- [ ] 6 bytes and 16 bytes
- [ ] 32 bytes and 128 bytes
  > Those are the lengths in bits.

## IPv4 & Addressing
What happens to the TTL field at each router?

- [x] It is decremented by one
- [ ] It is reset to its start value
- [ ] It is set to the time in seconds
- [ ] It is only read, never changed

## IPv4 & Addressing
An IPv4 datagram has total length 56 bytes and a 20-byte header. How big is the payload?

- [x] 36 bytes
- [ ] 56 bytes
- [ ] 76 bytes
- [ ] 28 bytes

## IPv4 & Addressing
How many bits are left for the host part in 200.23.16.0/23?

- [x] 9
  > 32 − 23.
- [ ] 23
- [ ] 8
- [ ] 11

## IPv4 & Addressing
What is an IP address assigned to?

- [x] An interface
  > A router typically has several interfaces, and so several addresses.
- [ ] A host as a whole
- [ ] A running process
- [ ] A physical link

## DHCP & NAT
What is the full DHCP message order?

- [x] Discover → Offer → Request → ACK
- [ ] Request → Offer → Discover → ACK
- [ ] Discover → Request → Offer → ACK
- [ ] Offer → Discover → ACK → Request

## DHCP & NAT
Why does DHCP run over UDP and not TCP?

- [x] Without an address, the client cannot do a TCP handshake
- [ ] UDP delivers the messages reliably and in the right order
- [ ] TCP cannot be used between two hosts on the same subnet
- [ ] UDP encrypts the address so that others cannot take it

## DHCP & NAT
Besides an IP address, what can DHCP hand out?

- [x] First-hop router, DNS server and network mask
- [ ] MAC address, port number and hostname
- [ ] Encryption key, SPI and sequence number
- [ ] Public key, certificate and cipher suite

## DHCP & NAT
What does a NAT router do with an outgoing datagram?

- [x] Replaces source IP and port with the NAT IP and a new port, and stores the pair
- [ ] Replaces destination IP and port with the NAT IP and a new port, and stores the pair
- [ ] Encrypts source IP and port, and stores the encryption key in its table
- [ ] Wraps the datagram in a new datagram, and stores the original header

## DHCP & NAT
Which statements about NAT are true?

- [true] Hosts can be renumbered locally without telling the outside world.
- [true] It is criticised because a network-layer device changes port numbers.
- [false] Each local device needs its own public IPv4 address.
  > They all share one.
- [false] 10.0.0.0/8 addresses are globally routable.
  > It is private address space.

## IPv6
What did IPv6 leave out compared with the IPv4 header?

- [x] Checksum, fragmentation fields and options
- [ ] Source address, destination address and version
- [ ] Hop limit, flow label and payload length
- [ ] Priority, next header and hop limit

## IPv6
How long is the IPv6 header?

- [x] Fixed at 40 bytes
- [ ] Fixed at 20 bytes
- [ ] Variable, 20 to 60 bytes
- [ ] Variable, 40 to 80 bytes

## IPv6
How does IPv6 traffic cross a stretch of IPv4-only routers?

- [x] Tunnelling: the IPv6 datagram is the payload of an IPv4 datagram
- [ ] Translation: each router rewrites the IPv6 header as an IPv4 header
- [ ] Flag day: all routers on the path are switched over at the same time
- [ ] Fallback: the IPv6 datagram is sent as a plain Ethernet broadcast

## IPv6
Why is IP called the "thin waist" of the Internet?

- [x] It is the one network-layer protocol, with many protocols above and below
- [ ] It has the smallest header of all the protocols in the protocol stack
- [ ] It is the slowest layer and so the bottleneck for most applications
- [ ] It is the layer with the fewest known vulnerabilities and attacks

## IPsec
What does ESP provide that AH does not?

- [x] Confidentiality
- [ ] Data integrity
- [ ] Source authentication
- [ ] Replay detection

## IPsec
What is protected in IPsec tunnel mode?

- [x] The entire datagram, which is put inside a new one with a new IP header
- [ ] Only the payload, while the original IP header stays readable
- [ ] Only the original IP header, while the payload stays readable
- [ ] The Ethernet frame, including the source and destination MAC

## IPsec
Which statement about security associations is right?

- [x] They are directional, so two-way traffic needs one per direction
- [ ] They are bidirectional, so one is enough for two-way traffic
- [ ] They are stateless, so the endpoints store nothing about them
- [ ] They are per packet, so each datagram negotiates a new one

## IPsec
SPD vs. SAD: which is right?

- [x] SPD defines what to do; SAD defines how to do it
- [ ] SPD defines how to do it; SAD defines what to do
- [ ] SPD stores used sequence numbers; SAD stores passwords
- [ ] SPD is used by senders; SAD is used by routers in between

## IPsec
What are IPsec sequence numbers for?

- [x] Detecting replayed packets
- [ ] Reassembling fragments in order
- [ ] Counting bytes for flow control
- [ ] Choosing the security association
  > That is the job of the SPI.

## IPsec
What is IKE for?

- [x] Authenticating the peers and setting up SAs automatically, using PSK or PKI
- [ ] Encrypting each datagram with a new public key, using PSK or PKI
- [ ] Assigning IP addresses to VPN clients automatically, using UDP
- [ ] Translating private addresses to public ones at the VPN gateway

## Subnets & Forwarding (from the Q&A)
How many usable addresses are there in 200.23.16.0/23?

- [x] 510
  > $2^{32-23} - 2 = 512 - 2$. Network and broadcast address cannot be used.
- [ ] 512
- [ ] 254
- [ ] 1022

## Subnets & Forwarding (from the Q&A)
How many usable addresses are there in a /18?

- [x] 16,382
  > $2^{14} - 2$
- [ ] 16,384
- [ ] 32,766
- [ ] 8,190

## Subnets & Forwarding (from the Q&A)
How many usable addresses are there in a /26?

- [x] 62
  > $2^{6} - 2$
- [ ] 64
- [ ] 30
- [ ] 126

## Subnets & Forwarding (from the Q&A)
> Forwarding table: 200.23.16.0/20 → port 0, 200.23.18.0/23 → port 1, 200.23.18.128/25 → port 2, default → port 3.

The router uses longest prefix matching. Which statements are correct?

- [true] 200.23.18.130 goes to port 2.
  > The /25 covers .128 to .255.
- [true] 200.23.19.7 goes to port 1.
  > The /23 covers 18.0 to 19.255.
- [false] 200.23.18.42 goes to port 2.
  > Port 1: .42 is outside the /25, but inside the /23.
- [true] 8.8.8.8 goes to port 3.
  > Only the default matches.
- [false] 200.23.16.200 goes to port 1.
  > Port 0: only the /20 matches.

## Written
> Forwarding table: 10.0.0.0/8 → port 0, 10.20.0.0/16 → port 1, 10.20.30.0/24 → port 2, 10.20.30.64/26 → port 3, default → port 4.

Give the output port, with a short reason, for: 10.20.30.100, 10.20.30.130, 10.20.31.5, 10.21.0.1 and 192.168.1.1.

### Answer
10.20.30.100 → **port 3**: the /26 covers .64 to .127.
10.20.30.130 → **port 2**: outside the /26, inside the /24.
10.20.31.5 → **port 1**: only the /16 and /8 match.
10.21.0.1 → **port 0**: only the /8 matches.
192.168.1.1 → **port 4**: default.

## Written
Eve sits between two routers that use IPsec with ESP in tunnel mode. Can she read the content, see the original IP addresses, flip bits undetected, or replay a datagram?

### Answer
**Content:** no, it is encrypted.
**Original addresses:** no, the whole original datagram is encrypted. She only sees the tunnel endpoints.
**Flip bits:** no, the MAC reveals it.
**Replay:** no, the sequence numbers reveal duplicates.
