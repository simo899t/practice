# Practice Exam A by AI

## 1.1 HTTP trace
> ![](assets/trace-http.png)

Is the selected packet an HTTP request or an HTTP response? Explain how you know. (1 point)

### Answer
A **request**, from client to server.
Where to look: it starts with a method (GET), and the destination port is 80, the HTTP server port.

## 1.2 HTTP trace
> ![](assets/trace-http.png)

Which file is requested in the selected packet, and from which website? (1 point)

### Answer
/opening-hours.html from www.library.example
Where to look: the GET line and the Host header, or the Full request URI.

## 1.3 HTTP trace
> ![](assets/trace-http.png)

Which operating system and browser does the client seem to use? (1 point)

### Answer
Ubuntu (Linux) and Firefox
Where to look: the User-Agent header. It says something about the client, while a Server header says something about the server.

## 1.4 HTTP trace
> ![](assets/trace-http.png)

What is the response code to the selected request? What does it mean? (1 point)

### Answer
304 Not Modified. The page has not changed since the given time, so the server does not send it again and the browser uses its cached copy.
Where to look: packet 9.

## 1.5 HTTP trace
> ![](assets/trace-http.png)

Which header in the selected packet makes the response code in packet 9 possible? (1 point)

### Answer
If-Modified-Since: Mon, 07 Dec 2026 08:15:00 GMT
It also shows that the browser already has a copy of the page (conditional GET).

## 1.6 HTTP trace
> ![](assets/trace-http.png)

Was a new TCP connection opened to fetch /style.css? Explain how you know. (1 point)

### Answer
No. There is no new handshake (SYN) before packet 10, so the same connection is reused.
This is persistent HTTP, the default in HTTP/1.1 (see Connection: keep-alive).

## 1.7 HTTP trace
> ![](assets/trace-http.png)

Could someone who captures the traffic on its way to the server read which page is requested? Explain in one sentence. (1 point)

### Answer
Yes, because it is plain HTTP on port 80 without TLS, so both headers and content are unencrypted.

## 2.1 Transport layer
> ![](assets/trace-http.png)

Which packets in the trace establish the TCP connection, and what is this procedure called? (1 point)

### Answer
Packets 5, 6 and 7 (SYN; SYN, ACK; ACK): the three-way handshake.

## 2.2 Transport layer
> ![](assets/trace-http.png)

What is the source port in the selected packet? (1 point)

### Answer
49822

## 2.3 Transport layer
> ![](assets/trace-http.png)

How much data was transmitted in the selected TCP segment? (1 point)

### Answer
263 bytes
Where to look: TCP Segment Len, not the frame's 317 bytes.

## 2.4 Transport layer
> ![](assets/trace-http.png)

Which acknowledgement number will the server send once it has received the selected segment? (1 point)

### Answer
264
Why: Seq 1 + Len 263 = 264, the next byte the server expects.

## 2.5 Transport layer
> ![](assets/trace-http.png)

Considering the acknowledgement number of the selected packet, how much HTTP data has the client received from the server so far? (1 point)

### Answer
None (0 bytes). The ACK number is 1, so the client is still waiting for the first byte.
Why 1 and not 0: the SYN uses up one sequence number.

## 3.1 Network & link layer
> ![](assets/trace-network-link.png)

What is the destination IP address? (1 point)

### Answer
203.0.113.80

## 3.2 Network & link layer
> ![](assets/trace-network-link.png)

Does the web server see 192.168.1.23 as the source address when the packet arrives? Explain in 1-2 sentences. (1 point)

### Answer
No. 192.168.1.23 is a private address that is not routed on the Internet, so the NAT router replaces it with its own public address (and usually the source port too).

## 3.3 Network & link layer
> ![](assets/trace-network-link.png)

What is the destination MAC address, and which device does it belong to? (2 points)

### Answer
e6:8d:8c:51:a0:3f. It belongs to the **default gateway** 192.168.1.1, not to the web server.
Where to look: packet 2 gives this MAC address for 192.168.1.1. MAC addresses only apply on the local link.

## 3.4 Network & link layer
> ![](assets/trace-network-link.png)

To which MAC address was packet 1 sent, and why? (1 point)

### Answer
To the broadcast address ff:ff:ff:ff:ff:ff, because the client does not yet know the gateway's MAC address and has to ask everyone on the local network.

## 3.5 Network & link layer
> ![](assets/trace-network-link.png)

Which value will the Time to Live field have when the packet leaves the first router? (1 point)

### Answer
63
Every router lowers it by 1. At 0 the packet is dropped, so it cannot circulate forever.

## 4.1 Software-defined networking
> ![](assets/sdn-network.png)

The blue flow goes from subnet 10.1.0.0/24 to subnet 10.6.0.0/24, and the orange flow from subnet 10.2.0.0/24 to the same destination. The red numbers are port numbers. What are the match-plus-action flow table entries needed in r3, r4, r5 and r6? (2 points)

### Answer
**r3:** src 10.1.0.0/24, dst 10.6.0.0/24 → forward(3)
**r3:** src 10.2.0.0/24, dst 10.6.0.0/24 → forward(4)
**r4:** src 10.1.0.0/24, dst 10.6.0.0/24 → forward(2)
**r5:** src 10.2.0.0/24, dst 10.6.0.0/24 → forward(2)
**r6:** dst 10.6.0.0/24 → forward(1)
r3 must match on the source, as both flows have the same destination. In r6 one entry is enough, but one per flow is also correct.

## 4.2 Software-defined networking
> ![](assets/sdn-network.png)

The link between r4 and r6 fails. Which entries must the controller change or add so that the blue flow takes the same route as the orange one from r3? (1 point)

### Answer
**r3 (change):** src 10.1.0.0/24, dst 10.6.0.0/24 → forward(4)
**r5 (add):** src 10.1.0.0/24, dst 10.6.0.0/24 → forward(2)
r6 needs no change if it only matches on the destination.

## 5.1 User authentication
> Password policy for an online service:
> • Your password must be at least 12 characters long
> • It must contain an upper case letter, a lower case letter, a digit and a special character
> • After 10 wrong attempts you must wait 15 minutes

Based on evidence from research that was discussed in the lecture, what are good, what are bad aspects of this password policy? (2 points)

### Answer
**Good:** a minimum length of 12, and the limit on attempts, which slows down online guessing.
**Bad:** the required character types. They annoy users and lead to predictable patterns such as Password123!.
What is missing: a blocklist of common and leaked passwords.

## 5.2 User authentication
> A phone can be unlocked with a PIN of 4, 5 or 6 digits. All PINs are allowed.

What is the size of the theoretical password space? It is sufficient to give the formula with values set in. (1 point)

### Answer
$P = 10^4 + 10^5 + 10^6$
In general $P = \sum_{l \in \{4,5,6\}} 10^l$, as each position has the 10 digits to choose from.

## 5.3 User authentication
Is the practical password space of user-chosen PINs as large as the theoretical one? Explain in 1-2 sentences. (1 point)

### Answer
No, it is much smaller. People choose predictable PINs such as 1234, birth years and patterns on the keypad, so an attacker tries those first.

## 6.1 Human factors
Which stage of the cyber kill chain does each of the following correspond to? a) The attacker finds out on LinkedIn who works in the finance department. b) An e-mail with an infected attachment is sent to one of them. c) The attacker copies the customer database. (1 point)

### Answer
a) Reconnaissance
b) Delivery
c) Actions on Objectives

## 6.2 Human factors
The e-mail addresses the employee by name and mentions a real project. What is this type of phishing called? (1 point)

### Answer
Spear phishing
It is aimed at a specific person. Clone phishing instead copies a genuine e-mail and swaps the link or attachment.

## 6.3 Human factors
> ![](assets/attack-tree.png)

The company introduces automatic screen lock after 2 minutes. Which branch of the attack tree does this countermeasure belong to, and is the attacker's goal prevented? Explain. (2 points)

### Answer
It belongs to the branch **Use an unlocked laptop in the office**.
The goal is not prevented. The branches are alternatives, so the attacker can still log in with a stolen password or read the mails on the server. The lock also only helps after the 2 minutes.

## 7.1 Privacy
> Original dataset: ![](assets/table1-original.png)
> Anonymised version: ![](assets/table2-anonymised.png)

The second table is an anonymised version of the first. Which techniques were applied? (2 points)

### Answer
**Suppression:** the names (direct identifiers) are removed.
**Generalisation:** age is replaced by the ranges 20-39 and 40-59, and the postcode is cut to its first two digits.
All are non-perturbative.

## 7.2 Privacy
> ![](assets/table2-anonymised.png)

Age and postcode are the quasi-identifiers. Which level of k-anonymity is reached? (1 point)

### Answer
k = 3
Groups: 20-39/50\*\*: 4, 40-59/50\*\*: 3, 20-39/52\*\*: 4, 40-59/52\*\*: 3. The smallest group decides.

## 7.3 Privacy
> ![](assets/table2-anonymised.png)

Diagnosis is the sensitive attribute. Which level of l-diversity is reached? (1 point)

### Answer
l = 1
Everyone in the group 40-59/50\*\* has cancer. The other groups have 3 different diagnoses, but the least diverse group decides.

## 7.4 Privacy
> ![](assets/table2-anonymised.png)

You know that your neighbour Karen is 44, lives in postcode 5000 and is in the dataset. What do you learn about her, although the dataset is k-anonymous? (1 point)

### Answer
That she has cancer. She must be in the group 40-59/50\*\*, where all three records have the same diagnosis.
This is why k-anonymity alone is not enough, and l-diversity is needed.

## 8.1 Firewalls, IDS & IPS
The server 10.6.0.1 may only be reached with SSH (TCP port 22) from the administrators' network 192.0.2.0/24. Write the ACL rules for incoming traffic that achieve this, in the right order. (2 points)

### Answer
1. allow | src 192.0.2.0/24 | dst 10.6.0.1 | TCP | src port >1023 | dst port 22 | flag any
2. deny | src any | dst 10.6.0.1 | TCP | src port any | dst port 22 | flag any
The order matters, because the first matching rule is used. The other way round, the administrators would be blocked too.

## 8.2 Firewalls, IDS & IPS
What can a stateful packet filter do that a stateless one cannot? Explain in 1-2 sentences. (1 point)

### Answer
It keeps track of open connections, so it can let in only the packets that belong to a connection already established. A stateless filter judges each packet on its own, and can be fooled by e.g. a packet with the ACK flag set and no connection behind it.
