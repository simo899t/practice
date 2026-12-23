# General 2: Attacks & Defences by AI

## Find the Attack
You open sdu.dk, but land on a copy with a different IP address. The address bar shows sdu.dk. What is the most likely cause?

- [x] DNS cache poisoning
- [ ] SQL injection
- [ ] A smudge attack
- [ ] A trawling attack

## Find the Attack
On the café's WiFi, all traffic to the gateway suddenly goes through a stranger's laptop. What is the most likely cause?

- [x] ARP poisoning
- [ ] SYN flooding
- [ ] DNSSEC
- [ ] Clone phishing

## Find the Attack
Thousands of accounts are tried once each, with passwords from another website's leak. What is it?

- [x] Password stuffing
- [ ] Brute force
- [ ] Shoulder surfing
- [ ] Rainbow table

## Find the Attack
Thousands of accounts at an arbitrary service are tried with "123456" and "password". What is it?

- [x] A trawling attack
- [ ] Password stuffing
- [ ] A mask attack
- [ ] A replay attack

## Find the Attack
An attacker records an encrypted payment message and sends it again. What stops it?

- [x] Sequence numbers or nonces
- [ ] A longer encryption key
- [ ] A stronger hash function
- [ ] A digital certificate

## Find the Attack
A server answers small requests with large replies, and the sender address is forged to be the victim's. What is it?

- [x] An amplified DDoS attack using IP spoofing
- [ ] A man-in-the-middle attack using ARP
- [ ] A truncation attack against TLS
- [ ] A model extraction attack

## Find the Attack
Someone tailgates an employee through a locked door, carrying a stack of pizza boxes. What is it?

- [x] Social engineering
- [ ] A side-channel attack
- [ ] Privilege escalation
- [ ] Packet sniffing

## Find the Attack
An attacker leaves a USB stick in your car park with the label "Salaries 2026". Which strategy is used?

- [x] Curiosity
- [ ] Authority
- [ ] Time pressure
- [ ] Fear

## Choose the Defence
What helps against an attacker who has stolen the database of password hashes?

- [true] A unique salt per password
- [true] argon2 rather than SHA-256
- [true] A pepper stored somewhere else
- [false] Rate limiting on the login page
  > The attacker does not use the login page.

## Choose the Defence
What helps against guessing through the login page?

- [true] Rate limiting
- [true] Risk-based authentication
- [true] A blocklist of common passwords
- [false] Salting the hashes
  > It only helps against offline guessing.

## Choose the Defence
A user reuses their password everywhere. Which single measure solves the most?

- [x] A password manager with unique passwords for each account
- [ ] Changing the reused password every month
- [ ] Adding an exclamation mark at the end of the password
- [ ] Writing the password on a note that is kept at home

## Choose the Defence
Which measure protects against a phishing page that forwards your login in real time?

- [x] Passkeys, as the signature is tied to the domain
- [ ] A longer password, as it takes more time to guess
- [ ] An SMS code, as it is only sent to your own phone
- [ ] A CAPTCHA, as the page has to be used by a human

## Choose the Defence
You want to stop spoofed mails that claim to come from your domain. What do you set up?

- [x] SPF, DKIM and DMARC
- [ ] IMAP, SMTP and HTTP
- [ ] WPA3, RADIUS and WEP
- [ ] AH, ESP and IKE

## Choose the Defence
You want to know if anybody is snooping around on your internal network. What is best suited?

- [x] A honeypot, since no one has a legitimate reason to contact it
- [ ] A stateless packet filter, since it remembers all the connections
- [ ] A password policy, since it shows which users have been guessing
- [ ] A NAT router, since it logs the content of every single datagram

## Choose the Defence
An employee's laptop is infected and tries to reach other machines inside the network. What limits the damage?

- [x] Internal firewalls and zero trust
- [ ] An external firewall alone
- [ ] A longer WiFi password
- [ ] HTTPS on the public website

## Choose the Defence
Which protection goal is primarily affected?

- [true] Ransomware encrypts all files: availability
- [true] A man in the middle changes an amount: integrity
- [true] A password is sniffed on open WiFi: confidentiality
- [false] A DDoS attack hits a website: confidentiality
  > It affects availability.

## Choose the Defence
Which STRIDE category does each belong to?

- [true] Forged sender in an e-mail: Spoofing
- [true] Deleting log files to deny one's actions: Repudiation
- [true] Reading others' medical records: Information disclosure
- [false] Saturating a network link: Tampering
  > It is denial of service.

## Written
> A municipality is attacked. An employee opens an attachment "invoice.pdf.exe" from a mail resembling a known supplier's. The malware exploits an unpatched Windows flaw, gains administrator rights, connects to an external server and, two days later, copies 40,000 citizens' CPR numbers.

Map the course of events to the cyber kill chain.

### Answer
**Reconnaissance:** the attacker finds out which suppliers the municipality uses.
**Weaponisation:** malware is built for the known flaw and disguised as an invoice.
**Delivery:** the mail with the attachment.
**Exploitation:** the file is run and the flaw is exploited, giving administrator rights.
**Installation:** the malware settles in, so it is still there two days later.
**Command & Control:** the connection to the external server.
**Actions on Objectives:** the CPR numbers are copied.

## Written
> Same attack: a mail with "invoice.pdf.exe", an unpatched flaw, administrator rights, a connection out and theft of 40,000 CPR numbers.

Suggest one countermeasure at each of four different stages, and explain why one is not enough.

### Answer
**Delivery:** mail filter that blocks executable attachments, plus SPF/DKIM/DMARC.
**Exploitation:** patching; employees without administrator rights.
**Command & Control:** firewall rules for outgoing traffic, and an IDS.
**Actions on Objectives:** encryption, access control and data minimisation.
Each measure can fail (Swiss cheese model). With layered security, the attacker must get through all of them.

## Written
Which protection goals and which privacy threats are affected when 40,000 CPR numbers are stolen? What does it mean that a CPR number is a direct identifier?

### Answer
**Confidentiality** is breached, and integrity could be too, since the attacker had administrator rights.
**Privacy:** identity disclosure and data disclosure, with a risk of identity theft and linking to other datasets.
A direct identifier points to one person on its own, with no need for additional information. Quasi-identifiers only do so in combination.
