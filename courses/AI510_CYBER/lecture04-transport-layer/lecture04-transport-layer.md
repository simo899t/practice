# Lecture 4: Transport Layer by AI

## 1.1 TCP trace
> ![](assets/trace.png)

Which side sent the selected packet, the client or the server? Explain how you know. (1 point)

### Answer
The server. The source port is 443 (HTTPS), and the other side opened the connection with SYN in packet 1.

## 1.2 TCP trace
> ![](assets/trace.png)

Considering the acknowledgement number of the selected packet, how many bytes of data has the server received? (1 point)

### Answer
120 bytes. The ACK number 121 is the next byte it expects.

## 1.3 TCP trace
> ![](assets/trace.png)

Explain the acknowledgement number in packet 6. (1 point)

### Answer
1001: the client has received bytes 1-1000 (Seq 1 + Len 1000) and expects byte 1001 next.

## 1.4 TCP trace
> ![](assets/trace.png)

What does the value 29200 in the Window field tell the client? (1 point)

### Answer
That the server has 29,200 bytes free in its receive buffer. The client may not have more than that unacknowledged. This is flow control.

## 1.5 TCP trace
> ![](assets/trace.png)

Which side closes the connection first, and in which packet? (1 point)

### Answer
The client, in packet 7 (FIN, ACK). The server closes its side in packet 8.

## 1.6 TCP trace
> ![](assets/trace.png)

Packet 7 carries no data and has Seq = 121. Why does the server acknowledge it with 122? (1 point)

### Answer
FIN uses up one sequence number, just like SYN does.

## 2.1 UDP & demultiplexing
Which four fields make up the UDP header, and how long is it? (1 point)

### Answer
Source port, destination port, length and checksum. 4 × 2 = 8 bytes.

## 2.2 UDP & demultiplexing
> Two clients on different hosts send to the same port on the same server.

Do their segments end up in the same socket with a) UDP and b) TCP? Explain. (2 points)

### Answer
a) **Yes.** UDP only uses the destination port (and IP address) to find the socket.
b) **No.** TCP uses source IP, source port, destination IP and destination port, so each connection has its own socket.

## 2.3 UDP & demultiplexing
The checksum of a UDP segment matches. Is the segment certainly free of errors? Explain in one sentence. (1 point)

### Answer
No, several bit flips can cancel each other out, so the sum is still the same.

## 3.1 Reliable data transfer
Which mechanism is needed to handle each of the following? a) Bit errors. b) Duplicates. c) Lost packets. (1 point)

### Answer
a) Checksum, together with ACKs and retransmission
b) Sequence numbers
c) A timer

## 3.2 Reliable data transfer
> A 1 Gbit/s link has RTT = 30 ms, and packets are 8,000 bits.

What is the utilisation with stop-and-wait? Give the formula with values set in. How can it be improved? (2 points)

### Answer
$U = \frac{L/R}{RTT + L/R} = \frac{0.008}{30 + 0.008} \approx 0.00027$
Pipelining: send several packets before waiting for an ACK. With 3 packets, the utilisation triples.

## 3.3 Reliable data transfer
> The window size is 4. Packets 0 and 1 have been received, packet 2 is lost, and packets 3, 4 and 5 arrive.

What does the receiver send for packets 3, 4 and 5 with a) Go-Back-N and b) Selective Repeat? What is retransmitted on timeout? (2 points)

### Answer
a) **Go-Back-N:** ACK 1 three times. Packets 2, 3, 4 and 5 are retransmitted.
b) **Selective Repeat:** ACK 3, ACK 4 and ACK 5, and the packets are buffered. Only packet 2 is retransmitted.

## 4.1 TCP
EstimatedRTT = 100 ms, SampleRTT = 180 ms and α = 0.125. What is the new EstimatedRTT? (1 point)

### Answer
$0.875 \cdot 100 + 0.125 \cdot 180 = 110$ ms

## 4.2 TCP
Why is a two-way handshake not enough to set up a connection? (1 point)

### Answer
The server cannot know if its reply arrived, or if the request was an old, delayed one. It could then end up with a half-open connection that no client is using.

## 4.3 TCP
What is the difference between flow control and congestion control? (1 point)

### Answer
Flow control protects the receiver from being overwhelmed (rwnd). Congestion control protects the network (cwnd).

## 4.4 TCP
> TCP Reno has cwnd = 16 MSS when a loss is detected.

What happens to ssthresh, and what is the new sending rate if the loss was detected by a) three duplicate ACKs and b) a timeout? (2 points)

### Answer
ssthresh is set to 8 MSS in both cases.
a) cwnd is cut in half, to about 8 MSS.
b) cwnd is cut to 1 MSS, and slow start begins again.
A timeout is a sign of worse congestion, as not even duplicate ACKs get through.

## 5.1 TLS & QUIC
Describe the TLS 1.3 handshake with 1 RTT. (2 points)

### Answer
1. The client sends its cipher suites and its Diffie-Hellman parameters.
2. The server chooses a cipher suite and replies with its own parameters and a signed certificate.
3. The client checks the certificate, derives the key and can send its request right away.

## 5.2 TLS & QUIC
What is the drawback of the 0-RTT handshake in TLS 1.3? (1 point)

### Answer
The early data can be replayed by an attacker, so it should only be used for requests that do no harm if they are repeated.

## 5.3 TLS & QUIC
Give two advantages of QUIC over TCP with TLS. (1 point)

### Answer
1. Connection, reliability and encryption are set up in a single handshake.
2. A lost packet in one stream does not block the other streams.
