# Lecture 11a: Attacking Systems by AI

## 1.1 Web trace
> ![](assets/trace.png)

What does the client change from request to request, and what do the server's response codes show? (1 point)

### Answer
The invoice number in the URL (id = 1043, 1044, 1045). The server answers 200 OK every time, so it delivers all three invoices.

## 1.2 Web trace
> ![](assets/trace.png)
> Only invoice 1043 belongs to the logged-in customer.

Which risk from the OWASP Top 10 is this, and how should it be fixed? (2 points)

### Answer
**Broken access control.** The server must check for every request that the invoice belongs to the logged-in user (the session), and otherwise answer 403.
Numbers that are hard to guess are not enough on their own, as this only hides the problem.

## 1.3 Web trace
> ![](assets/trace.png)

Which other security problem does the trace show? (1 point)

### Answer
The site uses HTTP without encryption, so anyone on the path can read the invoices and copy the session cookie (cryptographic failures).

## 2.1 Kill chain
Which stage of the cyber kill chain is it? a) An attacker scans a network for open ports. b) A backdoor is set up to survive a reboot. c) Malware asks an external server for instructions. d) The customer database is copied out. (2 points)

### Answer
a) Reconnaissance
b) Installation
c) Command & Control
d) Actions on Objectives

## 3.1 CVE & CVSS
What is the difference between CVE and CVSS? (1 point)

### Answer
CVE gives each publicly known vulnerability a unique ID. CVSS scores how severe it is, from 0 to 10.

## 3.2 CVE & CVSS
> AV:N / AC:L / PR:N / UI:R / S:U / C:H / I:N / A:N

Explain in words what this CVSS vector says about the vulnerability. (2 points)

### Answer
It can be exploited over the **network** (AV:N), with **low complexity** (AC:L) and **without privileges** (PR:N), but a **user must do something**, e.g. click a link (UI:R).
Only the vulnerable component is affected (S:U). The impact on **confidentiality is high**, while integrity and availability are not affected.

## 3.3 CVE & CVSS
> Vulnerability A: AV:N / AC:L / PR:N / UI:N / C:H / I:H / A:H. Vulnerability B: AV:P / AC:H / PR:H / UI:R / C:H / I:N / A:N.

Which one do you patch first, and how could the context change your priority? (2 points)

### Answer
**A first.** It can be exploited remotely and easily, without privileges or a user, and it affects all three goals. B requires physical access.
**Context:** risk is probability × damage. If A is on an isolated test machine and B is on laptops with trade secrets that travel a lot, B can matter more.

## 4.1 OWASP Top 10
Someone types ' or 1=1 -- in the password field and gets in. Explain what has happened. (1 point)

### Answer
SQL injection. The input became part of the database query: "or 1=1" makes the condition always true, and "--" turns the rest into a comment.

## 4.2 OWASP Top 10
How can SQL injection be prevented? (1 point)

### Answer
By keeping data and code apart with prepared (parameterised) statements. Input validation and a web application firewall are extra layers.

## 4.3 OWASP Top 10
A site prints the value of a URL parameter directly on the page. What is this vulnerability called, and what can an attacker do? (1 point)

### Answer
Cross-site scripting (XSS). The attacker can send a link containing a script, which then runs in the victim's browser and can e.g. steal the session cookie.

## 4.4 OWASP Top 10
Which OWASP risk is it? a) Default passwords are unchanged, and debug mode is on. b) The server runs an operating system that no longer gets updates. c) A server fetches any URL a user gives it, including internal addresses. (1 point)

### Answer
a) Security misconfiguration
b) Vulnerable and outdated components
c) Server-side request forgery (SSRF)

## 5.1 Tools & disclosure
What are Nmap, Nessus and Metasploit used for? (1 point)

### Answer
**Nmap:** finding hosts and open ports.
**Nessus:** scanning for known vulnerabilities.
**Metasploit:** running exploits.

## 5.2 Tools & disclosure
Describe how responsible, coordinated disclosure works. (1 point)

### Answer
The researcher tells the vendor privately and gives it time to fix the flaw, typically 90 days. The details are published once there is a patch, or when the time has run out.
