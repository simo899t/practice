# Lecture 11a: Attacking Systems by AI

## Kill Chain
An attacker sends an e-mail with a malicious link. Which stage of the kill chain?

- [x] Delivery
- [ ] Weaponisation
- [ ] Exploitation
- [ ] Reconnaissance

## Kill Chain
The malware has been run, and the attacker now sets up a backdoor to survive a reboot. Which stage?

- [x] Installation
- [ ] Command & Control
- [ ] Delivery
- [ ] Actions on Objectives

## Kill Chain
An attacker scans a company's network for open ports. Which stage?

- [x] Reconnaissance
- [ ] Weaponisation
- [ ] Delivery
- [ ] Exploitation

## Kill Chain
The attacker copies the customer database out of the network. Which stage?

- [x] Actions on Objectives
- [ ] Command & Control
- [ ] Installation
- [ ] Exploitation

## Kill Chain
What is an exploit's persistence about?

- [x] How long it survives: until logout, reboot, reset, or even beyond
- [ ] How many machines it can spread to before someone detects it
- [ ] How many times the attacker has to try before it succeeds
- [ ] How long it takes before the vendor has released a patch

## CVE & CVSS
What is CVE?

- [x] A public database of publicly disclosed vulnerabilities, each with a unique ID
- [ ] A scale from 0 to 10 that indicates how severe a given vulnerability is
- [ ] A list of the ten most critical security risks for web applications
- [ ] A framework with ready-made exploits for a wide range of systems

## CVE & CVSS
A vulnerability has a CVSS score of 7.5. How severe is it?

- [x] High
  > 7.0–8.9
- [ ] Critical
  > 9.0–10.0
- [ ] Medium
  > 4.0–6.9
- [ ] Low
  > 0.1–3.9

## CVE & CVSS
What does AV:N mean in a CVSS vector?

- [x] The vulnerability can be exploited over the network
- [ ] The vulnerability has no known attack vector
- [ ] The attacker needs no privileges to exploit it
- [ ] The availability of the system is not affected

## CVE & CVSS
> AV:N / AC:L / PR:N / UI:R / S:U / C:H / I:N / A:N

Which statements about this vulnerability are true?

- [true] It can be exploited remotely.
- [true] A user has to do something, e.g. click a link.
- [true] Confidentiality is highly impacted.
- [false] The attacker needs an account with low privileges.
  > PR:N means none are required.
- [false] The system may go down.
  > A:N means availability is not impacted.

## CVE & CVSS
What does Scope: Changed mean?

- [x] Resources beyond the vulnerable component are affected
- [ ] The score has been changed since it was first published
- [ ] The vulnerability affects several versions of the product
- [ ] The attacker needs to change the configuration first

## CVE & CVSS
All else being equal, which attack vector gives the highest score?

- [x] Network
- [ ] Adjacent network
- [ ] Local
- [ ] Physical

## OWASP Top 10
A user changes `?account=17` to `?account=18` in the address bar and sees another customer's data. Which risk?

- [x] Broken access control
- [ ] Injection
- [ ] Security misconfiguration
- [ ] Cryptographic failure

## OWASP Top 10
A website sends passwords over HTTP and stores them as MD5. Which risk?

- [x] Cryptographic failures
- [ ] Broken access control
- [ ] Insecure design
- [ ] Logging and monitoring failures

## OWASP Top 10
Someone types `' or 1=1 --` in the password field and gets in. What has happened?

- [x] SQL injection: the input changed the database query itself
- [ ] Brute force: the input was one of the most common passwords
- [ ] Cross-site scripting: the input ran as a script in the browser
- [ ] Session hijacking: the input contained another user's session ID

## OWASP Top 10
What does `--` do in that input?

- [x] Turns the rest of the query into a comment
- [ ] Subtracts one from the user's ID number
- [ ] Separates the username from the password
- [ ] Ends the connection to the database server

## OWASP Top 10
A site prints `$_GET['user']` directly on the page. What is the risk?

- [x] Cross-site scripting: a link can carry a script that runs in the victim's browser
- [ ] SQL injection: a link can carry a query that is run by the website's database
- [ ] Server-side request forgery: the server fetches an address the attacker chose
- [ ] Path traversal: the attacker can fetch files from outside the web directory

## OWASP Top 10
Debug mode is left on in production, and default passwords are unchanged. Which risk?

- [x] Security misconfiguration
- [ ] Insecure design
- [ ] Vulnerable and outdated components
- [ ] Software and data integrity failures

## OWASP Top 10
A web shop runs on a server OS that no longer gets updates. Which risk?

- [x] Vulnerable and outdated components
- [ ] Security misconfiguration
- [ ] Insecure design
- [ ] Injection

## OWASP Top 10
Software updates are installed without checking a signature. Which risk?

- [x] Software and data integrity failures
- [ ] Cryptographic failures
- [ ] Broken access control
- [ ] Identification and authentication failures

## OWASP Top 10
A server fetches any URL a user gives it, including internal addresses. Which risk?

- [x] Server-side request forgery (SSRF)
- [ ] Cross-site request forgery (CSRF)
- [ ] Cross-site scripting (XSS)
- [ ] Injection (SQL)

## OWASP Top 10
Why is insecure design the most expensive risk to fix later?

- [x] The flaw lies in the foundation, so security must be considered from the start
- [ ] It can only be found by hiring external hackers to test the finished system
- [ ] It always leads to a fine, as the law requires a secure design from day one
- [ ] It affects the hardware, so all of the servers will have to be replaced

## OWASP Top 10
Why are logging and monitoring failures on the list, though they are not vulnerabilities in themselves?

- [x] They make it easier for attackers to remain undetected
- [ ] They make the system slower, so that users give up
- [ ] They reveal passwords to anyone who visits the site
- [ ] They let attackers run code on the logging server

## Tools & Disclosure
Match the tools.

- [x] Nmap: finds hosts and open ports. Nessus: finds known vulnerabilities. Metasploit: runs exploits.
- [ ] Nmap: runs exploits. Nessus: finds hosts and open ports. Metasploit: finds known vulnerabilities.
- [ ] Nmap: finds known vulnerabilities. Nessus: runs exploits. Metasploit: finds hosts and open ports.
- [ ] Nmap: cracks passwords. Nessus: captures packets. Metasploit: scores vulnerabilities.

## Tools & Disclosure
What is responsible, coordinated disclosure?

- [x] The vendor is told first and gets time to fix it, typically 90 days
- [ ] The public is told first, so that users can protect themselves quickly
- [ ] Only the authorities are told, and they decide who else gets to know
- [ ] The vulnerability is sold to whoever offers to pay the most for it

## Tools & Disclosure
Why do bounties for remote exploits pay far more than those needing physical access?

- [x] Remote attacks scale and can be done anonymously from anywhere
- [ ] Remote attacks are always easier to discover for researchers
- [ ] Physical attacks are not covered by any bug bounty programme
- [ ] Physical attacks can never lead to a full system compromise

## Written
Explain injection and how it can be prevented, using SQL as the example.

### Answer
Untrusted input is passed to an interpreter and is read as code. If a login query is built by joining strings, `' or 1=1 --` makes the condition always true and comments out the rest.
**Prevention:** keep data and code apart with prepared (parameterised) statements, and validate input. A WAF can be an extra layer.

## Written
A researcher finds a serious flaw in your company's software. Describe how the process should ideally run, and what may happen if you ignore the report.

### Answer
The researcher reports it to you privately. You confirm it, and agree on a time frame (typically 90 days, may be extended). You develop, test and release a patch. Then the details are published, often with a CVE number and credit or a bounty.
If you ignore the report, the researcher may publish anyway to put pressure on you, and exploits may appear before there is a patch.
