# General 3: Easily Mixed Up by AI

## 1.1 Networks
What do ARP, DNS and DHCP each give you? (1 point)

### Answer
**ARP:** the MAC address for an IP address.
**DNS:** the IP address for a hostname.
**DHCP:** an IP address for yourself.

## 1.2 Networks
A packet crosses three routers. Which addresses change on the way, and which stay the same? (Ignore NAT.) (1 point)

### Answer
The MAC addresses change on every link. The IP addresses stay the same.

## 1.3 Networks
You replace a 100 Mbit/s cable with a 1 Gbit/s cable of the same length. What happens to the transmission delay and the propagation delay? (1 point)

### Answer
The transmission delay becomes 10 times smaller. The propagation delay is unchanged, as it only depends on the length and the propagation speed.

## 1.4 Networks
What is the difference between CSMA/CD and CSMA/CA, and where is each used? (1 point)

### Answer
**CD** detects collisions and stops: wired Ethernet.
**CA** tries to avoid collisions: WiFi.

## 1.5 Networks
Both the IP header and a DNS record have a TTL. What is the difference? (1 point)

### Answer
In the IP header, it is the number of routers the packet may still pass. In a DNS record, it is the number of seconds the record may be cached.

## 1.6 Networks
What is the difference between flow control and congestion control? Which one is it when the receiver's buffer is almost full? (1 point)

### Answer
Flow control protects the receiver, congestion control the network. A full receive buffer is a matter of flow control.

## 2.1 Security
What is the difference between a MAC (message authentication code) and a digital signature? Which one gives non-repudiation? (1 point)

### Answer
A MAC uses a shared key, so both parties could have made it. A signature is made with the sender's private key, so only the **signature** gives non-repudiation.

## 2.2 Security
"MAC" has three different meanings in this course. Which? (1 point)

### Answer
1. Medium access control (the MAC address on the link layer)
2. Message authentication code
3. Mandatory access control

## 2.3 Security
What is the difference between hashing and encryption? (1 point)

### Answer
Encryption can be reversed with the key. A hash is one-way and has no key.

## 2.4 Security
What is the difference between XSS and SQL injection in terms of where the injected code runs? (1 point)

### Answer
XSS runs in the victim's browser, SQL injection in the site's database.

## 2.5 Security
What is the difference between CSRF and SSRF in terms of who is tricked into sending the request? (1 point)

### Answer
**CSRF:** the user's browser. **SSRF:** the server.

## 2.6 Security
"You are logged in, but you may not open this folder." Has authentication or authorisation failed? (1 point)

### Answer
Authorisation. Authentication succeeded, as the system knows who you are.

## 2.7 Security
Explain what TLS, IPsec and end-to-end encrypted e-mail each protect. (2 points)

### Answer
**TLS:** the connection between two applications, e.g. browser and web server. The server can read the content.
**IPsec:** all IP traffic between two points, e.g. a VPN between two offices, but not beyond them.
**End-to-end:** the message itself from sender to recipient, so not even the mail servers can read it.

## 3.1 Humans & privacy
What is the difference between STRIDE and LINDDUN? (1 point)

### Answer
STRIDE is used to find security threats, LINDDUN to find privacy threats.

## 3.2 Humans & privacy
What do k-anonymity and l-diversity each look at? (1 point)

### Answer
**k:** how many records share the same quasi-identifiers.
**l:** how many different sensitive values there are in each of these groups.

## 3.3 Humans & privacy
Names are replaced with codes, and a list of the codes is kept. Is this anonymisation? (1 point)

### Answer
No, pseudonymisation, since the list makes it possible to reverse it.

## 3.4 Humans & privacy
All participants complete a task, but it takes them 10 minutes. What does this say about effectiveness and efficiency? (1 point)

### Answer
The effectiveness is high (everyone succeeds), but the efficiency is low (it takes long).

## 3.5 Humans & privacy
What is the difference between confidentiality as a security goal and privacy? Give an example where data stays confidential, but privacy is still violated. (2 points)

### Answer
Confidentiality only means that unauthorised people do not get the information. Privacy also covers control over what the data is used for, and transparency about it.
**Example:** a company keeps its customer data perfectly secret, but uses it itself for something the customers have not agreed to.
