# General 5: Exam Style B (written)

## Task 1: Networks
A user says "the Internet is slow". Name the four sources of delay in a router, and state which one varies most with load.

### Answer
Processing delay, queueing delay, transmission delay and propagation delay.
Queueing delay varies most: it is small when La/R is near 0, and grows drastically when La/R approaches 1. Above 1, packets are lost.

## Task 1: Networks
A video call and a file transfer: which transport protocol suits each, and why?

### Answer
**Video call:** UDP. It tolerates some loss but not delay, and a retransmitted packet would arrive too late anyway.
**File transfer:** TCP. Every byte must arrive correctly, and the application is elastic, so it can use whatever throughput it gets.

## Task 2: Transport & security
Your browser shows a padlock on a web shop. What does it guarantee, and what does it not?

### Answer
**Guarantees:** the connection to the domain in the address bar is encrypted and integrity-protected, and the server has a valid certificate for that domain.
**Does not guarantee:** that the shop is honest or that the domain is the one you think. Phishing sites have padlocks too. Only 11% in the study interpreted it correctly.

## Task 3: WiFi & VPN
You work from a café with open WiFi and use a VPN (IPsec, ESP, tunnel mode) to the company. What can another guest see? What can the café's router see? What is not protected?

### Answer
Both only see encrypted datagrams between you and the VPN gateway: that you use a VPN, how much you send and when, but not the content, the real destinations or ports.
**Not protected:** the traffic beyond the VPN gateway, unless it is also encrypted with e.g. TLS. Nor does it protect against phishing, malware or someone looking over your shoulder.

## Task 3: Firewall
> ACL from top to bottom: (1) allow | any → 10.1.1.10 | TCP | dst port 443. (2) deny | any → 10.1.1.0/24 | all. (3) allow | 10.1.1.0/24 → any | TCP. (4) deny | all.

What happens to each packet, if the filter is stateless? a) From outside to 10.1.1.10:443. b) From outside to 10.1.1.10:22. c) From 10.1.1.20 to an external web server. d) The web server's reply to 10.1.1.20. How do you fix the problem?

### Answer
a) Allowed by rule 1.
b) Dropped by rule 2.
c) Allowed by rule 3.
d) Dropped by rule 2, so internal clients never get replies.
**Fix:** before rule 2, allow incoming TCP to ports >1023 with the ACK bit set, or better: use a stateful filter with "check connection", so only replies to existing connections are let in.

## Task 4: Risk & attack trees
> A student association keeps its members' names, e-mails and payment details in a shared spreadsheet, with a link that everyone on the board has.

Draw an attack tree (textual is fine) for "Get hold of the member data", with at least three branches and a countermeasure for each. Which countermeasure would you prioritise, and why?

### Answer
**Get hold of the member data**
1. Get the link
1.1 It is forwarded or found in an old mail → *personal access instead of an open link*
1.2 A former board member still has it → *remove access when people leave*
2. Take over a board member's account
2.1 Phishing → *MFA or passkeys*
2.2 Reused password → *password manager*
3. Access to a device
3.1 Unlocked laptop → *automatic screen lock*
**Priority:** replace the open link with personal access. It is free, removes the most likely path and makes it possible to revoke access. Also collect less: payment details hardly belong in a spreadsheet (minimise).

## Task 4: Vulnerabilities
> Vulnerability A: AV:N / AC:L / PR:N / UI:N / C:H / I:H / A:H. Vulnerability B: AV:P / AC:H / PR:H / UI:R / C:H / I:N / A:N.

Explain which one you patch first. How could the context change your priority?

### Answer
**A first:** it can be exploited over the network, with low complexity, without privileges or user interaction, and hits all three protection goals.
**B** requires physical access, high privileges and help from a user.
**Context:** risk is probability × damage. If A is on an isolated test machine with no network access, and B is on laptops with trade secrets that often travel, B could matter more.

## Task 5: Human factors
> A new system requires employees to approve a push notification each time they open a document, on average 60 times per day.

Assess the solution using the usability metrics, and name a likely security problem. Suggest an improvement.

### Answer
**Effectiveness:** probably high, as people do manage to open documents. **Efficiency:** poor, with 60 interruptions a day. **Satisfaction:** poor, as it disturbs the primary task.
**Security problem:** habituation. People approve without thinking, including when it is an attacker who triggers the notification.
**Improvement:** risk-based authentication, which only asks when something is unusual, or single sign-on with one strong login a day.

## Task 6: Privacy by design
> A municipality wants to install sensors that count people in a park. The supplier suggests cameras with facial recognition and storage for 5 years.

Use at least four privacy design strategies to improve the solution.

### Answer
**Minimise:** count only, with no faces. Use simple motion sensors, and delete raw data at once.
**Abstract:** store only the number per hour, not individual events.
**Hide:** encrypt the data and restrict who can access it.
**Separate:** process locally in the sensor, instead of sending images to a central server.
**Inform:** signs in the park explaining what is measured and why.
**Demonstrate:** document and audit that no images are stored.

## Task 6: Privacy
"We hash the CPR numbers, so the dataset is anonymous." What is wrong with the claim?

### Answer
There are few possible CPR numbers, so an attacker can hash them all and look up the result, just like with PINs. In practice, the hash is therefore reversible.
Even if it were not, the hash is a fixed pseudonym that links a person's records, and quasi-identifiers such as age and postcode can still identify people. It is pseudonymisation at best, not anonymisation.
