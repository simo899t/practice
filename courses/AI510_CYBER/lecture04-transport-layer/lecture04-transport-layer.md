# Lecture 4: Transport Layer by AI

## Services & Demultiplexing
What does the transport layer provide?

- [x] Logical communication between processes on different hosts
- [ ] Logical communication between two physically adjacent nodes
- [ ] Path selection between hosts across several networks
- [ ] Bit-level transmission over copper, fibre or radio

## Services & Demultiplexing
What does a TCP receiver use to pick the right socket?

- [x] Source and destination IP address plus source and destination port
- [ ] Destination port only
  > This is how UDP does it.
- [ ] Destination IP address and destination port
- [ ] Source port and the sequence number

## Services & Demultiplexing
Two clients send UDP segments from different hosts to the same server port. What happens?

- [x] Both go to the same socket
  > UDP demultiplexes on the destination port.
- [ ] Each goes to its own socket
  > That would be TCP, with its 4-tuple.
- [ ] The second is rejected as a duplicate
- [ ] The server opens a new port for each

## UDP
Which fields make up the UDP header?

- [x] Source port, destination port, length, checksum
  > Four fields of 2 bytes, 8 bytes in total.
- [ ] Source port, destination port, sequence number, checksum
- [ ] Source IP, destination IP, length, checksum
- [ ] Source port, destination port, window, length

## UDP
What is the theoretical maximum UDP payload, going by the 16-bit length field?

- [x] 65,527 bytes
  > $2^{16} - 1 - 8$: the length field includes the 8-byte header.
- [ ] 65,535 bytes
- [ ] 65,536 bytes
- [ ] 1,500 bytes

## UDP
Which statements about UDP are true?

- [true] Segments may be lost or arrive out of order.
- [true] HTTP/3 runs on top of UDP.
- [false] Sender and receiver shake hands before data is sent.
  > UDP is connectionless.
- [false] If the checksum matches, the segment is certainly free of errors.
  > Several bit flips can cancel out.

## UDP
Add the 16-bit words for the Internet checksum and there is a carry out of the top bit. What do you do with it?

- [x] Add it back to the result (wraparound)
- [ ] Discard it, since the field is only 16 bits
- [ ] Store it in the length field of the header
- [ ] Set the checksum to zero and resend

## Reliable Data Transfer
RDT 2.0 can break when an ACK or NAK is corrupted. How does RDT 2.1 handle that?

- [x] The sender retransmits, and sequence numbers let the receiver discard duplicates
- [ ] The sender waits for a timeout, and the receiver then asks for the packet again
- [ ] The receiver sends every ACK twice, and the sender compares the two copies
- [ ] The sender skips the packet, and the application layer repairs the missing data

## Reliable Data Transfer
How does RDT 2.2 get rid of NAKs?

- [x] The receiver ACKs the last packet received correctly, and a duplicate ACK acts as a NAK
- [ ] The receiver stays silent on errors, and a timer at the sender acts as a NAK
- [ ] The receiver sends an empty packet, and its missing checksum acts as a NAK
- [ ] The receiver repairs the error itself, so that no negative reply is ever needed

## Reliable Data Transfer
What does RDT 3.0 add to cope with lost packets?

- [x] A countdown timer: retransmit if no ACK arrives in time
- [ ] A second checksum over the header fields of each packet
- [ ] A window that lets several packets be in flight at once
- [ ] A three-way handshake before the first packet is sent

## Reliable Data Transfer
Why are sequence numbers 0 and 1 enough for stop-and-wait?

- [x] Only one packet is ever unacknowledged, so new and repeated are the only cases
- [ ] Packets have a fixed size, so the receiver can count the bytes that arrive
- [ ] The channel never loses packets, so numbering is needed for errors only
- [ ] ACKs carry the full packet back, so the sender can compare the two directly

## Reliable Data Transfer
A 1 Gbps link has 15 ms propagation delay each way, and packets are 8000 bits. What is the stop-and-wait sender utilisation?

- [x] About 0.00027
  > $\frac{L/R}{RTT + L/R} = \frac{0.008}{30.008}$
- [ ] About 0.0027
- [ ] About 0.027
- [ ] About 0.00053
  > This uses 15 ms instead of the 30 ms round trip.

## Reliable Data Transfer
With the same numbers, what does a pipeline of 3 packets do to utilisation?

- [x] Triples it, to about 0.0008
- [ ] Leaves it unchanged at 0.00027
- [ ] Raises it to about one third
- [ ] Raises it ninefold, to about 0.0024

## Reliable Data Transfer
Go-Back-N: the timer for packet n runs out. What does the sender do?

- [x] Retransmits packet n and all later packets in the window
- [ ] Retransmits packet n only
  > That is Selective Repeat.
- [ ] Retransmits all packets from the start of the connection
- [ ] Halves the window and waits for a new ACK

## Reliable Data Transfer
Go-Back-N with N = 4: packet 2 is lost while 3, 4 and 5 arrive. What does the receiver send for each of those three?

- [x] ACK 1
  > It re-ACKs the highest in-order packet.
- [ ] ACK 3, ACK 4, ACK 5
  > That is Selective Repeat.
- [ ] NAK 2
- [ ] Nothing

## Reliable Data Transfer
What does a Selective Repeat receiver do with a correct but out-of-order packet?

- [x] Buffers it and ACKs it individually
- [ ] Discards it and re-ACKs the last in-order packet
- [ ] Delivers it to the application straight away
- [ ] Buffers it and withholds the ACK until the gap is filled

## Reliable Data Transfer
In Selective Repeat, how large may the window be relative to the sequence number space?

- [x] At most half of it
  > Otherwise a retransmitted old packet can be mistaken for a new one when ACKs are lost.
- [ ] At most equal to it
- [ ] At most one less than it
- [ ] At most twice its size

## TCP
What do TCP sequence numbers count?

- [x] Bytes in the data stream
- [ ] Segments sent so far
- [ ] Round trips since the handshake
- [ ] Packets lost on the way

## TCP
Host A sends Seq=42, ACK=79 with one byte of data. What does B's one-byte echo carry?

- [x] Seq=79, ACK=43
- [ ] Seq=80, ACK=42
- [ ] Seq=43, ACK=79
- [ ] Seq=79, ACK=42

## TCP
A segment has Seq=100 and carries 20 bytes. Which ACK number confirms it?

- [x] 120
  > The ACK names the next expected byte.
- [ ] 119
- [ ] 100
- [ ] 101

## TCP
EstimatedRTT = 100 ms, SampleRTT = 180 ms, α = 0.125. What is the new EstimatedRTT?

- [x] 110 ms
  > 0.875 × 100 + 0.125 × 180 = 87.5 + 22.5.
- [ ] 140 ms
- [ ] 170 ms
- [ ] 122.5 ms

## TCP
EstimatedRTT = 110 ms and DevRTT = 10 ms. What is TCP's timeout interval?

- [x] 150 ms
  > EstimatedRTT + 4 × DevRTT.
- [ ] 120 ms
- [ ] 130 ms
- [ ] 440 ms

## TCP
What triggers TCP fast retransmit?

- [x] Three duplicate ACKs
- [ ] One duplicate ACK
- [ ] A receive window of zero
- [ ] A timer reaching 500 ms

## TCP
Put the TCP handshake in order.

- [x] SYN → SYNACK → ACK
- [ ] SYN → ACK → SYNACK
- [ ] ACK → SYN → SYNACK
- [ ] SYNACK → SYN → ACK

## TCP
The client sends SYN with Seq=x and the server answers with Seq=y. What is the ACK number in the client's third message?

- [x] y + 1
- [ ] x + 1
- [ ] y
- [ ] x + y

## TCP
Why is a two-way handshake not enough?

- [x] A delayed or repeated request can leave a half-open connection at the server
- [ ] Two messages cannot carry both the source port and the destination port
- [ ] The client has no way to learn the server's IP address from one reply
- [ ] Encryption keys can only be agreed on with at least three messages

## Flow & Congestion Control
What is the difference between flow control and congestion control?

- [x] Flow control protects one receiver; congestion control protects the network
- [ ] Flow control protects the network; congestion control protects one receiver
- [ ] Flow control is done by routers; congestion control is done by switches
- [ ] Flow control applies to UDP; congestion control applies to TCP

## Flow & Congestion Control
Which header field does TCP flow control rely on?

- [x] rwnd, the free buffer space the receiver advertises
- [ ] cwnd, the congestion window the sender maintains
- [ ] ssthresh, the threshold that ends slow start
- [ ] MSS, the largest segment that is allowed

## Flow & Congestion Control
What happens to cwnd during slow start?

- [x] It doubles every RTT
- [ ] It grows by 1 MSS every RTT
- [ ] It stays at 1 MSS until the first loss
- [ ] It is halved every RTT

## Flow & Congestion Control
cwnd is 16 MSS when a loss occurs. What happens to ssthresh?

- [x] It is set to 8 MSS
  > Half of cwnd just before the loss.
- [ ] It is set to 1 MSS
- [ ] It is set to 16 MSS
- [ ] It is set to 32 MSS

## Flow & Congestion Control
How do the two loss signals change the sending rate?

- [x] Triple duplicate ACK: cut in half. Timeout: cut to 1 MSS.
- [ ] Triple duplicate ACK: cut to 1 MSS. Timeout: cut in half.
- [ ] Both signals: cut in half, then grow exponentially again.
- [ ] Both signals: keep the rate, then resend the lost data.

## Flow & Congestion Control
What is the idea behind TCP CUBIC?

- [x] After a loss, ramp up quickly towards W_max, then approach it slowly
- [ ] After a loss, ramp up slowly towards W_max, then overshoot it quickly
- [ ] Keep the sending rate constant and let the routers drop what is too much
- [ ] Measure the RTT only, and reduce the rate before any loss can occur

## Flow & Congestion Control
A link of rate R carries 9 TCP connections. A new app opens 10 parallel ones. Roughly what share does it get?

- [x] About R/2
  > 10 of 19 connections.
- [ ] About R/10
- [ ] About R/19
- [ ] About 9R/10

## TLS & QUIC
Which mechanism gives which TLS property?

- [x] Confidentiality: symmetric encryption. Integrity: hashing. Authentication: public key cryptography.
- [ ] Confidentiality: hashing. Integrity: symmetric encryption. Authentication: sequence numbers.
- [ ] Confidentiality: public key cryptography. Integrity: TCP checksum. Authentication: hashing.
- [ ] Confidentiality: nonces. Integrity: public key cryptography. Authentication: symmetric encryption.

## TLS & QUIC
Why does TLS split the byte stream into records?

- [x] So each record carries its own MAC and can be checked on arrival
- [ ] So each record can be sent over a different network path
- [ ] So each record can be encrypted with a new public key
- [ ] So each record fits exactly into one Ethernet frame

## TLS & QUIC
What does giving records a type prevent?

- [x] Truncation attacks, where a forged close ends the connection early
- [ ] Replay attacks, where a recorded request is sent a second time
- [ ] Downgrade attacks, where a weak cipher suite is negotiated
- [ ] Guessing attacks, where the master secret is tried out offline

## TLS & QUIC
What is the drawback of the TLS 1.3 0-RTT handshake?

- [x] The early application data is vulnerable to replay
- [ ] The early application data is sent in cleartext
- [ ] It needs three more round trips than TLS 1.2
- [ ] It only works when no earlier connection exists

## TLS & QUIC
Which statements about QUIC are true?

- [true] It is an application-layer protocol on top of UDP.
- [true] Reliability, congestion control and crypto state are set up in one handshake.
- [true] An error in one stream does not block the others.
- [false] Each stream has its own separate congestion control.
  > Streams have separate reliability and security, but common congestion control.

## Written
In a trace, the client's packet has Seq = 1 and Len = 349 (relative). The server replies with Seq = 1 and Len = 600. What ACK numbers do the server's reply and the client's next ACK carry, and why?

### Answer
The server's reply has ACK = 350: it has received bytes 1 to 349 and expects 350 next.
The client's next ACK has 601: it has received bytes 1 to 600.
ACK numbers always name the next byte expected.

## Written
Explain Go-Back-N and Selective Repeat, and when you would prefer each.

### Answer
**Go-Back-N:** cumulative ACKs and one timer for the oldest packet. On timeout, that packet and all later ones are resent. Simple receiver, but wasteful with many losses.
**Selective Repeat:** each packet is ACKed and timed individually, and only lost ones are resent. The receiver buffers. More complex, but better on lossy or fast links with large windows. The window may be at most half of the sequence number space.

## Written
Describe the TLS 1.3 handshake with 1 RTT.

### Answer
1. The client sends supported cipher suites and its key agreement parameters (Diffie-Hellman).
2. The server chooses a cipher suite, and replies with its key agreement parameters and a signed certificate.
3. The client checks the certificate, derives the key, and can send its request right away.
