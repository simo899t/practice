# General 1: Calculations by AI

## 1.1 Delay & throughput
A 1,500-byte packet is sent over a 50 Mbit/s link. What is the transmission delay? (1 point)

### Answer
$\frac{1{,}500 \cdot 8}{50 \cdot 10^6} = 0.24$ ms
Remember to convert bytes to bits.

## 1.2 Delay & throughput
A fibre is 3,000 km long, and the propagation speed is $2 \cdot 10^8$ m/s. What is the propagation delay? (1 point)

### Answer
$\frac{3 \cdot 10^6}{2 \cdot 10^8} = 0.015$ s = 15 ms

## 1.3 Delay & throughput
> A path has links of 1 Gbit/s, 40 Mbit/s and 300 Mbit/s.

How long does it take to download 100 MB, if delays are ignored? (1 point)

### Answer
20 s. The bottleneck is 40 Mbit/s, and 800 Mbit / 40 Mbit/s = 20 s.

## 1.4 Delay & throughput
> L = 8,000 bits. Host to router: 100 Mbit/s and 200 m. Router to server: 10 Mbit/s and 1,000 km. The propagation speed is $2 \cdot 10^8$ m/s. Processing and queueing are ignored, and the router uses store-and-forward.

How long does it take until the server has the whole packet, and which part dominates? (2 points)

### Answer
**Link 1:** 0.08 ms transmission + 0.001 ms propagation
**Link 2:** 0.8 ms transmission + 5 ms propagation
**Total: 5.881 ms.** Propagation on the long link dominates.

## 2.1 TCP
> A 1 Gbit/s link has RTT = 20 ms, and packets are 10,000 bits.

How many packets must be sent in a pipeline for close to full utilisation? (1 point)

### Answer
About 2,000. One packet takes 0.01 ms to send, and $(20 + 0.01)/0.01 \approx 2{,}001$.

## 2.2 TCP
> EstimatedRTT = 80 ms, DevRTT = 8 ms, α = 0.125 and β = 0.25. A new SampleRTT of 120 ms arrives. Compute EstimatedRTT first.

Find the new EstimatedRTT, DevRTT and timeout interval. (2 points)

### Answer
EstimatedRTT = 0.875 × 80 + 0.125 × 120 = **85 ms**
DevRTT = 0.75 × 8 + 0.25 × |120 − 85| = **14.75 ms**
Timeout = 85 + 4 × 14.75 = **144 ms**

## 2.3 TCP
cwnd starts at 1 MSS in slow start, and nothing is lost. What is cwnd after 5 RTTs? (1 point)

### Answer
$2^5 = 32$ MSS, as it doubles every RTT.

## 2.4 TCP
TCP Reno is in congestion avoidance with cwnd = 24 MSS and gets three duplicate ACKs. What is cwnd right after, and one RTT later without further loss? (1 point)

### Answer
12 MSS, and then 13 MSS.
Halved after the loss, and then plus 1 MSS per RTT.

## 2.5 TCP
> A segment has Seq = 4001 and carries 1,200 bytes. The next segment from the same sender carries 800 bytes.

What is the sequence number of the second segment, and which ACK number confirms both? (1 point)

### Answer
Seq = 5201, and ACK = 6001.

## 3.1 Headers & subnets
> An Ethernet frame is 666 bytes. The headers are 14 bytes (Ethernet), 20 bytes (IP) and 32 bytes (TCP).

How much application data does it carry? What does the Total Length field in the IP header say? (2 points)

### Answer
**Application data:** 666 − 14 − 20 − 32 = 600 bytes.
**Total Length:** 666 − 14 = 652 bytes, as it does not include the Ethernet header.

## 3.2 Headers & subnets
How many usable addresses does 192.168.10.0/27 have? (1 point)

### Answer
$2^{5} - 2 = 30$

## 3.3 Headers & subnets
Are 10.0.0.70 and 10.0.0.120 in the same /26 subnet? What about 10.0.0.130? (1 point)

### Answer
10.0.0.70 and 10.0.0.120 are: the subnet covers .64 to .127. 10.0.0.130 is in the next one (.128 to .191).

## 4.1 Passwords & keys
Passwords have 8 to 10 characters from upper and lower case letters. Give the formula for the theoretical password space with values set in. (1 point)

### Answer
$P = 52^8 + 52^9 + 52^{10}$

## 4.2 Passwords & keys
An attacker tests 10 billion hashes per second. How long does it take to try all 8-digit PINs? (1 point)

### Answer
$\frac{10^8}{10^{10}} = 0.01$ s

## 4.3 Passwords & keys
How many symmetric keys do 25 people need to communicate confidentially in pairs? (1 point)

### Answer
$\frac{25 \cdot 24}{2} = 300$

## 4.4 Passwords & keys
Decrypt 0111 with the One-Time Pad key 1101. (1 point)

### Answer
0111 ⊕ 1101 = 1010

## 5.1 Risk, privacy & usability
> A break-in has a probability of 5% per year and costs 2 million kr. An alarm costs 40,000 kr. per year and lowers the probability to 2%.

Is the alarm worth it? Show the calculation. (1 point)

### Answer
Yes. The risk falls from 100,000 kr. to 40,000 kr., i.e. by 60,000 kr., which is more than the 40,000 kr. it costs.

## 5.2 Risk, privacy & usability
In an anonymised dataset, the groups with equal quasi-identifiers have the sizes 7, 4, 9 and 5. What is k, and what is the highest individual risk of reidentification? (1 point)

### Answer
k = 4, and the risk is 1/4. The smallest group decides.

## 5.3 Risk, privacy & usability
In a usability test, 40 participants make 60 attempts in total, of which 45 succeed. What is the success rate? (1 point)

### Answer
45/60 = 75%. Attempts are counted, not participants.
