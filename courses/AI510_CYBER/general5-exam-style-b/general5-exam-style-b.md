# Practice Exam B by AI

## 1.1 DNS trace
> ![](assets/trace-dns.png)

The selected packet includes a DNS message. What type of message is it, and is it sent by the client or the server? Explain how you know. (1 point)

### Answer
A DNS **response**, sent by the server.
Where to look: "Domain Name System (response)", and the source port is 53, the DNS server port.

## 1.2 DNS trace
> ![](assets/trace-dns.png)

Which hostname did the client ask for, and which IP address does it end up with? (1 point)

### Answer
It asked for mail.students.example and gets 203.0.113.25.

## 1.3 DNS trace
> ![](assets/trace-dns.png)

The response has two answer records of different types. What does each of them tell the client? (2 points)

### Answer
**CNAME:** mail.students.example is an alias for the canonical name webmail.example.
**A:** webmail.example has the IPv4 address 203.0.113.25.

## 1.4 DNS trace
> ![](assets/trace-dns.png)

For how long may the client cache the IP address? (1 point)

### Answer
60 seconds
Where to look: Time to live of the A record. The 300 seconds belong to the CNAME record. This is not the same TTL as in the IP header.

## 1.5 DNS trace
> ![](assets/trace-dns.png)

Which packet contains the query that belongs to the selected response? Which field connects the two? (1 point)

### Answer
Packet 1. The two have the same transaction ID, 0x3e9c.
Packet 2 has another ID (0x51d0) and asks for an IPv6 address (AAAA).

## 1.6 DNS trace
> ![](assets/trace-dns.png)

What is the size of the complete DNS message in the selected packet? (1 point)

### Answer
120 bytes
Where to look: UDP payload. Check: UDP length 128 − 8 bytes of header = 120.

## 2.1 Transport layer
> ![](assets/trace-dns.png)

Which transport layer protocol is used in this trace, and why does it suit DNS? (1 point)

### Answer
UDP. A query and its response each fit in a single small message, so DNS avoids the delay of setting up a connection first. If a message is lost, the client simply asks again.

## 2.2 Transport layer
> ![](assets/trace-tcp.png)

Which application layer protocol do the ports suggest, and which side is the server? (1 point)

### Answer
HTTPS, since port 443 is used. The server is 203.0.113.25.

## 2.3 Transport layer
> ![](assets/trace-tcp.png)

Considering the acknowledgement number of the selected TCP packet, how many bytes has the client received in order, and which byte does it expect next? (1 point)

### Answer
It has received 1460 bytes in order, and expects byte 1461 next.

## 2.4 Transport layer
> ![](assets/trace-tcp.png)

Which sequence number did the lost segment have, and how can you tell? (2 points)

### Answer
**1461**. Packet 5 holds bytes 1-1460, but the next segment to arrive (packet 7) starts at 2921, so bytes 1461-2920 are missing.
The client also keeps sending ACK 1461.

## 2.5 Transport layer
> ![](assets/trace-tcp.png)

Why does the client send the same acknowledgement number in packets 6, 8, 10 and 12, although it keeps receiving data? (1 point)

### Answer
TCP uses cumulative ACKs: the number is always the next byte missing in order. Segments that arrive after the gap cannot raise it, and each of them triggers a duplicate ACK.

## 2.6 Transport layer
> ![](assets/trace-tcp.png)

What does the server do in packet 13, and what made it react? (1 point)

### Answer
It retransmits the lost segment (Seq = 1461). It reacts to three duplicate ACKs without waiting for the timer to run out: **fast retransmit**.

## 2.7 Transport layer
> ![](assets/trace-tcp.png)

The acknowledgement number jumps to 7301 in packet 14. Explain why. (1 point)

### Answer
The gap is now filled. The client had already buffered the later segments (2921-7300), so everything up to byte 7300 is received in order, and it expects 7301 next.
Check: 5 segments × 1460 bytes = 7300.

## 3.1 Network & link layer
> ![](assets/trace-dns.png)

What is the source MAC address? (1 point)

### Answer
c6:70:1f:3a:e8:02

## 3.2 Network & link layer
> ![](assets/trace-dns.png)

The client is on the network 172.16.4.0/24. Does the source MAC address belong to the DNS server? Explain in 1-2 sentences. (1 point)

### Answer
No. The DNS server 198.51.100.53 is outside the client's network, so the frame comes from the local router (gateway), which put its own MAC address on it.

## 3.3 Network & link layer
> ![](assets/trace-dns.png)

Assume that the DNS server sent the packet with a Time to Live of 64. How many routers has it passed? (1 point)

### Answer
7, because 64 − 57 = 7 and every router lowers the TTL by 1.

## 4.1 Software-defined networking
> Flow table of a switch: ![](assets/flow-table.png)

What happens to each of the following packets? a) From 10.1.4.7 to 10.3.0.5, TCP port 22. b) From 10.1.4.7 to 10.3.0.5, TCP port 443. c) From 10.2.0.9 to 10.3.0.5, TCP port 22. (2 points)

### Answer
a) Dropped (priority 300)
b) Sent out on port 3 (priority 200)
c) Sent out on port 2 (priority 100). The first two entries only match sources in 10.1.0.0/16.
When several entries match, the one with the highest priority is used.

## 4.2 Software-defined networking
> Flow table of a switch: ![](assets/flow-table.png)

What happens to a packet from 10.2.0.9 to 10.9.0.1, and what can the controller do as a result? (1 point)

### Answer
Only the last entry matches, so the packet is sent to the controller. The controller can decide on a route and install new entries in the switches, so later packets are forwarded directly.

## 5.1 User authentication
> In a graphical recognition-based scheme, the user picks one face out of 9 in each of 4 rounds. The faces are assigned at random.

What is the size of the theoretical password space? It is sufficient to give the formula with values set in. (1 point)

### Answer
$P = 9^4$
In each of the 4 rounds, 1 of 9 images is chosen: $|A|^l$ with $|A| = 9$ and $l = 4$.

## 5.2 User authentication
> In a graphical recognition-based scheme, the user picks one face out of 9 in each of 4 rounds. The faces are assigned at random.

Is the theoretical password space larger or smaller than that of a 4-digit PIN? Explain in 1-2 sentences. (1 point)

### Answer
Smaller, since $9^4 < 10^4$. In practice the difference can go the other way, as the faces are assigned at random while people choose predictable PINs.

## 5.3 User authentication
A service asks for a password and then for the answer to a security question. Is this two-factor authentication? Explain in one sentence. (1 point)

### Answer
No, because both are something you know, and two-factor authentication requires two *different* factors, such as knowledge and possession.

## 5.4 User authentication
Why should passwords be hashed with a unique salt per user? (1 point)

### Answer
Equal passwords then get different hashes, so precomputed tables do not work and the attacker has to attack each user separately.
Note: the salt does not make it harder to guess one single user's password. A slow hash function does that.

## 6.1 Human factors
Employees must change their password every month. Many write it on a note under the keyboard. Your boss says that the employees are the problem. Do you agree? Explain in 2-4 sentences. (2 points)

### Answer
No. The policy asks for more than people can manage next to their actual work, so writing the password down is an understandable way of coping. Forced changes also give little security, because people choose predictable variations. The policy should be changed: no regular expiry, a check against leaked passwords and support for password managers.

## 6.2 Human factors
An employee opens the attachment of a phishing e-mail. The malware uses a flaw in the PDF reader to run its code. Which stage of the cyber kill chain is this? (1 point)

### Answer
Exploitation
The e-mail itself was Delivery. Settling in on the machine afterwards is Installation.

## 6.3 Human factors
In a simulated phishing campaign, the click rate falls from 20% to 10% between two rounds. Give two reasons why this does not necessarily mean that the employees have become better at spotting phishing. (1 point)

### Answer
1. The second e-mail may have been easier to spot, or less relevant to the employees.
2. Colleagues may have warned each other, or fewer people were at work that day.
Also valid: the employees recognise the simulation rather than real phishing.

## 7.1 Privacy
> Original dataset: ![](assets/table1-original.png)
> Released version: ![](assets/table2-released.png)

Which techniques were applied to create the released version? Which of them is perturbative? (2 points)

### Answer
**Pseudonymisation:** the names are replaced by IDs.
**Adding noise:** the salaries are changed by small amounts. This is the perturbative one, as the values are no longer true.

## 7.2 Privacy
> Released version: ![](assets/table2-released.png)

Department and gender are the quasi-identifiers. Which level of k-anonymity is reached in the released version? (1 point)

### Answer
k = 1
The only woman in IT and the only man in HR are both unique.
All groups: Sales/F: 3, Sales/M: 3, IT/M: 4, IT/F: 1, HR/F: 2, HR/M: 1.

## 7.3 Privacy
> Released version: ![](assets/table2-released.png)

What modification is necessary to achieve 3-anonymity, if only non-perturbative methods are to be used? (2 points)

### Answer
Suppress the gender for all entries in IT and HR.
The groups are then Sales/F: 3, Sales/M: 3, IT/\*: 5, HR/\*: 3, so k = 3.
Suppressing the gender in the whole table also works, but loses more information.

## 7.4 Privacy
> Released version: ![](assets/table2-released.png)

The company keeps a list that links the IDs to the names. Is the released dataset anonymous for the company? Explain in one sentence. (1 point)

### Answer
No, it is only pseudonymised, because the list makes it possible to identify the persons again, so it is still personal data under the GDPR.

## 8.1 Firewalls, IDS & IPS
The IDS shows that one external host sends TCP SYN packets to ports 1-1024 on a server within a few seconds. What is happening, and which stage of the cyber kill chain does it represent? (1 point)

### Answer
A port scan, where the attacker looks for open ports and services. The stage is Reconnaissance.

## 8.2 Firewalls, IDS & IPS
The scan comes from 198.18.7.0/24, and the internal network is 10.4.0.0/16. Write an ACL firewall rule that blocks all TCP traffic from this range. (1 point)

### Answer
**In:** deny | src 198.18.7.0/24 | dst 10.4.0.0/16 | TCP | src port any | dst port any | flag any
The rule must stand above any rule that would allow the traffic.

## 8.3 Firewalls, IDS & IPS
What is the difference between an IDS and an IPS? Give one disadvantage of using an IPS. (1 point)

### Answer
An IDS detects suspicious traffic and raises an alarm, while an IPS sits in the path of the traffic and can also block it.
**Disadvantage:** a false positive blocks legitimate traffic. It can also slow down the network.

## 8.4 Firewalls, IDS & IPS
Would a signature-based IDS detect a completely new attack? Explain in one sentence. (1 point)

### Answer
Most likely not, because it only recognises known patterns, while an anomaly-based IDS has a chance, as it looks for deviations from normal traffic.
