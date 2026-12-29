# General 2: Attacks & Defences by AI

## 1.1 Attack trace
> ![](assets/trace.png)

What does the server 10.4.0.80 answer to the SYN packets, and which packet of the handshake never arrives? (1 point)

### Answer
It answers with SYN, ACK. The final ACK from the clients never arrives.

## 1.2 Attack trace
> ![](assets/trace.png)

Which attack does the trace show, and which protection goal does it violate? (2 points)

### Answer
**SYN flooding**, a denial-of-service attack. Every SYN makes the server reserve resources for a half-open connection, until there are none left for real clients.
It violates **availability**.

## 1.3 Attack trace
> ![](assets/trace.png)

The packets come from many different IP addresses. Give two possible explanations. (1 point)

### Answer
1. The attacker forges the source addresses (IP spoofing).
2. Many infected machines take part (a distributed attack, DDoS).

## 1.4 Attack trace
> ![](assets/trace.png)

Why does it not help much to block the source addresses with a firewall rule? (1 point)

### Answer
The addresses keep changing. If they are forged, the rule may also block innocent users who really have them.

## 2.1 Find the attack
What is the most likely attack? a) You type sdu.dk, but land on a copy with a different IP address, while the address bar shows sdu.dk. b) On a café's WiFi, all traffic to the gateway suddenly goes through a stranger's laptop. (1 point)

### Answer
a) DNS cache poisoning
b) ARP poisoning

## 2.2 Find the attack
What is the attack called? a) Thousands of accounts are tried once each, with passwords leaked from another website. b) Thousands of accounts are tried with "123456". (1 point)

### Answer
a) Password stuffing
b) A trawling attack

## 2.3 Find the attack
A server answers small requests with large replies, and the sender's address is forged to be the victim's. Explain the attack. (1 point)

### Answer
An amplification attack (DDoS). The large replies go to the victim, so the attacker can overload it with little traffic of their own.

## 2.4 Find the attack
Which protection goal is primarily violated? a) Ransomware encrypts all files. b) A man in the middle changes an amount. c) A password is read on an open WiFi. (1 point)

### Answer
a) Availability
b) Integrity
c) Confidentiality

## 3.1 Choose the defence
A database of password hashes has been stolen. Name two measures that would have made it harder to guess the passwords, and one that makes no difference here. (2 points)

### Answer
**Helps:** a slow hash such as argon2, and a unique salt per password (or a pepper stored elsewhere).
**Makes no difference:** limiting the login attempts, as the attacker does not use the login page.

## 3.2 Choose the defence
> A phishing page forwards your password and your one-time code to the real site in real time.

Which authentication method withstands this, and why? (1 point)

### Answer
Passkeys. The signature includes the domain, so what is signed on the fake site is not valid on the real one.

## 3.3 Choose the defence
An attacker records an encrypted payment message and sends it again. What is this attack called, and what stops it? (1 point)

### Answer
A replay attack. Sequence numbers or nonces reveal that the message has already been used.

## 3.4 Choose the defence
An employee's laptop is infected and tries to reach other machines on the internal network. The external firewall does not see the traffic. What limits the damage? (1 point)

### Answer
Internal and host-based firewalls, and zero trust, where every access is checked even inside the network.

## 4.1 Case: the municipality
> An employee opens the attachment "invoice.pdf.exe" from a mail that resembles a known supplier's. The malware exploits an unpatched Windows flaw, gains administrator rights, connects to an external server and, two days later, copies 40,000 citizens' CPR numbers.

Map the course of events to the cyber kill chain. (2 points)

### Answer
**Reconnaissance:** finding out which suppliers the municipality uses.
**Weaponisation:** building the malware and disguising it as an invoice.
**Delivery:** the mail with the attachment.
**Exploitation:** the file is run and the flaw is exploited.
**Installation:** the malware settles in, so it is still there two days later.
**Command & Control:** the connection to the external server.
**Actions on Objectives:** the CPR numbers are copied.

## 4.2 Case: the municipality
> Same attack: a mail with "invoice.pdf.exe", an unpatched flaw, administrator rights, a connection to an external server and theft of 40,000 CPR numbers.

Suggest one countermeasure for three different stages. Why is one not enough? (2 points)

### Answer
**Delivery:** a mail filter that blocks executable attachments.
**Exploitation:** patching, and employees without administrator rights.
**Command & Control:** firewall rules for outgoing traffic, and an IDS.
Every measure can fail. With several layers, the attacker has to get through all of them (Swiss Cheese Model).

## 4.3 Case: the municipality
What does it mean that a CPR number is a direct identifier? (1 point)

### Answer
It points to one person on its own. Quasi-identifiers only do so in combination.
