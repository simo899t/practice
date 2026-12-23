# Lecture 1a: Cybersecurity Fundamentals by AI

## Protection Goals
Which three protection goals make up the CIA triad?

- [x] Confidentiality, Integrity, Availability
  > Authenticity and non-repudiation were added later.
- [ ] Confidentiality, Identity, Authenticity
- [ ] Control, Integrity, Accountability
- [ ] Confidentiality, Integrity, Authorisation

## Protection Goals
Which two protection goals were added to the original triad?

- [x] Authenticity and non-repudiation
- [ ] Authorisation and anonymity
- [ ] Accountability and auditability
- [ ] Privacy and transparency

## Protection Goals
A customer denies ever having placed an order, and the shop cannot prove otherwise. Which goal is missing?

- [x] Non-repudiation
  > It gives proof of origin and delivery, so neither party can later deny the exchange.
- [ ] Confidentiality
- [ ] Availability
- [ ] Integrity

## Protection Goals
An attacker silently changes the amount in a bank transfer. Which goal is violated first and foremost?

- [x] Integrity
  > Improper, undetected modification of information.
- [ ] Availability
- [ ] Confidentiality
- [ ] Non-repudiation

## Risk & Security Mindset
How is the risk of an attack defined in the lecture?

- [x] Probability that the attack succeeds × damage if it does
  > $R_a = p_a \times d_a$
- [ ] Probability that the attack succeeds + damage if it does
- [ ] Damage if it succeeds ÷ cost of the countermeasure
- [ ] Number of vulnerabilities × number of attackers

## Risk & Security Mindset
Attack A succeeds with probability 0.2 and causes 50,000 kr. of damage. Attack B succeeds with probability 0.01 and causes 800,000 kr. Which has the higher risk?

- [x] A, with 10,000 kr. against 8,000 kr.
  > 0.2 × 50,000 = 10,000 and 0.01 × 800,000 = 8,000.
- [ ] B, with 80,000 kr. against 10,000 kr.
- [ ] B, because its damage is the larger one
- [ ] They are equal, at 10,000 kr. each

## Risk & Security Mindset
What are the three steps of working with an attack tree?

- [x] Create the tree, prune the tree, think of countermeasures
- [ ] Create the tree, encrypt the leaves, test the root
- [ ] List the assets, rank the assets, insure the assets
- [ ] Find the root cause, patch it, write the report

## Risk & Security Mindset
Which question is typical of a security mindset?

- [x] What can this do outside of what it is meant to do?
- [ ] How can this be delivered with the fewest features?
- [ ] Which vendor offers the longest support contract?
- [ ] How do most users expect this feature to look?

## Risk & Security Mindset
What does the Swiss Cheese Model illustrate?

- [x] Layered security: one countermeasure can fail, so several are placed in sequence
- [ ] Attack surface: every new feature adds another hole for an attacker to use
- [ ] Weakest link: a system is exactly as secure as its least careful user
- [ ] Open design: a system must stay secure even when its design is public

## Threats & Terminology
What is the difference between security and safety?

- [x] Security protects against attacks; safety protects against unintended errors
- [ ] Security protects against unintended errors; safety protects against attacks
- [ ] Security concerns people and property; safety concerns information only
- [ ] They mean the same, since Danish has just one word for both of them

## Threats & Terminology
What is a vulnerability?

- [x] A weakness that an adversary could exploit or trigger
- [ ] Malicious activity that realises a threat against an asset
- [ ] An event with the potential to adversely impact an asset
- [ ] An entity that intends to conduct malicious activities

## Threats & Terminology
An unpatched server, a possible data theft through it, and the theft actually happening are, in order…

- [x] vulnerability, threat, attack
- [ ] threat, vulnerability, attack
- [ ] vulnerability, attack, threat
- [ ] attack, threat, vulnerability

## Threats & Terminology
Why does the lecture stress assumptions?

- [x] Security only ever holds under the specified assumptions
- [ ] Assumptions make a formal risk analysis unnecessary
- [ ] Assumptions guarantee that a system is 100% secure
- [ ] Attackers have to make the same assumptions as defenders

## Threats & Terminology
Which goals can conflict with anonymity?

- [x] Non-repudiation and authenticity
- [ ] Confidentiality and privacy
- [ ] Availability and integrity
- [ ] Confidentiality and availability

## Threats & Terminology
A countermeasure costs 30,000 kr. and lowers the risk from 100,000 kr. to 80,000 kr. Is it worth it?

- [x] No, it costs more than the 20,000 kr. of risk it removes
  > $L = R_{ac} + C_c - R_{a \neg c} = 80{,}000 + 30{,}000 - 100{,}000 = 10{,}000$: a loss.
- [ ] Yes, because any reduction of risk is worth paying for
- [ ] Yes, because 30,000 kr. is less than the remaining 80,000 kr.
- [ ] No, because a countermeasure has to remove all of the risk

## Kill Chain, STRIDE & Attack Trees
What is the order of the cyber kill chain?

- [x] Reconnaissance → Weaponisation → Delivery → Exploitation → Installation → Command & Control → Actions on Objectives
- [ ] Reconnaissance → Delivery → Weaponisation → Installation → Exploitation → Command & Control → Actions on Objectives
- [ ] Weaponisation → Reconnaissance → Delivery → Exploitation → Command & Control → Installation → Actions on Objectives
- [ ] Reconnaissance → Weaponisation → Exploitation → Delivery → Installation → Actions on Objectives → Command & Control

## Kill Chain, STRIDE & Attack Trees
What does STRIDE stand for?

- [x] Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege
- [ ] Spoofing, Tracking, Reconnaissance, Information Disclosure, Denial of Service, Elevation of Privilege
- [ ] Sniffing, Tampering, Repudiation, Injection, Denial of Service, Exploitation of Privilege
- [ ] Spoofing, Tampering, Replay, Intrusion, Delivery, Escalation of Rights

## Kill Chain, STRIDE & Attack Trees
An ordinary user finds a way to run commands as administrator. Which STRIDE category?

- [x] Elevation of Privilege
- [ ] Tampering
- [ ] Spoofing
- [ ] Repudiation

## Kill Chain, STRIDE & Attack Trees
How are child nodes in an attack tree usually connected?

- [x] By OR; AND-connections must be marked explicitly
- [ ] By AND; OR-connections must be marked explicitly
- [ ] By the order in which the attacker does them
- [ ] By the cost each of them has for the attacker

## Kill Chain, STRIDE & Attack Trees
What should you do with irrelevant paths when pruning an attack tree?

- [x] Cross them out but keep them visible, showing they were considered
- [ ] Delete them completely, so that the tree is easy to read
- [ ] Move them to the root, so that they are considered first
- [ ] Leave them unmarked, since countermeasures will handle them

## Kill Chain, STRIDE & Attack Trees
Which statements about adversaries are true?

- [true] White hats are hired by companies to test security.
- [true] Grey hats act without malicious intent, but are not hired.
- [false] Black hats only work for governments.
  > They act with criminal intent.

## Kill Chain, STRIDE & Attack Trees
What is MITRE ATT&CK?

- [x] A knowledge base of adversarial tactics and techniques
- [ ] A tool for running known exploits against a target
- [ ] A scoring system for how severe vulnerabilities are
- [ ] A certification for security management systems

## Written
Explain briefly the general concept of STRIDE and what each letter stands for.

### Answer
STRIDE is a taxonomy for classifying types of attack, used when looking for threats, e.g. as input for an attack tree.
**S**poofing: pretending to be someone or something you are not.
**T**ampering: modifying something you are not meant to modify.
**R**epudiation: claiming you did not do something.
**I**nformation disclosure: information is exposed to unauthorised people.
**D**enial of service: preventing a service from being provided.
**E**levation of privilege: doing things you are not supposed to be able to do.

## Written
Make an attack tree for changing your grade in the university system. Include at least three paths and two countermeasures. Textual notation is fine.

### Answer
**Goal: change a grade**
1. Use a lecturer's access
1.1 Phish the password → *countermeasure: MFA*
1.2 Use an unlocked laptop → *countermeasure: automatic screen lock*
2. Attack the system directly
2.1 Exploit a known vulnerability → *countermeasure: patching*
3. Get a person to do it
3.1 Impersonate a lecturer to the administration → *countermeasure: verification by a second channel*
Your tree can look different. Check that the root is the attacker's goal, that children are alternatives (OR) unless marked, and that countermeasures are clearly marked.
