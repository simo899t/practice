# Lecture 6: Link Layer & WiFi by AI

## 1.1 ARP trace
> ![](assets/trace.png)

What is the client's question in packet 1, and to whom is it sent? (1 point)

### Answer
It asks which MAC address belongs to 192.168.7.1. It is sent to all devices on the local network (broadcast).

## 1.2 ARP trace
> ![](assets/trace.png)

What does the selected packet claim, and why is this suspicious? (2 points)

### Answer
It claims that 192.168.7.1 is at 0a:de:ad:44:55:66.
It is suspicious because packet 2 gave another MAC address for the same IP address (c6:70:1f:3a:e8:02), and because nobody asked: there is no ARP request before packets 5 and 6.

## 1.3 ARP trace
> ![](assets/trace.png)

What is this attack called, and what makes it possible? (1 point)

### Answer
ARP poisoning (ARP spoofing). ARP replies are not authenticated, so hosts believe any reply they get.

## 1.4 ARP trace
> ![](assets/trace.png)

The client sends a new ping to 203.0.113.9 in packet 7. Which destination MAC address will the frame have if the attack has worked, and what can the attacker do now? (2 points)

### Answer
0a:de:ad:44:55:66, the attacker's.
All traffic to the gateway now goes through the attacker, who can read it (information disclosure), change it (tampering) or drop it (denial of service).

## 1.5 ARP trace
> ![](assets/trace.png)

Name one defence against the attack. (1 point)

### Answer
Static ARP entries, or monitoring the network for changed or duplicate ARP mappings.

## 2.1 Error detection
Even parity is used, and the data is 1011001. What is the parity bit, and what can a single parity bit not do? (1 point)

### Answer
0, as there are already four 1s. It can detect a single-bit error but not correct it, and it misses an even number of errors.

## 2.2 Error detection
> CRC with D = 101110, G = 1001 and r = 3.

Find R, and give the bits that are sent. How does the receiver check them? (2 points)

### Answer
**R = 011**, the remainder when 101110000 is divided by 1001 (mod 2).
**101110011** is sent. The receiver divides it by G and expects the remainder 0.

## 3.1 Multiple access
Name the three classes of MAC protocols, with one example of each. (1 point)

### Answer
**Channel partitioning:** TDMA or FDMA
**Random access:** ALOHA or CSMA/CD
**Taking turns:** polling or token passing

## 3.2 Multiple access
Why can collisions still happen with CSMA, although every node listens before sending? (1 point)

### Answer
Because of the propagation delay. A node may not yet hear that another one has started.

## 3.3 Multiple access
> An Ethernet node has had 3 collisions in a row for the same frame.

From which values does it choose K, and how long does it wait? (1 point)

### Answer
K is chosen at random from {0, 1, ..., 7}, i.e. {0, ..., $2^3 - 1$}. It waits K × 512 bit times.

## 3.4 Multiple access
Why does WiFi use CSMA/CA instead of collision detection? (1 point)

### Answer
A station cannot hear a weak signal while it is sending itself, and it may not hear a hidden terminal at all. So collisions are avoided instead of detected.

## 4.1 Ethernet & LAN
> Host A (111.111.111.111) sends a datagram to host B (222.222.222.222) in another subnet, via router R.

Give the source and destination for both IP and MAC, a) between A and R, and b) between R and B. (2 points)

### Answer
a) IP: A → B. MAC: A → R (the interface on A's side).
b) IP: A → B. MAC: R (the interface on B's side) → B.
The IP addresses stay the same, but the MAC addresses are new on each link.

## 4.2 Ethernet & LAN
What happens when an Ethernet receiver finds a CRC error? (1 point)

### Answer
The frame is dropped, and the sender is not told. If the data was sent with TCP, TCP retransmits it.

## 4.3 Ethernet & LAN
Two computers are connected to the same switch, but in different VLANs. How can they communicate? (1 point)

### Answer
Only through a router, just as if they were connected to separate switches.

## 5.1 Wireless
What is the hidden terminal problem, and what helps against it? (1 point)

### Answer
A and C both reach B but cannot hear each other, so their transmissions collide at B. RTS/CTS helps by reserving the channel with short frames first.

## 5.2 Wireless
> A neighbour knows the password (PSK) of your WiFi and records your traffic.

What can the neighbour decrypt with WPA1, WPA2 and WPA3? (2 points)

### Answer
**WPA1:** all traffic.
**WPA2:** all traffic, if the 4-way handshake was captured too.
**WPA3:** nothing but their own traffic, as each key is agreed on interactively.
