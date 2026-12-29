# Exam January 2026

## 1.1 Networking fundamentals & DNS
> The exam came without official solutions. All model answers in this test are by AI.

Explain in your own words (2-3 sentences), what it means that the Internet is a network of networks? (1 point)

### Answer
The Internet is not one single network, but many independently run networks (homes, companies, universities, ISPs) connected to each other. Access networks connect to ISPs, which are interconnected through larger ISPs, peering links and Internet exchange points. Common protocols such as IP let hosts in different networks communicate.

## 1.2 Networking fundamentals & DNS
> ![](assets/trace-dns.png)

The packet selected in the trace includes a DNS message. What type of message is it and what is its purpose? (1 point)

### Answer
A DNS **query** (standard query). It asks the DNS server for a record, here of type PTR, and the server sends the answer in a separate response.
Where to look: "Domain Name System (query)" and Flags: 0x0100 Standard query. The response is packet 38.

## 1.3 Networking fundamentals & DNS
> ![](assets/trace-dns.png)

Is the direction of the communication server to client or client to server? Explain how you know. (1 point)

### Answer
**Client to server.** The destination port is 53, the well-known DNS server port, while the source port 60426 is an ephemeral client port.
Also: the message is a query, and queries are sent by the client.

## 1.4 Networking fundamentals & DNS
DNS is a hierarchical infrastructure. Explain the different levels in the hierarchy, each in one sentence. (1 point)

### Answer
**Root servers:** the top of the hierarchy, which point to the servers responsible for each top-level domain.
**TLD servers:** responsible for one top-level domain, such as .com or .dk, and point to the authoritative servers of the domains below it.
**Authoritative servers:** an organisation's own DNS servers, which hold the actual records for its hosts.
Note: the local DNS server (resolver) is not strictly part of the hierarchy.

## 1.5 Networking fundamentals & DNS
> ![](assets/trace-dns.png)

What is the size of the complete DNS message in the packet selected in the trace? (1 point)

### Answer
37 bytes
Where to look: UDP payload. Check: UDP length 45 − 8 bytes of UDP header = 37. It is not the 79 bytes of the whole frame.

## 2.1 Transport layer
> ![](assets/trace-dns.png)

Which transport layer protocol is used for the communication which the selected packet in the trace is part of? (1 point)

### Answer
UDP (User Datagram Protocol)

## 2.2 Transport layer
> ![](assets/trace-dns.png)

Has a connection been established on the transport layer for the communication that the packet selected in the trace is part of? Explain your answer in one sentence. (1 point)

### Answer
No, because UDP is connectionless and sends its datagrams without a handshake.

## 2.3 Transport layer
> ![](assets/trace-dns.png)

What is the source port in that communication? (1 point)

### Answer
60426

## 2.4 Transport layer
> ![](assets/trace-dns.png)

What is the destination port in that communication? (1 point)

### Answer
53

## 3.1 Link layer
> ![](assets/trace-dns.png)

What is the source MAC address? (1 point)

### Answer
78:4f:43:98:d9:27

## 3.2 Link layer
> ![](assets/trace-dns.png)

What is the destination MAC address? (1 point)

### Answer
3c:28:6d:89:0e:c8

## 3.3 Link layer
> ![](assets/trace-dns.png)

Aside from DNS, the trace shows communication for another link layer protocol (not in the selected packet). What protocol is that (give the full name). Explain its purpose in 1-2 sentences. (1 point)

### Answer
**Address Resolution Protocol** (ARP). It finds the MAC address that belongs to a known IP address in the local network: a host broadcasts "Who has 192.168.86.1?" and the owner replies with its MAC address.
Note: the question's wording is loose, as DNS itself is an application layer protocol.

## 4.1 Software-defined networking
> ![](assets/sdn-network.png)

In this scenario, two routes need to be realised with software-defined networking. Firstly, we have the red flow from the subnet 10.2.0.0/24 (exemplified by client c2) to the subnet 10.5.0.0/24 (exemplified by server s1) that should be routed through v, x, y, w, and z. Secondly, we have the green flow from subnet 10.3.0.0/24 (exemplified by client c1) to the same subnet as the red flow, 10.5.0.0/24. What are the match-plus-action flow table entries needed to realise the red and the green flows in x, w, y, and z? (2 points)

### Answer
Following the figure (red: v, x, y, z; green: u, x, w, z):
**x:** src 10.2.0.0/24, dst 10.5.0.0/24 → forward(3)
**x:** src 10.3.0.0/24, dst 10.5.0.0/24 → forward(4)
**y:** src 10.2.0.0/24, dst 10.5.0.0/24 → forward(2)
**w:** src 10.3.0.0/24, dst 10.5.0.0/24 → forward(1)
**z:** src 10.2.0.0/24, dst 10.5.0.0/24 → forward(1)
**z:** src 10.3.0.0/24, dst 10.5.0.0/24 → forward(1)
x must match on the source, since both flows have the same destination.
**Text and figure disagree:** the text sends red through w as well, but the arrow goes straight from y to z. By the text, y would forward red to port 1, and w would need an extra entry sending red to port 1. State which one you follow.
**Ports of x:** the labels 3 and 4 are read as x's ports to y and w. They are placed ambiguously, so state this too.

## 5.1 User authentication
In your own words, what is the motivation behind the creation of graphical recognition-based user authentication schemes? (1 point)

### Answer
People remember pictures better than words, and recognising something is easier than recalling it. Showing the images and letting the user pick out the right ones should therefore make secrets easier to remember than text passwords, without making them easier to guess.

## 5.2 User authentication
> A company wants to replace PIN-based authentication for an internal service with the graphical password scheme *Things*. The password of each user is comprised of 12 randomly assigned images, where each image is part of a group of 10 images that are shown together during authentication as a grid.

What is the size of the achieved theoretical password space? It is sufficient to give the formula with values set in. (2 points)

### Answer
$P = 10^{12}$
In each of the 12 grids the user picks 1 image out of 10: $|A|^l$ with $|A| = 10$ and $l = 12$.

## 5.3 User authentication
> *Things* is deployed with 12 randomly assigned images per user, each shown in a grid of 10.

A colleague insists that instead of randomly assigned images, employees choose the images in their passwords themselves with the goal to increase the memorability of the graphical passwords. Would the proposed change reach the desired goal? Explain your answer in 2-3 sentences. (1 point)

### Answer
Probably yes, but the gain is likely small: self-chosen images can have a personal meaning, yet recognition already makes assigned images fairly easy to remember. The price is security, because people choose predictable images, so the practical password space becomes smaller than $10^{12}$.
Least certain answer in this test: check it against the slides on graphical passwords.

## 5.4 User authentication
> *Things* is deployed with 12 randomly assigned images per user, each shown in a grid of 10.

The previous PIN-based authentication scheme used 12 digit long PINs and allowed all PINs as long as they were made up solely of numbers. Some employees fear that the new graphical scheme will be less secure than the PIN-based one. Is this true? Explain your answer in 1-3 sentences. (2 points)

### Answer
No. In terms of guessing, both have the same theoretical password space, $10^{12}$. In practice the graphical scheme is likely stronger, because its images are assigned at random, while users who choose their own PINs pick predictable ones such as dates and patterns.
Note: this assumes that users chose their PINs. If the PINs were random too, the two are equal.

## 6.1 Human factors
Explain in your own words (3-4 sentences) why humans are traditionally seen as the weakest link in the security chain, but why this is a false assumption. (2 points)

### Answer
Many attacks involve human behaviour, such as clicking a phishing link or choosing a weak password, so people get the blame when something goes wrong. But the behaviour is often a reasonable reaction to security that is hard to use, takes too much time or gets in the way of the actual job. The underlying fault is then in the design of the systems and policies, not in the person. With usable security and a good security culture, people instead help, for example by noticing and reporting attacks that technical measures miss.

## 6.2 Human factors
You are hired to investigate an attack on a company. The hacker managed to guess the password of an employee by gathering public information from the social media accounts of the respective employee. Which step in the cyber kill chain does the data collection of this data correspond to? (1 point)

### Answer
Reconnaissance

## 6.3 Human factors
Simulated phishing campaigns are not straight forward to implement. Give two examples of challenges that can arise in practice when implementing them? (1 point)

### Answer
Two are enough, for example:
1. **Trust:** employees can feel tricked or shamed by their employer, which harms the security culture and makes them less willing to report real attacks.
2. **Measurement:** the click rate is hard to interpret, as it depends on how difficult the mail is and on who is at work that day.
Also valid: legal and ethical questions (consent, data protection, works council), or the filters having to be opened for the simulated mails.

## 7.1 Privacy
> Original dataset: ![](assets/table1-population.png)
> Anonymised version: ![](assets/table2-anonymised.png)

The first table shows a dataset comprised of individuals who were convicted for a variety of offenses. The second represents an anonymized version of that dataset. Which techniques were applied to perform the anonymization? (2 points)

### Answer
**Suppression:** the direct identifiers (first and last name) are removed completely, and the sex is suppressed (*) in four records.
**Generalisation:** the exact age is replaced by the ranges 18-40 and 40-80.
Both are non-perturbative: details are removed, but nothing is made false.

## 7.2 Privacy
> ![](assets/table2-anonymised.png)

Assuming sex and age generalized as quasi-identifiers and conviction as a sensitive variable, which level of k anonymity is achieved in the anonymized dataset? (1 point)

### Answer
**k = 5**, when * can be any value, as in the official mock exam solutions.
Male/18-40: 4 + 2 = 6. Female/18-40: 3 + 2 = 5. Male/40-80: 5 + 2 = 7. Female/40-80: 4 + 2 = 6.
If the star is instead treated as a value of its own, the two starred groups have only 2 records each, and k = 2. State your assumption.

## 7.3 Privacy
> ![](assets/table2-anonymised.png)

Assuming sex and age generalized as quasi-identifiers and conviction as a sensitive variable, which level of l-diversity is achieved in the anonymized dataset? (1 point)

### Answer
**l = 3**, when * can be any value: every group then contains petty theft, tax evasion and murder.
If * is treated as a value of its own, l = 1, because all four in Male/18-40 have petty theft. Use the same assumption as for k.

## 8.1 Firewalls, IDS & IPS
The IDS in a company shows traffic that seems to show a malware in the internal network polling instructions from a remote server. Which stage of the cyber kill chain does this behavior of the malware represent? (1 point)

### Answer
Command & Control (C2)

## 8.2 Firewalls, IDS & IPS
Assume the traffic by the malware indicates the IP range 219.13.12.0/24 is contacted over TCP to the remote port 3031 from randomized local ports. Write an ACL firewall rule that blocks this traffic in the future. (1 point)

### Answer
**Out:** deny | src internal network | dst 219.13.12.0/24 | TCP | src port any | dst port 3031 | flag any
The source port must be any, because the malware picks it at random. The rule has to stand above any rule that allows outgoing traffic.
