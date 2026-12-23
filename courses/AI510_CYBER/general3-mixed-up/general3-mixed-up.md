# General 3: Easily Mixed Up by AI

## Networks
Flow control or congestion control: the receiver's buffer is almost full.

- [x] Flow control
- [ ] Congestion control
- [ ] Both of them
- [ ] Neither of them

## Networks
Which address changes at every router on the way?

- [x] The MAC addresses in the frame
- [ ] The destination IP address
- [ ] The source port number
- [ ] The domain name

## Networks
ARP, DNS, DHCP: what does each give you?

- [x] ARP: MAC from IP. DNS: IP from name. DHCP: an IP address for yourself.
- [ ] ARP: IP from name. DNS: MAC from IP. DHCP: a name for yourself.
- [ ] ARP: IP from MAC. DNS: name from port. DHCP: a MAC address for yourself.
- [ ] ARP: port from IP. DNS: IP from MAC. DHCP: a public key for yourself.

## Networks
CSMA/CD and CSMA/CA: where is each used?

- [x] CD in wired Ethernet, CA in WiFi
- [ ] CA in wired Ethernet, CD in WiFi
- [ ] CD in Bluetooth, CA in Ethernet
- [ ] Both of them only in WiFi

## Networks
Transmission delay or propagation delay: you replace a 100 Mbit/s cable with a 1 Gbit/s one of the same length. What falls?

- [x] Transmission delay only
- [ ] Propagation delay only
- [ ] Both of them equally
- [ ] Neither of them

## Networks
The control plane and the data plane: who does what?

- [x] The control plane decides routes; the data plane forwards packets
- [ ] The data plane decides routes; the control plane forwards packets
- [ ] The control plane is for TCP; the data plane is for UDP packets
- [ ] The control plane is hardware; the data plane is always software

## Networks
A router, a switch and an access point: which reads IP addresses to forward?

- [x] The router
- [ ] The switch
- [ ] The access point
- [ ] All of them

## Networks
AH and ESP: which one do you choose if Eve must not read the content?

- [x] ESP
- [ ] AH
- [ ] Either of them
- [ ] Neither of them

## Security
Authentication or authorisation: "You are logged in, but may not open this folder."

- [x] Authorisation is missing
- [ ] Authentication is missing
- [ ] Identification is missing
- [ ] Verification is missing

## Security
Salt and pepper: which is right?

- [x] Salt is unique per user and not secret; pepper is shared and secret
- [ ] Salt is shared and secret; pepper is unique per user and not secret
- [ ] Salt is for encryption; pepper is for hashing of passwords
- [ ] Salt protects online; pepper only protects against phishing

## Security
MAC, as in message authentication code, or a digital signature: which gives non-repudiation?

- [x] Digital signature, as only the sender has the private key
- [ ] MAC, as only the sender knows the shared secret key
- [ ] Both of them, as each of them proves who the sender is
- [ ] Neither, as both can be computed by the recipient too

## Security
A hash or encryption: you want to be able to get the original back.

- [x] Encryption
- [ ] A hash
- [ ] Both of them can do it
- [ ] A salted hash

## Security
Vulnerability, threat or attack: "Someone could guess the admin password, as it is 123456."

- [x] The weak password is the vulnerability, and guessing it is the threat
- [ ] The weak password is the threat, and guessing it is the vulnerability
- [ ] The weak password is the attack, and guessing it is the countermeasure
- [ ] The weak password is the asset, and guessing it is the vulnerability

## Security
XSS and SQL injection: where does the injected code run?

- [x] XSS in the victim's browser; SQL injection in the database
- [ ] XSS in the database; SQL injection in the victim's browser
- [ ] Both of them on the web server's operating system
- [ ] Both of them in the attacker's own browser only

## Security
CSRF and SSRF: who is tricked into sending the request?

- [x] CSRF: the user's browser. SSRF: the server.
- [ ] CSRF: the server. SSRF: the user's browser.
- [ ] CSRF: the database. SSRF: the firewall.
- [ ] CSRF: the attacker. SSRF: the DNS server.

## Security
CVE and CVSS: which is right?

- [x] CVE identifies a vulnerability; CVSS scores its severity
- [ ] CVSS identifies a vulnerability; CVE scores its severity
- [ ] CVE is for websites only; CVSS is for operating systems
- [ ] CVE is run by OWASP; CVSS is run by the EU Commission

## Security
STRIDE and LINDDUN: what is the difference?

- [x] STRIDE is for security threats, LINDDUN for privacy threats
- [ ] STRIDE is for privacy threats, LINDDUN for security threats
- [ ] STRIDE is for hardware, LINDDUN for software
- [ ] STRIDE is for attackers, LINDDUN for auditors

## Security
RBAC, MAC, DAC, ABAC: "Only from the office network, and only during working hours."

- [x] ABAC
- [ ] RBAC
- [ ] MAC
- [ ] DAC

## Humans & Privacy
Spear phishing and clone phishing: can a mail be both?

- [x] Yes, if a real mail is copied and aimed at a specific person
- [ ] No, since spear phishing is always done by telephone
- [ ] No, since clone phishing is always sent to everyone
- [ ] Yes, but only if the sender is also the CEO of the company

## Humans & Privacy
k-anonymity and l-diversity: what does each look at?

- [x] k: how many share the quasi-identifiers. l: how varied the sensitive values are in the group.
- [ ] k: how varied the sensitive values are in the group. l: how many share the quasi-identifiers.
- [ ] k: how many identifiers have been removed. l: how much noise has been added to the data.
- [ ] k: how many datasets have been combined. l: how many attributes each of them contains.

## Humans & Privacy
Suppression and generalisation: age 34 becomes "30–39" and ZIP 5230 becomes "*".

- [x] Age has been generalised, ZIP suppressed
- [ ] Age has been suppressed, ZIP generalised
- [ ] Both of the values have been generalised
- [ ] Both of the values have been suppressed

## Humans & Privacy
Effectiveness and efficiency: everyone completes the task, but it takes 10 minutes.

- [x] High effectiveness, low efficiency
- [ ] Low effectiveness, high efficiency
- [ ] High effectiveness, high efficiency
- [ ] Low effectiveness, low efficiency

## Humans & Privacy
Pseudonymisation and anonymisation: names are replaced with codes, and a list of the codes is kept.

- [x] Pseudonymisation, since it can be reversed
- [ ] Anonymisation, since the names are gone
- [ ] Perturbation, since the data is distorted
- [ ] Suppression, since the data is removed

## Written
Explain the difference between confidentiality as a security goal and privacy as a broader concept.

### Answer
Confidentiality is about information not reaching unauthorised people. Privacy as confidentiality overlaps with this, but privacy also covers **control** (deciding what one's data is used for) and **transparency** (knowing what happens to it). A company can keep data perfectly secret and still violate privacy, e.g. by using it for something other than what was agreed.

## Written
Explain the difference between TLS, IPsec and end-to-end encrypted mail. What does each protect, and from whom?

### Answer
**TLS:** protects a connection between two applications above the transport layer, e.g. browser and web server. The server sees the content.
**IPsec:** protects at the network layer, datagram by datagram, for all applications, e.g. as a VPN between two sites. It protects only between the tunnel's endpoints.
**End-to-end (OpenPGP, S/MIME):** protects the message itself from sender to recipient, also against the mail servers.
