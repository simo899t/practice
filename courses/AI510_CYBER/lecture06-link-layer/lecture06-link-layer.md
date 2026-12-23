# Lecture 6: Link Layer & WiFi by AI

## Services & Error Detection
What is the link layer responsible for?

- [x] Moving a datagram from one node to a physically adjacent node
- [ ] Moving a segment from one process to another process
- [ ] Finding the best path between two hosts in different networks
- [ ] Keeping a session open between a browser and a web server

## Services & Error Detection
What can a single parity bit do?

- [x] Detect a single-bit error, but not correct it
- [ ] Detect and correct a single-bit error
- [ ] Detect any two-bit error, but not correct it
- [ ] Detect any burst error up to 8 bits

## Services & Error Detection
What does two-dimensional parity add?

- [x] It can locate and correct a single-bit error
- [ ] It can correct any number of bit errors
- [ ] It can encrypt the data as well as check it
- [ ] It can detect errors without any extra bits

## Services & Error Detection
Even parity is used, and the data is 1011001. What is the parity bit?

- [x] 0
  > There are already four 1s.
- [ ] 1
- [ ] It cannot be decided
- [ ] 4

## Services & Error Detection
A CRC uses a generator G of r+1 bits. Which burst errors are always detected?

- [x] All shorter than r+1 bits
- [ ] All shorter than 2r bits
- [ ] Only those of exactly r bits
- [ ] Only those with an odd length

## Services & Error Detection
How does the receiver check a CRC?

- [x] It divides the received bits by G and expects remainder 0
- [ ] It adds the received bits and expects a sum of G
- [ ] It hashes the received bits and compares with G
- [ ] It multiplies the received bits by G and expects 1

## Services & Error Detection
In the lecture's CRC example, D = 101110, G = 1001 and r = 3. What is R?

- [x] 011
  > 101110000 divided by 1001 (mod 2) leaves remainder 011, so 101110011 is sent.
- [ ] 101
- [ ] 110
- [ ] 001

## Multiple Access
What are the three classes of MAC protocols?

- [x] Channel partitioning, random access, taking turns
- [ ] Channel partitioning, flow control, token passing
- [ ] Random access, error correction, polling
- [ ] Unicast, multicast, broadcast

## Multiple Access
Six stations share a TDMA channel, but only one has data. What is the problem?

- [x] It only gets 1/6 of the rate, and the other slots go idle
- [ ] It collides with the idle stations in each of the slots
- [ ] It has to wait for the token to pass through all six
- [ ] It gets the full rate, but the others lose their slots

## Multiple Access
What is the maximum efficiency of slotted ALOHA with many nodes?

- [x] About 37%
  > $1/e$
- [ ] About 18%
- [ ] About 50%
- [ ] About 63%

## Multiple Access
Slotted ALOHA has N nodes, each sending with probability p. What is the probability that a slot is successful?

- [x] $Np(1-p)^{N-1}$
- [ ] $p(1-p)^{N-1}$
  > This is for one given node.
- [ ] $Np^{N-1}$
- [ ] $(1-p)^N$

## Multiple Access
Why can collisions still happen with CSMA?

- [x] Propagation delay: a node may not yet hear another that just started
- [ ] Carrier sensing is switched off as soon as the channel is busy
- [ ] Nodes are only allowed to listen after they have transmitted
- [ ] All nodes wait for exactly the same time after each frame

## Multiple Access
What does CSMA/CD add to CSMA?

- [x] Transmission stops when a collision is detected, so less time is wasted
- [ ] A slot is reserved before sending, so that collisions cannot occur
- [ ] Every frame is acknowledged, so lost frames can be sent again
- [ ] A controller polls the nodes, so that only one sends at a time

## Multiple Access
In Ethernet's binary backoff after 3 collisions, K is drawn from…

- [x] {0, 1, …, 7}
  > {0, …, 2^m − 1} with m = 3; the wait is K × 512 bit times.
- [ ] {0, 1, 2, 3}
- [ ] {0, 1, …, 8}
- [ ] {1, 2, …, 512}

## Multiple Access
What do polling and token passing have in common as a weakness?

- [x] A single point of failure: the controller or the token
- [ ] Heavy collision overhead whenever the load is high
- [ ] A fixed share per node, even when only one is active
- [ ] The need for all nodes to have synchronised clocks

## LAN, MAC & ARP
Which statements about MAC addresses are true?

- [true] They are 48 bits long.
- [true] They stay the same when the interface moves to another LAN.
- [false] They are assigned by ICANN.
  > IEEE administers the MAC address space.
- [false] They are used to route packets between networks.
  > They only matter within the same subnet.

## LAN, MAC & ARP
What does ARP do?

- [x] Finds the MAC address for a known IP address
- [ ] Finds the IP address for a known domain name
- [ ] Hands out IP addresses to hosts joining the network
- [ ] Reports routing errors back to the sender

## LAN, MAC & ARP
How are ARP query and reply sent?

- [x] Query by broadcast, reply straight to the asker
- [ ] Query straight to the target, reply by broadcast
- [ ] Both of them by broadcast to the whole LAN
- [ ] Both of them via the first-hop router

## LAN, MAC & ARP
A sends a datagram to B in another subnet via router R. What does the frame leaving A contain?

- [x] Destination MAC of R, destination IP of B
- [ ] Destination MAC of B, destination IP of B
- [ ] Destination MAC of R, destination IP of R
- [ ] Destination MAC of B, destination IP of R

## LAN, MAC & ARP
What makes ARP poisoning possible?

- [x] ARP replies are not authenticated
- [ ] ARP tables are never emptied
- [ ] ARP messages are encrypted with a weak key
- [ ] ARP queries carry the sender's password

## LAN, MAC & ARP
Which defence against ARP poisoning does the lecture mention?

- [x] Static ARP entries and network monitoring
- [ ] Longer MAC addresses and random TTLs
- [ ] Turning off broadcast and using hubs
- [ ] A salt and a pepper in each ARP reply

## Ethernet & VLAN
An Ethernet receiver finds a CRC error. What happens?

- [x] The frame is dropped, and no NAK is sent
- [ ] The frame is corrected and then passed up
- [ ] The sender is told with a NAK to resend it
- [ ] The frame is passed up and marked as faulty

## Ethernet & VLAN
What does the type field in an Ethernet frame say?

- [x] Which higher-layer protocol the payload belongs to
  > E.g. 0x0800 for IPv4 and 0x0806 for ARP.
- [ ] Whether the frame is sent over copper or fibre
- [ ] Whether the frame is a query, a reply or an ACK
- [ ] Which VLAN the sending port has been assigned to

## Ethernet & VLAN
How does traffic get from one VLAN to another?

- [x] By routing, just as between separate switches
- [ ] By switching, since they share the same switch
- [ ] By ARP broadcast, which reaches all the VLANs
- [ ] Not at all, since VLANs are fully isolated

## Ethernet & VLAN
What does 802.1Q add to a frame?

- [x] A tag with a 12-bit VLAN ID, used between trunk ports
- [ ] A second CRC, used on links with a high error rate
- [ ] An encrypted payload, used between access points
- [ ] A 48-bit VLAN address, used in place of the MAC

## Wireless
What is the hidden terminal problem?

- [x] A and C cannot hear each other, but both interfere at B
- [ ] A and B can hear each other, but C drowns out both
- [ ] An access point hides its SSID, so A cannot associate
- [ ] A node is asleep, so frames sent to it are lost

## Wireless
Why does 802.11 not use collision detection?

- [x] Received signals are weak next to its own, and hidden terminals go unheard
- [ ] Collisions cannot occur, since each host has its own frequency band
- [ ] The access point detects collisions for all of the hosts in the cell
- [ ] The wireless standard is older than the idea of collision detection

## Wireless
What is the purpose of RTS/CTS?

- [x] Reserving the channel with short frames before a long data frame
- [ ] Exchanging encryption keys before the first data frame
- [ ] Measuring the signal strength to select an access point
- [ ] Waking up sleeping nodes before sending them frames

## Wireless
What is the difference between passive and active scanning?

- [x] Passive: APs send beacons. Active: the host broadcasts a probe request.
- [ ] Passive: the host broadcasts a probe request. Active: APs send beacons.
- [ ] Passive: the host associates at random. Active: the user picks the AP.
- [ ] Passive: the AP is in sleep mode. Active: the AP is transmitting data.

## Wireless
A device moves away from the base station. What happens first?

- [x] SNR falls, BER rises, and it may switch to a lower rate
- [ ] SNR rises, BER falls, and it may switch to a higher rate
- [ ] SNR falls, BER falls, and it keeps the same rate
- [ ] SNR rises, BER rises, and it loses its IP address

## Wireless
How many address fields can an 802.11 frame carry?

- [x] Up to four
- [ ] Exactly two
  > That is Ethernet.
- [ ] Exactly one
- [ ] Up to six

## Wireless
Someone knows the pre-shared key of your WiFi. What can they decrypt?

- [true] WPA1: all traffic.
- [true] WPA2: all traffic, if they also captured the 4-way handshake.
- [false] WPA3: all traffic.
  > Only their own; the key is generated interactively with a Diffie-Hellman-like algorithm.
- [false] WEP: nothing, as WEP does not depend on the key.
  > WEP is completely broken.

## Written
Host A (IP 111.111.111.111) sends a datagram to B (222.222.222.222) in another subnet, via router R. Give source and destination for both IP and MAC, before and after R.

### Answer
**A → R:** IP src A, IP dst B. MAC src A, MAC dst R (the interface on A's side).
**R → B:** IP src A, IP dst B. MAC src R (the interface on B's side), MAC dst B.
The IP addresses stay the same end to end, while the MAC addresses are new on each link.

## Written
Explain ARP poisoning, two things it can be used for in terms of STRIDE, and one defence.

### Answer
The attacker sends fake ARP replies, so that others map an IP address to the attacker's MAC address. It works because ARP has no authentication.
**Use:** information disclosure (read traffic), tampering (change it as a man in the middle), denial of service (send traffic nowhere, or everything to one host).
**Defence:** static ARP entries, or monitoring the network.

## Written
Compare WEP, WPA1, WPA2 and WPA3 for home use.

### Answer
**WEP:** completely broken, no security.
**WPA1:** whoever knows the PSK can decrypt all traffic.
**WPA2:** the PSK plus a captured 4-way handshake is enough to decrypt all traffic.
**WPA3:** even with the PSK, you can only decrypt your own traffic, as the key is generated interactively. Use the highest version possible.
