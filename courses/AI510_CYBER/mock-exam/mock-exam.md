# Mock Exam (official)

## 1.1 HTTP trace
> ![](assets/trace-app-transport.png)

What type of switching is used by the protocols in the trace? (1 point)

### Answer
Packet switching

## 1.2 HTTP trace
> ![](assets/trace-app-transport.png)

Which version of HTTP is used in the connection? (1 point)

### Answer
HTTP 1.1

## 1.3 HTTP trace
> ![](assets/trace-app-transport.png)

Which operating system does the server seem to run? (1 point)

### Answer
Ubuntu
Where to look: the Server header, nginx/1.10.3 (Ubuntu).

## 1.4 HTTP trace
> ![](assets/trace-app-transport.png)

Which website is being requested in this trace? (1 point)

### Answer
http.badssl.com
Where to look: Full request URI. The official solution writes https://, but the trace shows http:// on port 80.

## 1.5 HTTP trace
> ![](assets/trace-app-transport.png)

What is the response code sent by the web server? What does it mean? (1 point)

### Answer
200 OK, request succeeded

## 1.6 HTTP trace
> ![](assets/trace-app-transport.png)

What size does the delivered HTTP chunk have? (1 point)

### Answer
483 bytes
Where to look: File Data. 305 bytes were transferred with gzip, which unpack to 483 bytes.

## 1.7 HTTP trace
> ![](assets/trace-app-transport.png)

The trace shows another file was loaded from the same server. Which file was that? (1 point)

### Answer
/style.css

## 1.8 HTTP trace
> ![](assets/trace-app-transport.png)

Considering the content of this website is static and the same request to the server had been made again right after the one seen in the trace, what would likely be the response code? (1 point)

### Answer
304
Worth knowing: this is the official answer. The trace also has Cache-Control: no-store, which tells the browser not to keep a copy, and in that case you would see 200 again. In the exam, state your assumption.

## 2.1 Transport layer
> ![](assets/trace-app-transport.png)

Considering the acknowledgement number of the selected TCP packet, how many bytes of data has which party (server, client) received? (1 point)

### Answer
The server has received 349 bytes of data.
Why: the packet comes from port 80, so the server is the sender, and its ACK number is 350, the next byte it expects.

## 2.2 Transport layer
> ![](assets/trace-app-transport.png)

Considering the acknowledgement number of the selected TCP packet, what does the next respective party expect as sequence number in the response? (1 point)

### Answer
The server expects 350 as the next sequence number.

## 2.3 Transport layer
> ![](assets/trace-app-transport.png)

What is the source port of the TCP connection? (1 point)

### Answer
80

## 2.4 Transport layer
> ![](assets/trace-app-transport.png)

What is the destination port of the TCP connection? (1 point)

### Answer
40564

## 2.5 Transport layer
> ![](assets/trace-app-transport.png)

How much data was transmitted in the TCP packet? (1 point)

### Answer
600 bytes
Where to look: TCP Segment Len, not the frame's 666 bytes.

## 3.1 Network & link layer
> ![](assets/trace-network-link.png)

What is the server IP address in the trace? (1 point)

### Answer
104.154.89.105

## 3.2 Network & link layer
> ![](assets/trace-network-link.png)

What is the client IP address in the trace? (1 point)

### Answer
192.168.64.2

## 3.3 Network & link layer
> ![](assets/trace-network-link.png)

What is the source MAC address? (1 point)

### Answer
82:a9:97:62:24:64

## 3.4 Network & link layer
> ![](assets/trace-network-link.png)

What is the destination MAC address? (1 point)

### Answer
7e:97:8b:de:37:86

## 4.1 User authentication
> Password policy for an online service:
> • Your password must be at least 16 characters long
> • Your password must not be a common password or be found in a data breach online
> • Your password must be changed every 30 days

Based on evidence from research that was discussed in the lecture, what are good, what are bad aspects of this password policy? (2 points)

### Answer
**Good:** 16 characters and a blocklist.
**Bad:** changing it every 30 days.
Why: expiry gives little security, and leads to weaker, predictable passwords.

## 4.2 User authentication
You are tasked with implementing the rule "Your password must not be a common password or be found in a data breach online". How could you do this in practice? (1 point)

### Answer
In general, using blocklists built from breaches. Services also exist to do this, e.g. haveibeenpwned offers an API.

## 4.3 User authentication
> Password composition policy:
> • The password must be between 12 and 64 characters long
> • The password may only contain English letters, i.e. capital letters (A–Z) and lower case letters (a–z), as well as numbers (0–9)

What is the size of the theoretical password space of passwords created under this policy? It is sufficient to give the formula with values set in. (1 point)

### Answer
$P = \sum_{l \in \{12, 13, \ldots, 63, 64\}} 62^l$
$|A| = 26 + 26 + 10 = 62$ (upper case, lower case, digits)

## 5.1 Human factors
You are hired to investigate an attack on a company. A computer on the company's network seems to have been compromised using a link in a phishing email that led to a malicious website where malware was downloaded automatically. Which stage of the cyber kill chain does sending this message correspond to? (1 point)

### Answer
Delivery

## 5.2 Human factors
> A computer was compromised through a link in a phishing email.

The email differs only very little from an email that is typically sent by an external service the company uses. Specifically, only the link differs from what one would expect. Which technique was likely used in the creation of the phishing email? (1 point)

### Answer
Clone phishing

## 5.3 Human factors
> A computer was compromised through a link in a phishing email that led to malware. ![](assets/attack-tree.png)

As response, the CEO wants to make two-factor authentication mandatory. Add this countermeasure to the attack tree. Both textual and graphical notation are accepted. (1 point)

### Answer
**Compromise computer**
1. Compromise through malware
2. Compromise through access with password
→ Countermeasure: mandatory 2FA (belongs to branch 2 only)

## 5.4 Human factors
> Attack tree: *Compromise computer* ← (1) through malware, or (2) through access with password, where mandatory 2FA is the countermeasure on (2). The attack came through a phishing link that led to malware being downloaded automatically.

Argue based on the attack tree how effective two-factor authentication is in preventing this scenario in the future. (1 point)

### Answer
The attack is not prevented. Clicking on links and executing malware does not depend on authenticating, so 2FA does not come into play.

## 6.1 Privacy
> ![](assets/table1-population.png)

The direct identifiers are removed, and age and zip code are used as quasi-identifiers. Which k in terms of k-anonymity is reached for this data set? (1 point)

### Answer
The dataset is 2-anonymous (the Child/1994 combination appears only twice).
All groups: Child/2000: 5, Adult/2000: 6, Adult/1996: 2, Child/1996: 2, Adult/1994: 3, Child/1994: 2.

## 6.2 Privacy
> ![](assets/table1-population.png)

Age and zip code are the quasi-identifiers. If only non-perturbative methods are to be used, what modifications are necessary to achieve 5-anonymity? Describe which methods you would use and what each achieves. (2 points)

### Answer
**Official answer:** suppress the age for all entries with zip code 1996 and 1994, and for Gunnar Eriksson suppress the zip code as well.
Why it works: 1996 has only 4 records and 1994 has 5. With both values suppressed, Gunnar can count in either group.
**Alternative:** generalise 1994 and 1996 to 199X and suppress the age there. This gives one group of 9, besides the groups of 5 and 6.

## 6.3 Privacy
> Sample drawn from the population: ![](assets/table2-sample.png)

Using age and zip code as quasi-identifiers, are there any sample uniques in the dataset? (1 point)

### Answer
Yes, the first entry, Sigrid Thompson.
She is the only Child/2000 in the sample.

## 6.4 Privacy
> An attempt at making the population dataset 4-anonymous (age and zip code are the quasi-identifiers): ![](assets/table3-anonymised.png)

Which techniques were used for the attempt? Was the attempt successful? (2 points)

### Answer
Suppression of the age for all entries with zip code 1994 and 1996, except for one adult. The attempt was successful.
Note: this assumes that * can be any value, so Gunnar (Adult, 1994) matches the four suppressed 1994 records.

## 6.5 Privacy
> ![](assets/table3-anonymised.png)

The Diagnosis column is the sensitive data. Which l as level of l-diversity is reached? (1 point)

### Answer
2-diversity is reached.
Child/2000 has COVID and Influenza, 1996 has Sinusitis and Influenza, and 1994 has COVID and Sinusitis. Adult/2000 has three.
