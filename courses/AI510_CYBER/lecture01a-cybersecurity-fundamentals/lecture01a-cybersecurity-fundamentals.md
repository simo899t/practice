# Lecture 1a: Cybersecurity Fundamentals by AI

## 1.1 Protection goals
Name the three protection goals of the CIA triad, and explain each in one sentence. (1 point)

### Answer
**Confidentiality:** information is not disclosed to unauthorised people.
**Integrity:** information is not changed improperly or without being noticed.
**Availability:** information and services can be used when they are needed.

## 1.2 Protection goals
Which two protection goals were later added to the triad? (1 point)

### Answer
Authenticity and non-repudiation

## 1.3 Protection goals
A customer denies ever having placed an order, and the shop cannot prove otherwise. Which protection goal is missing? Explain in one sentence. (1 point)

### Answer
Non-repudiation: there is no proof of origin, so a party can deny the exchange afterwards.

## 1.4 Protection goals
Give an example of a situation where a protection goal conflicts with anonymity. (1 point)

### Answer
Non-repudiation: a system that can prove who sent a message cannot also keep the sender anonymous.
Also valid: authenticity, which requires that the sender's identity can be checked.

## 2.1 Risk
> Attack A succeeds with probability 0.2 and causes 50,000 kr. of damage. Attack B succeeds with probability 0.01 and causes 800,000 kr. of damage.

Which attack has the higher risk? Show the calculation. (1 point)

### Answer
Attack A.
$R_A = 0.2 \times 50{,}000 = 10{,}000$ kr. and $R_B = 0.01 \times 800{,}000 = 8{,}000$ kr.

## 2.2 Risk
A countermeasure costs 30,000 kr. and lowers the risk from 100,000 kr. to 80,000 kr. Is it worth it? Explain. (1 point)

### Answer
No. It removes 20,000 kr. of risk but costs 30,000 kr., which is a loss of 10,000 kr.
$L = R_{ac} + C_c - R_{a \neg c} = 80{,}000 + 30{,}000 - 100{,}000 = 10{,}000$

## 2.3 Risk
What does the Swiss Cheese Model illustrate? Explain in 1-2 sentences. (1 point)

### Answer
Layered security. Every countermeasure has holes, so several are placed behind each other, and an attack only succeeds if it gets through all of them.

## 3.1 Threats
> A server has not been patched. Someone could use this to steal the customer database. Last night, someone did.

Name the vulnerability, the threat and the attack. (1 point)

### Answer
**Vulnerability:** the missing patch.
**Threat:** the possible theft of the database.
**Attack:** the theft last night.

## 3.2 Threats
What is the difference between security and safety? Explain in 1-2 sentences. (1 point)

### Answer
Security protects against intentional attacks, while safety protects against unintended errors and accidents.

## 3.3 Threats
What does each letter in STRIDE stand for? (2 points)

### Answer
**S**poofing, **T**ampering, **R**epudiation, **I**nformation disclosure, **D**enial of service, **E**levation of privilege.

## 3.4 Threats
Which STRIDE category does each of the following belong to? a) An ordinary user finds a way to run commands as administrator. b) An e-mail is sent with a forged sender. c) A website is flooded with requests until it stops responding. (1 point)

### Answer
a) Elevation of privilege
b) Spoofing
c) Denial of service

## 4.1 Kill chain & attack trees
List the seven stages of the cyber kill chain in the right order. (2 points)

### Answer
1. Reconnaissance
2. Weaponisation
3. Delivery
4. Exploitation
5. Installation
6. Command & Control
7. Actions on Objectives

## 4.2 Kill chain & attack trees
What are the three steps of working with an attack tree? (1 point)

### Answer
Create the tree, prune the tree, and think of countermeasures.

## 4.3 Kill chain & attack trees
How are child nodes in an attack tree connected if nothing is marked? What does this mean for the attacker? (1 point)

### Answer
By OR, so it is enough for the attacker to succeed with one of them. AND must be marked explicitly.

## 4.4 Kill chain & attack trees
Make an attack tree for changing your grade in the university system. Include at least three paths and two countermeasures. Textual notation is accepted. (2 points)

### Answer
**Goal: change a grade**
1. Use a lecturer's access
1.1 Phish the password → *countermeasure: MFA*
1.2 Use an unlocked laptop → *countermeasure: automatic screen lock*
2. Exploit a known vulnerability in the system → *countermeasure: patching*
3. Impersonate a lecturer to the administration → *countermeasure: verification by a second channel*
Your tree can look different. Check that the root is the attacker's goal and that the countermeasures are clearly marked.

## 5.1 Adversaries
What is the difference between white hats, grey hats and black hats? One sentence for each. (1 point)

### Answer
**White hats** are hired to test security.
**Grey hats** act without permission, but also without malicious intent.
**Black hats** act with criminal intent.
