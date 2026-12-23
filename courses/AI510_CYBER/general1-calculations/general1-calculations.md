# General 1: Calculations by AI

## Networks
A 1,500-byte packet is sent over a 50 Mbit/s link. What is the transmission delay?

- [x] 0.24 ms
  > 12,000 bits / 50 × 10⁶ bit/s. Remember to convert bytes to bits.
- [ ] 0.03 ms
- [ ] 2.4 ms
- [ ] 30 ms

## Networks
A fibre is 3,000 km long, with a propagation speed of 2 × 10⁸ m/s. What is the propagation delay?

- [x] 15 ms
- [ ] 1.5 ms
- [ ] 150 ms
- [ ] 6 ms

## Networks
The path from server to client has links of 1 Gbit/s, 40 Mbit/s and 300 Mbit/s. How long does it take to download 100 MB, ignoring delays?

- [x] 20 s
  > 800 Mbit / 40 Mbit/s.
- [ ] 2.5 s
- [ ] 0.8 s
- [ ] 200 s

## Networks
A 1 Gbit/s link has RTT = 20 ms, and packets are 10,000 bits. How large a window is needed for close to full utilisation?

- [x] About 2,000 packets
  > One packet takes 0.01 ms, and (20 + 0.01) / 0.01 ≈ 2,001.
- [ ] About 200 packets
- [ ] About 20 packets
- [ ] About 20,000 packets

## Networks
How many usable addresses does 192.168.10.0/27 have?

- [x] 30
  > $2^5 - 2$
- [ ] 32
- [ ] 62
- [ ] 14

## Networks
Which address is in the same /26 subnet as 10.0.0.70?

- [x] 10.0.0.120
  > The subnet covers .64 to .127.
- [ ] 10.0.0.60
- [ ] 10.0.0.130
- [ ] 10.0.0.200

## Networks
Your company needs a subnet with at least 100 usable addresses. What is the smallest that is enough?

- [x] /25
  > 126 usable. A /26 has only 62.
- [ ] /24
- [ ] /26
- [ ] /27

## Networks
An Ethernet frame is 666 bytes. The headers are 14 bytes of Ethernet, 20 bytes of IP and 32 bytes of TCP. How much application data is there?

- [x] 600 bytes
  > The same numbers as in the mock exam's trace.
- [ ] 634 bytes
- [ ] 652 bytes
- [ ] 612 bytes

## Networks
TCP Reno in congestion avoidance has cwnd = 24 MSS and gets three duplicate ACKs. What is cwnd afterwards, and one RTT later without loss?

- [x] 12, then 13 MSS
- [ ] 1, then 2 MSS
- [ ] 12, then 24 MSS
- [ ] 23, then 24 MSS

## Networks
cwnd starts at 1 MSS in slow start, without losses. What is cwnd after 5 RTTs?

- [x] 32 MSS
  > $2^5$
- [ ] 5 MSS
- [ ] 6 MSS
- [ ] 16 MSS

## Security & Privacy
A PIN consists of exactly 6 digits. How large is the theoretical password space?

- [x] 1,000,000
- [ ] 100,000
- [ ] 10,000,000
- [ ] 720

## Security & Privacy
Passwords have 8 to 10 characters from upper and lower case letters. Which formula gives the size of the space?

- [x] $52^8 + 52^9 + 52^{10}$
- [ ] $52^{8+9+10}$
- [ ] $26^8 + 26^9 + 26^{10}$
- [ ] $(8 + 9 + 10)^{52}$

## Security & Privacy
An attacker tests 10 billion hashes per second. How long does it take to try all 8-digit PINs?

- [x] 0.01 s
  > $10^8 / 10^{10}$
- [ ] 1 s
- [ ] 10 s
- [ ] 100 s

## Security & Privacy
Decrypt 0111 with the One-Time Pad key 1101.

- [x] 1010
- [ ] 0101
- [ ] 1111
- [ ] 0010

## Security & Privacy
How many symmetric keys do 25 people need for confidential pairwise communication?

- [x] 300
  > 25 · 24 / 2
- [ ] 25
- [ ] 600
- [ ] 625

## Security & Privacy
A break-in has a 5% probability per year and costs 2 million kr. An alarm costs 40,000 kr. per year and lowers the probability to 2%. Is it worth it?

- [x] Yes: the risk falls by 60,000 kr., which is more than it costs
  > 100,000 − 40,000 = 60,000.
- [ ] No: the remaining risk of 40,000 kr. equals the cost of the alarm
- [ ] No: the risk falls by only 3 percentage points, which is too little
- [ ] Yes: the alarm removes the full risk of 100,000 kr. for only 40,000 kr.

## Security & Privacy
In a k-anonymous dataset, the group sizes are 7, 4, 9 and 5. What are k and the highest individual risk?

- [x] k = 4 and 1/4
- [ ] k = 9 and 1/9
- [ ] k = 5 and 1/5
- [ ] k = 25 and 1/25

## Security & Privacy
In a usability test, 40 participants make 60 attempts in total. 45 attempts succeed. What is the success rate?

- [x] 75%
  > 45/60. Attempts are counted, not participants.
- [ ] 112.5%
- [ ] 67%
- [ ] 25%

## Written
> L = 8,000 bits. Host → router: 100 Mbit/s and 200 m. Router → server: 10 Mbit/s and 1,000 km. Propagation speed 2 × 10⁸ m/s. Processing and queueing are negligible, and the router uses store-and-forward.

How long does it take from when the host starts sending until the server has the whole packet? Which part dominates?

### Answer
Link 1: transmission 8,000 / 10⁸ = 0.08 ms, propagation 200 / (2 × 10⁸) = 0.001 ms
Link 2: transmission 8,000 / 10⁷ = 0.8 ms, propagation 10⁶ / (2 × 10⁸) = 5 ms
**Total: 5.881 ms.** Propagation on the long link dominates.

## Written
> EstimatedRTT = 80 ms, DevRTT = 8 ms, α = 0.125, β = 0.25. A new SampleRTT of 120 ms arrives. Compute EstimatedRTT first.

Find the new EstimatedRTT, DevRTT and timeout interval.

### Answer
EstimatedRTT = 0.875 × 80 + 0.125 × 120 = **85 ms**
DevRTT = 0.75 × 8 + 0.25 × |120 − 85| = 6 + 8.75 = **14.75 ms**
Timeout = 85 + 4 × 14.75 = **144 ms**
