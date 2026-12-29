# Lecture 7: User Authentication & Access Control by AI

## 1.1 Authentication basics
Name the three authentication factors, with one example of each. (1 point)

### Answer
**Knowledge:** a password
**Possession:** a security key such as a Yubikey
**Inherence:** a fingerprint

## 1.2 Authentication basics
Which of the following is two-factor authentication? a) Password and security question. b) Password and Yubikey. c) Fingerprint and face scan. Explain in one sentence. (1 point)

### Answer
Only b), because it combines two different factors (knowledge and possession). a) is knowledge twice, and c) is inherence twice.

## 1.3 Authentication basics
What is the difference between authentication and authorisation? (1 point)

### Answer
Authentication checks who you are. Authorisation decides what you may do afterwards.

## 1.4 Authentication basics
Give one advantage and one disadvantage of Single Sign-On. (1 point)

### Answer
**Advantage:** the user only has to manage one secret.
**Disadvantage:** it is a single point of failure. Also valid: the provider sees where you log in.

## 2.1 Password space
> The password must be between 10 and 20 characters long and may only contain lower case letters (a-z) and digits (0-9).

What is the size of the theoretical password space? It is sufficient to give the formula with values set in. (1 point)

### Answer
$P = \sum_{l=10}^{20} 36^l$
$|A| = 26 + 10 = 36$

## 2.2 Password space
What is the difference between the theoretical and the practical password space? (1 point)

### Answer
The theoretical space is all passwords that the policy allows. The practical space is the ones that people actually choose, which is much smaller and is measured empirically.

## 2.3 Password space
What is the difference between throttled and unthrottled guessing? (1 point)

### Answer
Throttled guessing goes through the login, where the number of attempts can be limited. Unthrottled guessing is done offline on stolen password hashes, limited only by the attacker's hardware.

## 2.4 Password space
> A stolen database contains unsalted MD5 hashes of random 8-digit PINs.

Which guessing attack would you choose, and why? (1 point)

### Answer
Brute force. The space is small ($10^8$) and MD5 is fast. As the PINs are random, a wordlist gives no advantage.

## 3.1 Policy & storage
> Password policy for an online service:
> • At least 10 characters with an upper case letter, a lower case letter, a digit and a special character
> • The password must be changed every 60 days
> • Passwords are stored as unsalted SHA-256 hashes

Based on evidence from research that was discussed in the lecture, assess the policy and the storage. (2 points)

### Answer
**Bad:** the composition rules, which confuse users and have less effect than expected.
**Bad:** the expiry, which gives little security and leads to predictable variations.
**Bad:** the storage. SHA-256 is fast, and without a salt equal passwords get equal hashes. Use argon2 with a salt.
**Good:** there is a minimum length, but longer would be better. A blocklist is missing.

## 3.2 Policy & storage
What is the difference between a salt and a pepper? (1 point)

### Answer
A salt is unique per password and not secret. A pepper is the same for the whole system, secret, and stored separately from the password data.

## 3.3 Policy & storage
What is password stuffing, and what can a) the user and b) the service do against it? (1 point)

### Answer
Trying credentials leaked from one service on other services.
a) Use unique passwords, e.g. with a password manager.
b) Check against leaked passwords, limit the rate, or require a second factor when the login looks unusual.

## 4.1 Capture attacks
What is a smudge attack, and when does it take place compared to shoulder surfing? (1 point)

### Answer
Reading a PIN or pattern from the finger marks on a touchscreen. It takes place *after* the password was entered, while shoulder surfing takes place during entry.

## 4.2 Capture attacks
A bank asks for the 2nd, 5th and 7th character of your password. What is the purpose? (1 point)

### Answer
Someone who observes one login does not learn the whole password. This is called portfolio authentication (masked passwords).

## 5.1 Passkeys & graphical passwords
Explain why passkeys resist both phishing and server breaches. (2 points)

### Answer
**Phishing:** the signed challenge includes the domain, so a signature made on a fake site does not work on the real one.
**Breach:** the server only stores public keys, so there is no secret to steal or guess.

## 5.2 Passkeys & graphical passwords
> A graphical scheme shows 6 grids of 12 images each. The user picks the right image in each grid.

What is the size of the theoretical password space, and what is the main advantage of such a scheme? (1 point)

### Answer
$P = 12^6$
Pictures are easier to remember than words, and recognising is easier than recalling.

## 6.1 Access control
Which access control model is described? a) The owner of a file decides who can read it. b) Access follows security clearances and cannot be passed on. c) "Employees can view internal pages if they are on the company premises." (1 point)

### Answer
a) Discretionary access control (DAC)
b) Mandatory access control (MAC)
c) Attribute-based access control (ABAC), as the environment is taken into account
