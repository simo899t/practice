# Exercise Sessions (written answers)

## Ex 1: Fundamentals
Explain the three protection goals in the CIA triad in your own words.

### Answer
**Confidentiality:** information is not disclosed to unauthorised people or processes.
**Integrity:** information is not modified or destroyed without authorisation and without anyone noticing.
**Availability:** information and services can be reached reliably when they are needed.

## Ex 1: Fundamentals
You want to get hold of a written exam. The lecturer's laptop is unlocked during bathroom breaks, but the office is on a restricted corridor. Sketch an attack tree with at least two full paths and countermeasures.

### Answer
**Root:** get the exam.
**Path 1:** get into the corridor (follow someone in, borrow a card, pose as maintenance) → wait for the break → use the unlocked laptop.
**Path 2:** get the lecturer's password (phishing, shoulder surfing) → log in remotely.
**Prune** paths that are unrealistic or out of scope, and say why.
**Countermeasures:** automatic screen lock, awareness of tailgating, MFA, encrypted storage of the exam.
With a shared office, the colleague becomes both an obstacle (a witness) and a new path (distract, persuade or bribe).

## Ex 1: Fundamentals
Two parties communicate confidentially and repeatedly; later there are five. Which type of encryption fits each case, and why?

### Answer
**Two parties:** symmetric, e.g. AES. It is efficient and there is only one key to manage. A One-Time-Pad would need a constant supply of new key material.
**Five parties:** hybrid. Key management becomes a problem with symmetric keys alone, and that outweighs the added complexity.

## Ex 1: Fundamentals
Encrypt $m = 10110110\ 01100111$ with $k = 01010110\ 01011100$ using the One-Time-Pad.

### Answer
11100000 00111011
XOR each pair of bits: equal bits give 0, different bits give 1.

## Ex 2: Networking
Describe the differences between packet switching and circuit switching.

### Answer
**Packet switching:** data is split into packets that are sent independently and share the links dynamically. Efficient for bursty traffic, but delay varies and packets can be lost.
**Circuit switching:** a dedicated path is reserved end to end. Steady performance and no congestion loss, but capacity is wasted when idle.

## Ex 2: Networking
A 10 Kbit packet is sent over a 100 Mbit/s cable of 10 m, with propagation speed $2 \times 10^8$ m/s. Queueing and processing are negligible. Find the nodal delay.

### Answer
Transmission: $L/R = 10^4 / 10^8 = 0.1$ ms
Propagation: $d/s = 10 / (2 \times 10^8) = 5 \times 10^{-8}$ s = 0.00005 ms
Total: about 0.10005 ms. The transmission delay dominates completely.
Note: the first version of the solution sheet said 0.10033 ms; version 4 corrects it to this value.

## Ex 2: Networking
Why are network protocols organised in layers?

### Answer
It simplifies design, implementation and management. Each layer has its own task and uses the service of the layer below, so one layer can be changed or maintained without rebuilding the rest.

## Ex 3: Application Layer
Explain the difference between iterated and recursive DNS queries.

### Answer
**Recursive:** the contacted server takes on the whole job. It passes the query on, and the answer travels back through the chain.
**Iterated:** the contacted server only answers with which server to ask next. The client or local DNS server does the asking.

## Ex 3: Application Layer
Is it true that SMTP is used to send, receive and access email?

### Answer
Only partly. SMTP sends mail from the client and transfers it between mail servers. Retrieving and accessing mail uses IMAP or a web interface over HTTP.

## Ex 3: Application Layer
You load a page and then reload it. How do the request and the response change, and where do you see how long the copy is valid?

### Answer
The reload asks whether the page has changed since last time. If not, the server answers 304 Not Modified without a body instead of 200 OK with content.
Validity is in the Cache-Control header, e.g. max-age=604800 (7 days).

## Ex 4: Transport Layer
What goes wrong in Selective Repeat if the window is larger than half of the sequence number space?

### Answer
If ACKs are lost, the sender retransmits old packets. The receiver has already moved its window on, so an old number can fall inside the new window. The old packet is then accepted as new data.

## Ex 4: Transport Layer
Explain the difference between flow control and congestion control.

### Answer
**Flow control:** one sender is too fast for one receiver. It concerns a single connection and uses the advertised receive window (rwnd).
**Congestion control:** too many senders are too fast for the network. It uses the congestion window (cwnd).

## Ex 4: Transport Layer
What is the relationship between the port numbers in a UDP request and its reply?

### Answer
They are swapped: the source port of the request becomes the destination port of the reply, and the other way round.

## Ex 5: Network Layer
What does NAT do, and which problem does it address?

### Answer
Several devices share one public IPv4 address. The router swaps the source address and port and remembers the mapping. It eases the shortage of IPv4 addresses, hides internal hosts, and makes it easier to change ISP.

## Ex 5: Network Layer
What are the advantages of SDN over the traditional approach? Name at least three.

### Answer
Central control and easier management
Programmable network behaviour
Forwarding on many header fields, not just destination IP
Better traffic engineering
Easier to introduce new protocols and features

## Ex 6: Link Layer
Describe the three classes of MAC protocols, with an example of each.

### Answer
**Channel partitioning:** the channel is divided into exclusive pieces (TDMA, FDMA).
**Random access:** collisions are allowed and handled by retransmission (ALOHA, CSMA/CD, CSMA/CA).
**Taking turns:** nodes send in turn (polling, token passing).

## Ex 6: Link Layer
What is the difference between infrastructure mode and ad-hoc mode?

### Answer
**Infrastructure:** hosts communicate through an access point connected to the wired network.
**Ad-hoc:** there is no base station. Nodes reach only others within range, and organise routing among themselves.

## Ex 7: User Authentication
Which attacks can a password manager help against, and how?

### Answer
**Guessing:** it creates strong, unique passwords for each account.
**Shoulder surfing:** autofill means nothing is typed.
**Phishing:** the browser integration does not autofill on a wrong domain.

## Ex 7: User Authentication
Passwords may now be 8 to 64 characters long with any characters. Why is simple brute force a poor strategy, and what would you use instead?

### Answer
The space is far too large, and the length is unknown. People choose predictable passwords, so use a dictionary attack with mangling rules, which targets the practical password space.

## Ex 7: User Authentication
Assigned random 16-character passwords: what about security and usability?

### Answer
**Security:** practically immune to brute force.
**Usability:** very hard to remember. People write them down, forget them and call the helpdesk, or find workarounds. A password manager would help.

## Ex 8: Human Factors
PhishDeleter permanently deletes mails it thinks are phishing, blinks the whole screen red for 5 seconds with a sound, and marks all other mails green. Assess it.

### Answer
**Just-in-time / just-in-place:** neither is met. The alarm comes when the mail arrives, not when it is opened, and it fills the screen instead of appearing at the mail.
**Usability:** disruptive, causes habituation, no control and no feedback.
**Security:** false positives are lost for good, and green gives a false sense of security for phishing that slips through.
**Better:** quarantine, a discreet warning at the mail itself, and a way to report mistakes.

## Ex 8: Human Factors
Why should users not be seen as the weakest link?

### Answer
Security fails when systems are hard to understand and use, which is a design problem. Users have other primary tasks, are often the last line of defence, and can spot attacks well when they are supported.

## Ex 8: Human Factors
Why are simulated phishing campaigns hard to do well?

### Answer
Announced or not, there are problems: priming on one side, broken trust on the other. There are also legal and ethical questions, and it is unclear what is really measured. Embarrassment can harm the security culture.

## Ex 9: Privacy
Explain k-anonymity, the homogeneity problem and l-diversity.

### Answer
**k-anonymity:** each record looks the same as at least k−1 others on the quasi-identifiers.
**Homogeneity:** if everyone in a group has the same sensitive value, it is revealed anyway.
**l-diversity:** each group must have at least l different sensitive values.

## Ex 9: Privacy
A patient table has name, ZIP code, age, gender and diagnosis. How would you make it 2-anonymous?

### Answer
1. Drop the names, as they are direct identifiers.
2. Treat ZIP code, age and gender as quasi-identifiers and find the combinations that occur only once.
3. Generalise: ZIP to 12XX, age to ranges such as 20–29.
4. Suppress values in the records that are still unique.
5. Check that every combination now occurs at least twice.

## Ex 9: Privacy
Which tricks do cookie banners use to steer people towards accepting?

### Answer
Accept is highlighted, while declining is hidden, takes more clicks or has misleading wording. Buttons differ in size and colour. Some set cookies before consent is given.

## Ex 10: Firewalls, IDS, IPS
What is the difference between stateless and stateful packet filtering?

### Answer
**Stateless:** each packet is assessed on its own from header fields such as addresses, ports and flags.
**Stateful:** the firewall keeps a table of connections from setup (SYN) to teardown (FIN), and can reject packets that do not belong to one.

## Ex 10: Firewalls, IDS, IPS
Explain a honeypot in your own words, and what it is used for.

### Answer
A decoy system that looks valuable but contains made-up data. It draws attackers away from real systems, gives early warning, reveals their methods, and keeps them busy while administrators respond. Any contact is suspicious, since no legitimate user has a reason to be there.

## Ex 10: Firewalls, IDS, IPS
What is the relationship between a host-based firewall and a host-based IDS?

### Answer
Both protect one machine, but the firewall is preventive and controls which connections are allowed, while the IDS is detective and watches for suspicious behaviour such as changed files or privilege escalation. They complement each other.

## Ex 11: Attacking Systems & Standards
Why is responsible and coordinated disclosure important?

### Answer
If a vulnerability is published before a patch exists, attackers have the upper hand: exploits can be ready before the fix is tested and rolled out.

## Ex 11: Attacking Systems & Standards
> CVE-2014-0160 (Heartbleed): AV:N / AC:L / PR:N / UI:N / S:U / C:H / I:N / A:N

What does each part of the vector mean? The score is 7.5: which severity is it?

### Answer
Network access, low complexity, no privileges required, no user interaction, unchanged scope, high impact on confidentiality, none on integrity, none on availability.
7.5 is **High**.

## Ex 11: Attacking Systems & Standards
Explain broken access control and server-side request forgery in your own words.

### Answer
**Broken access control:** access to a resource is not checked properly, e.g. because one relies on nobody guessing the address.
**SSRF:** a public server is tricked into making requests on the attacker's behalf, so internal systems behind the firewall can be reached.
