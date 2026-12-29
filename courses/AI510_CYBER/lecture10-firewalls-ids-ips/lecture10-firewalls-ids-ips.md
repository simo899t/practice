# Lecture 10: Firewalls, IDS & IPS by AI

## 1.1 Port scan trace
> ![](assets/trace.png)

What is the host 198.51.100.77 doing, and which stage of the cyber kill chain does it represent? (1 point)

### Answer
A port scan: it sends a SYN to one port after the other to find out which services are running. The stage is Reconnaissance.

## 1.2 Port scan trace
> ![](assets/trace.png)

Which ports are open on 10.4.0.15? Explain how you know. (2 points)

### Answer
**22 (SSH) and 443 (HTTPS).** They answer with SYN, ACK (packets 4 and 13).
The closed ports 21, 23, 25 and 80 answer with RST, ACK.

## 1.3 Port scan trace
> ![](assets/trace.png)

Is a complete TCP connection ever established? Explain. (1 point)

### Answer
No. The scanner answers the SYN, ACK with RST instead of ACK, so the three-way handshake is never completed.

## 1.4 Port scan trace
> ![](assets/trace.png)

A stateless filter blocks all incoming TCP segments with ACK = 0. Which of the scanner's packets does it stop, and can internal clients still connect to external servers? (2 points)

### Answer
It stops all the **SYN** packets, so the scan does not work (the RST packets are then never sent).
Internal clients can still connect: the external server's replies have ACK = 1 and are let in.

## 1.5 Port scan trace
> ![](assets/trace.png)

Write an ACL firewall rule that blocks all TCP traffic from the scanner to the internal network 10.4.0.0/16. (1 point)

### Answer
**In:** deny | src 198.51.100.77 | dst 10.4.0.0/16 | TCP | src port any | dst port any | flag any

## 2.1 Firewalls
> The internal network is 106.45.221.0/24, and the firewall is stateful.

Write the ACL entries that let internal clients use HTTPS on external servers and block everything else. (2 points)

### Answer
**Out:** allow | src 106.45.221.0/24 | dst outside of 106.45.221.0/24 | TCP | src port >1023 | dst port 443 | flag any
**In:** allow | src outside of 106.45.221.0/24 | dst 106.45.221.0/24 | TCP | src port 443 | dst port >1023 | flag ACK | check connection
**Last:** deny | all | all | all | all | all | all

## 2.2 Firewalls
> ACL from top to bottom: (1) allow | any → 10.1.1.10 | TCP | dst port 443. (2) deny | any → 10.1.1.0/24 | all. (3) allow | 10.1.1.0/24 → any | TCP. (4) deny | all. The filter is stateless.

What happens to a) a packet from outside to 10.1.1.10 port 443, b) a packet from outside to 10.1.1.10 port 22, c) a packet from 10.1.1.20 to an external web server, and d) the web server's reply? (2 points)

### Answer
a) Allowed by rule 1
b) Dropped by rule 2
c) Allowed by rule 3
d) Dropped by rule 2, so internal clients never get replies

## 2.3 Firewalls
> A packet arrives with source port 80 and the ACK bit set, but nobody inside has opened a connection.

What does a stateless and what does a stateful packet filter do with it? (1 point)

### Answer
The stateless filter may let it in, as it looks like a reply. The stateful filter drops it, because it does not belong to any known connection.

## 2.4 Firewalls
Why does an access control list usually end with a rule that denies everything? (1 point)

### Answer
Only traffic that has been explicitly allowed gets through. If something was forgotten, it is blocked rather than let in.

## 2.5 Firewalls
Why are host-based and network-based firewalls used together? (1 point)

### Answer
Layered security. The network firewall protects everything behind it. If it is bypassed, or the threat comes from inside, the host's own firewall is the next layer.

## 2.6 Firewalls
What is the core of zero trust? (1 point)

### Answer
No device or user is trusted just because it is on the internal network. Every access is checked.

## 3.1 IDS & IPS
What is the difference between an IDS and an IPS? (1 point)

### Answer
An IDS detects and warns. An IPS also tries to stop the activity, e.g. by dropping packets.

## 3.2 IDS & IPS
What is the difference between signature detection and anomaly detection? Give one weakness of each. (2 points)

### Answer
**Signature detection** compares traffic with known attack patterns. Weakness: it misses new attacks.
**Anomaly detection** looks for deviations from normal behaviour. Weakness: more false alarms, as unusual is not always malicious.

## 3.3 IDS & IPS
Why are false positives and false negatives both a problem? (1 point)

### Answer
**False positives** waste time and lead to real alarms being ignored.
**False negatives** are attacks that nobody notices.

## 3.4 IDS & IPS
What is deep packet inspection, and what does it take to use it on HTTPS traffic? (1 point)

### Answer
Examining the contents of packets, not just the headers. For HTTPS, the organisation must decrypt the traffic as a man-in-the-middle, with its own root certificate on the hosts. This is a cost to privacy.

## 3.5 IDS & IPS
What is a honeypot, and why is every contact with it suspicious? (1 point)

### Answer
A decoy system with made-up data. Legitimate users have no reason to use it, so anyone who does is likely an attacker.
