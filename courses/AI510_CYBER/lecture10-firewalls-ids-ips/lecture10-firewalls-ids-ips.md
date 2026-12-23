# Lecture 10: Firewalls, IDS & IPS by AI

## Firewalls
What is a firewall?

- [x] A device or program that controls traffic between networks or hosts with differing security postures
- [ ] A device or program that analyses system events and warns about attempts at unauthorised access
- [ ] A decoy system that lures attackers away from critical systems and collects data about them
- [ ] A server that hands out addresses to hosts and hides the internal ones from the outside

## Firewalls
What is the difference between an external and an internal firewall?

- [x] External protects from outside threats; internal protects from threats inside the network
- [ ] External protects from threats inside the network; internal protects from outside threats
- [ ] External is installed on the server; internal is installed on each of the client machines
- [ ] External filters incoming traffic only; internal filters outgoing traffic only

## Firewalls
What is the core of zero trust?

- [x] Nothing on the network is trusted by default, and each access is checked
- [ ] Nothing outside of the network is trusted, but everything inside of it is
- [ ] No employee is trusted, so all of their traffic is recorded and stored
- [ ] No vendor is trusted, so all software has to be developed in-house

## Firewalls
What can a stateless packet filter use for its decision?

- [true] Source and destination IP address
- [true] TCP/UDP port numbers
- [true] TCP SYN and ACK bits
- [false] Whether the packet belongs to an established connection
  > That takes a stateful filter.
- [false] The content of the HTTP request
  > That takes an application gateway or a WAF.

## Firewalls
A stateless filter blocks incoming TCP segments with ACK = 0. What does it achieve?

- [x] Outside clients cannot open connections in, but inside clients can still connect out
- [ ] Inside clients cannot open connections out, but outside clients can still connect in
- [ ] All TCP traffic in both directions is blocked, and only UDP traffic can get through
- [ ] Only encrypted TCP connections can be opened, no matter which side starts them

## Firewalls
You want to block all outgoing web access over HTTP. Which rule?

- [x] Drop all outgoing packets to any address, port 80
- [ ] Drop all incoming packets with source port 25
- [ ] Drop all incoming TCP SYN packets to port 80
- [ ] Drop all outgoing packets from source port 80

## Firewalls
A packet arrives with source port 80 and the ACK bit set, but nobody inside has opened a connection. What do the two filter types do?

- [x] Stateless may let it in; stateful drops it
- [ ] Stateless drops it; stateful may let it in
- [ ] Both of them drop it, since ACK is set
- [ ] Both of them let it in, since the port is 80

## Firewalls
How are the rules in an access control list applied?

- [x] From top to bottom, and the first match decides
- [ ] From bottom to top, and the last match decides
- [ ] All at once, and the strictest rule decides
- [ ] In random order, so attackers cannot guess it

## Firewalls
What is the purpose of a last rule that denies everything?

- [x] Only explicitly permitted traffic gets through, so the system fails closed
- [ ] The firewall is turned off when no other rule has been used for a while
- [ ] Traffic that has already been allowed is checked once more before it passes
- [ ] Attackers receive an error message, so that they give up on the network

## Firewalls
What does an application gateway do for e.g. telnet?

- [x] Authorised users connect to the gateway, which sets up a second connection onwards
- [ ] All users connect directly to the outside, and the gateway only logs the addresses
- [ ] It encrypts the telnet session, so that the router's filter does not need to check it
- [ ] It translates telnet commands to HTTP, so that they can pass through on port 80

## Firewalls
Which attacks is a web application firewall made for?

- [x] SQL injection, XSS and request forgery
- [ ] ARP poisoning and MAC spoofing
- [ ] Smudge attacks and shoulder surfing
- [ ] Hidden terminals and jamming

## Firewalls
What is an advantage of host-based firewalls?

- [x] Rules can be tailored to the host, and they protect regardless of topology
- [ ] One single firewall protects the whole network, so it is simple to manage
- [ ] They stop DDoS attacks before the traffic reaches the company's uplink
- [ ] They need no updates, because the host is already behind another firewall

## Firewalls
What is a limitation of firewalls?

- [x] The router cannot know if a packet really comes from the claimed source address
- [ ] The router cannot read port numbers, as they belong to the application layer
- [ ] A firewall can only have a single rule for each of the networks it is connected to
- [ ] A firewall can only be used on wired networks and not together with a wireless LAN

## Firewalls
What is SYN flooding?

- [x] Many bogus TCP connections use up resources so real ones get none
- [ ] Many large UDP packets fill up the link so that other traffic is lost
- [ ] Many false ARP replies make hosts send traffic to the wrong machine
- [ ] Many login attempts lock the accounts of all the users in a system

## IDS & IPS
What is the difference between an IDS and an IPS?

- [x] An IDS detects and warns; an IPS also attempts to stop the activity
- [ ] An IDS attempts to stop the activity; an IPS only detects and warns
- [ ] An IDS runs on the hosts only; an IPS runs in the network only
- [ ] An IDS uses signatures only; an IPS uses anomaly detection only

## IDS & IPS
What are the three logical components of an IDS?

- [x] Sensors, analysers, user interface
- [ ] Sensors, firewalls, honeypots
- [ ] Signatures, rules, statistics
- [ ] Hosts, network, controller

## IDS & IPS
What does deep packet inspection look at?

- [x] The contents of the packets, e.g. for known attack strings
- [ ] Only the header fields, but in all layers at the same time
- [ ] The physical signal, e.g. for traces of an eavesdropper
- [ ] The number of packets, e.g. for signs of high load

## IDS & IPS
What does it take to inspect HTTPS traffic?

- [x] Extra root certificates on hosts and a man-in-the-middle for each connection
- [ ] A faster firewall that is able to break the encryption while traffic passes
- [ ] An agreement with each website to hand over their private key when asked
- [ ] Nothing special, because only the headers are encrypted when using HTTPS

## IDS & IPS
What characterises a distributed or hybrid IDS?

- [x] A central analyser combines data from several sensors, on hosts and in the network
- [ ] Each sensor makes its own decision, and none of them share data with the others
- [ ] The analysis is outsourced to many volunteers who each look at a small part
- [ ] It switches between detecting and preventing attacks at randomly chosen times

## IDS & IPS
What is the main weakness of signature detection compared with anomaly detection?

- [x] It only finds attacks that match known patterns
- [ ] It has to learn what normal behaviour looks like
- [ ] It cannot be used in antivirus products at all
- [ ] It needs a central controller to be able to work

## IDS & IPS
A signature is made too short and general. What happens?

- [x] More false alarms, since harmless data matches too
- [ ] Fewer false alarms, since less data is compared
- [ ] More missed attacks, since nothing matches at all
- [ ] No change, since only the number of signatures counts

## IDS & IPS
Which statements about honeypots are true?

- [true] Legitimate users have no reason to access them.
- [true] Outbound traffic from one suggests that it has been compromised.
- [true] They can keep an attacker busy while administrators respond.
- [false] They should contain real customer data to look credible.
  > The information is fabricated.

## IDS & IPS
What does an inline network-based IPS have that a NIDS does not?

- [x] Authority to discard packets and tear down TCP connections
- [ ] The ability to look at transport-layer header fields
- [ ] A database of signatures for known attacks and viruses
- [ ] A user interface that lets administrators see alarms

## IDS & IPS
What are false positives and false negatives in an IDS?

- [x] Positive: harmless activity flagged. Negative: an attack goes undetected.
- [ ] Positive: an attack goes undetected. Negative: harmless activity flagged.
- [ ] Positive: an attack is flagged correctly. Negative: harmless activity is ignored.
- [ ] Positive: two alarms for one attack. Negative: one alarm for two attacks.

## Written
> The protected network is 106.45.221.0/24, with a stateful firewall.

Write the ACL entries that let internal clients use HTTPS on external servers and block everything else.

### Answer
**Out:** allow | src 106.45.221.0/24 | dst outside of 106.45.221.0/24 | TCP | src port >1023 | dst port 443 | flag any
**In:** allow | src outside of 106.45.221.0/24 | dst 106.45.221.0/24 | TCP | src port 443 | dst port >1023 | flag ACK | check connection: yes
**Last:** deny | all | all | all | all | all | all

## Written
Why are host-based and network-based firewalls used together?

### Answer
Layered security. The network firewall protects everything behind it from outside threats. If it is bypassed, or the threat comes from inside, the host firewall is the next layer, with rules tailored to that host.

## Written
Why are false positives and false negatives both a problem?

### Answer
**False positives:** waste time, may block legitimate traffic and lead to alert fatigue, so real alarms are ignored.
**False negatives:** attacks go unnoticed, and the organisation has a false sense of security.

## Written
What is deep packet inspection, and why is it a trade-off?

### Answer
The content of packets is examined, not just headers, so attack strings and viruses can be found. Encrypted traffic must be decrypted by a man-in-the-middle with its own root certificate, which means that the organisation can read everything, including private data. Security is gained at the cost of privacy.
