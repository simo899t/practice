# General 4: Exam Style A (written)

## Task 1: HTTP & DNS
> **Request:** GET /news.html HTTP/1.1, Host: www.example.dk, If-Modified-Since: Mon, 14 Dec 2026 09:00:00 GMT
> **Response:** HTTP/1.1 304 Not Modified, Server: Apache/2.4.58 (Debian), Cache-Control: max-age=3600

a) Which file is requested? b) Which operating system does the server seem to run? c) Does the response contain the page? Explain. d) How long can the copy be used without asking again?

### Answer
a) /news.html on www.example.dk
b) Debian (from the Server header)
c) No. 304 means that the page has not changed since the given date, so the browser uses its own copy.
d) 3,600 seconds = 1 hour

## Task 1: HTTP & DNS
Your computer looks up imada.sdu.dk, and nothing is cached. Your local DNS server uses iterated queries. List the steps.

### Answer
1. The computer asks the local DNS server.
2. The local server asks a root server, which refers to the servers for .dk.
3. It asks the .dk TLD server, which refers to the authoritative server for sdu.dk.
4. It asks the authoritative server, which gives the IP address.
5. The local server caches the answer and returns it to the computer.

## Task 2: Transport layer
> **Packet 1:** 10.0.0.5:51000 → 93.184.215.14:443, Seq = 1, Ack = 1, Len = 517
> **Packet 2:** 93.184.215.14:443 → 10.0.0.5:51000, Seq = 1, Ack = ?, Len = 1400
> **Packet 3:** 93.184.215.14:443 → 10.0.0.5:51000, Seq = ?, Ack = ?, Len = 900

a) Fill in the three missing numbers. b) What ACK does the client send after all three packets? c) Which side is the server, and which protocol does the port suggest? d) Packet 2 is lost, but packet 3 arrives. What does the client send?

### Answer
a) Packet 2: Ack = 518. Packet 3: Seq = 1401, Ack = 518.
b) Ack = 2301 (1 + 1400 + 900)
c) 93.184.215.14, as it uses the well-known port 443: HTTPS
d) A duplicate ACK with Ack = 1, since it is still missing byte 1

## Task 3: Network & link layer
> A laptop has IP 192.168.1.23/24, and its gateway is 192.168.1.1. It sends a request to 130.225.157.1. Its ARP table is empty.

a) Is the server on the same subnet? b) Which IP address does the laptop make an ARP query for? c) To which MAC address is the query sent? d) What are the destination MAC and destination IP of the frame with the request?

### Answer
a) No, it is outside 192.168.1.0/24.
b) 192.168.1.1, the gateway
c) FF:FF:FF:FF:FF:FF (broadcast)
d) Destination MAC: the gateway's. Destination IP: 130.225.157.1.

## Task 3: Network & link layer
> The laptop 192.168.1.23 sends from port 50123 to 130.225.157.1:443. The router's public address is 87.52.10.4, and it chooses port 62001.

a) What source address and port does the server see? b) What is stored in the NAT table? c) What does the router do with the reply? d) Why can an outsider not directly open a connection to the laptop?

### Answer
a) 87.52.10.4:62001
b) (87.52.10.4, 62001) ↔ (192.168.1.23, 50123)
c) It replaces destination 87.52.10.4:62001 with 192.168.1.23:50123 and forwards it.
d) Its address is private and not routed on the Internet, and there is no entry in the table for unsolicited traffic.

## Task 4: User authentication
> A bank lets customers log in with a 4-digit PIN. After 5 wrong attempts, the account is locked. Forgotten PINs are reset by answering "What is your mother's maiden name?"

a) How large is the theoretical password space? b) Is the PIN secure against online guessing? c) What if the hash file leaks? d) What is the weakest link, and what would you change?

### Answer
a) $10^4 = 10{,}000$
b) Reasonably, thanks to the lockout: 5 attempts out of 10,000 for random PINs. But people choose predictable ones, such as 1234 or birth years, so the practical space is much smaller. Lockout can also be abused to block customers.
c) Then all 10,000 are tried in an instant. Neither salt nor argon2 helps much with such a small space.
d) The security question: the answer can often be found through OSINT, so it is a side channel around the PIN. Use a stronger recovery method, and add a second factor or passkeys.

## Task 5: Human factors
> A company sends out simulated phishing mails without telling anyone. Those who click are shown on a list in the canteen.

Assess the approach, and suggest a better one.

### Answer
**Problems:** breach of trust, public shaming and a poor security culture, so fewer people will dare to report real attacks. Legal and ethical concerns. It is also unclear what the click rate measures: some were on holiday, others were curious.
**Better:** involve management and employee representatives, use anonymous figures only, give short and helpful feedback, make reporting easy and praise it. First and foremost, improve the technical measures, so that not everything depends on the individual.

## Task 6: Privacy
> A fitness app wants to publish data for research: name, date of birth, postcode, gender, resting heart rate and GPS start point of each run.

a) Sort the attributes into direct identifiers, quasi-identifiers and sensitive data. b) Which attack is the greatest threat? c) Suggest a method for each problematic attribute.

### Answer
a) **Direct:** name. **Quasi:** date of birth, postcode, gender, and GPS start point (often the home address, so close to a direct identifier). **Sensitive:** resting heart rate; GPS can be sensitive too.
b) Record linkage: date of birth, postcode and gender alone are often unique, and can be linked to public registers.
c) Name: remove. Date of birth: generalise to age groups. Postcode: generalise to region. GPS: suppress, or generalise to a municipality. Then check k-anonymity and l-diversity.
