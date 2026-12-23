# Lecture 7: User Authentication & Access Control by AI

## Authentication Basics
What are the three authentication factors?

- [x] Inherence, possession, knowledge
- [ ] Identity, permission, knowledge
- [ ] Inherence, encryption, location
- [ ] Possession, authority, behaviour

## Authentication Basics
What is the order of phases in the user access control procedure?

- [x] Identification → Authentication → Verification → Authorisation
- [ ] Authentication → Identification → Authorisation → Verification
- [ ] Identification → Authorisation → Authentication → Verification
- [ ] Verification → Identification → Authentication → Authorisation

## Authentication Basics
Which of these is a behavioural biometric?

- [x] Walking gait
- [ ] Fingerprint
- [ ] Palm-vein pattern
- [ ] Smart card

## Authentication Basics
Which combination is real two-factor authentication?

- [x] Password and a Yubikey
  > Knowledge plus possession.
- [ ] Password and a security question
  > Both are knowledge.
- [ ] PIN and a graphical password
  > Both are knowledge.
- [ ] Fingerprint and face scan
  > Both are inherence.

## Authentication Basics
What kind of scheme is a security question?

- [x] Cued recall
- [ ] Free recall
- [ ] Recognition
- [ ] Possession

## Authentication Basics
Which statements about Single Sign-On are true?

- [true] The user manages one secret for one verifier.
- [true] It is a single point of failure.
- [true] It can be combined with any authentication scheme.
- [false] It removes all privacy concerns.
  > You must trust the SSO provider, who sees where you log in.

## Guessing Attacks
A PIN may have length 4 or 5. How large is the theoretical password space?

- [x] 110,000
  > $10^4 + 10^5$
- [ ] 100,000
- [ ] 10,000
- [ ] 1,000,000

## Guessing Attacks
How large is the theoretical password space for digits only with length 8, 9 or 10?

- [x] 11,100,000,000
  > $10^8 + 10^9 + 10^{10}$
- [ ] 10,000,000,000
- [ ] 1,110,000,000
- [ ] 27,000,000,000

## Guessing Attacks
What is the practical password space?

- [x] The passwords people typically choose, measured empirically
- [ ] The passwords the scheme allows, computed as a formula
- [ ] The passwords an attacker can test within one single day
- [ ] The passwords stored in the database of a given service

## Guessing Attacks
What separates throttled from unthrottled guessing?

- [x] Throttled needs the verifier and is rate-limited; unthrottled works on stolen password data
- [ ] Throttled works on stolen password data; unthrottled needs the verifier and is rate-limited
- [ ] Throttled uses a wordlist with mangling rules; unthrottled tries all the possible passwords
- [ ] Throttled targets one specific user; unthrottled targets all of the users of a service

## Guessing Attacks
What is password stuffing?

- [x] Trying credentials leaked in one breach on other services
- [ ] Trying the most common passwords on an arbitrary service
  > That is a trawling attack.
- [ ] Trying every possible password of a certain length
- [ ] Trying passwords built from facts about the victim

## Guessing Attacks
Roughly how many guesses should a password withstand to be secure against online attacks?

- [x] $10^6$
- [ ] $10^2$
- [ ] $10^{14}$
- [ ] $10^{20}$

## Guessing Attacks
Why is brute force the right attack on unsalted MD5 hashes of random 8-digit PINs?

- [x] The space is small and the choice is random, so a wordlist has no advantage
- [ ] MD5 can be reversed directly, so there is no need to test any candidates
- [ ] Users choose predictable PINs, so all of the common ones are tried first
- [ ] The PINs are salted, so precomputed tables are of no use to the attacker

## Guessing Attacks
What does the Hashcat rule `c` do to the word `cybersecurity`?

- [x] Gives Cybersecurity
- [ ] Gives cybersecurityc
- [ ] Gives CYBERSECURITY
- [ ] Gives ytirucesrebyc

## Guessing Attacks
How does the rule `T0` differ from `c`?

- [x] T0 toggles the first letter's case; c always capitalises it
- [ ] T0 always capitalises the first letter; c toggles its case
- [ ] T0 appends the digit 0; c appends the letter c
- [ ] T0 removes the first letter; c copies the first letter

## Guessing Attacks
Employees use a name followed by `!` or a digit. You have a list of names. What do you do?

- [x] Run the wordlist with append rules for ! and each digit
- [ ] Run a mask attack over all passwords of up to 16 characters
- [ ] Run the wordlist without any rules, one time per employee
- [ ] Run a rainbow table made for random 8-digit PINs

## Defences
What is a salt?

- [x] A non-secret random value, unique per password, that goes into the hash
- [ ] A secret value, shared by the whole system, that goes into the hash
- [ ] A secret key used to encrypt the password database on the disk
- [ ] A non-secret number that says how many times the hash is repeated

## Defences
What is a pepper?

- [x] A secret value, one per system, stored apart from the password data
- [ ] A non-secret value, one per user, stored next to the password hash
- [ ] A list of the most common passwords that users may not choose
- [ ] A fake password that raises an alarm when somebody enters it

## Defences
What does salting prevent?

- [x] Precomputed hashes (rainbow tables) being reused across users
- [ ] An attacker guessing passwords through the login form
- [ ] An attacker guessing the password of one single user offline
- [ ] Users choosing the same password for several services

## Defences
Which algorithm does the lecture recommend for storing passwords?

- [x] argon2
- [ ] MD5
- [ ] SHA-256 without a salt
- [ ] AES

## Defences
What is current best practice for password composition policies?

- [x] Enforce a length requirement and no other composition rules
- [ ] Enforce all four character classes and a length of 8
- [ ] Enforce a change every 90 days and no reuse
- [ ] Enforce system-assigned random passwords for everyone

## Defences
Which statements about password expiry are true?

- [true] The security gained is at best partial and minor.
- [true] Frequent changes lead users to weaker passwords.
- [false] It removes backdoors that an attacker has already installed.
- [false] Future passwords can hardly be guessed from old ones.
  > One study broke 63% of accounts offline that way.

## Defences
What is risk-based authentication?

- [x] An extra factor is required only when the login looks unusual
- [ ] An extra factor is required on every login to risky services
- [ ] Users choose a password length that matches their own risk
- [ ] Accounts are deleted once they show up in a data breach

## Defences
What happens when a honey password is entered?

- [x] An alarm is raised, while the login fails as it normally would
- [ ] The attacker is let in to a fake account with false data
- [ ] The account is deleted, and the user gets a message about it
- [ ] The IP address is blocked, and an error explains the reason

## Capture Attacks & Side Channels
Which observation attack happens after the password was entered?

- [x] Smudge attack on the touchscreen
- [ ] Shoulder surfing in person
- [ ] Filming with a hidden camera
- [ ] Listening in with a microphone

## Capture Attacks & Side Channels
A bank asks for the 2nd, 5th and 7th character of your password. Which defence is this?

- [x] Portfolio authentication (masked passwords)
  > One observation does not reveal the whole password.
- [ ] Covert channel to the user
- [ ] Obfuscation with distractors
- [ ] Indirect input with gestures

## Capture Attacks & Side Channels
What limits the harm of a stolen session ID compared with a stolen password?

- [x] It only works as long as the session is active
- [ ] It only works from the network it was stolen on
- [ ] It is always encrypted with the user's password
- [ ] It can only be used to read, not to change data

## Capture Attacks & Side Channels
What is certificate pinning?

- [x] A returning client only accepts the certificate it has pinned earlier
- [ ] The server only accepts clients that present their own certificate
- [ ] The browser asks the user to confirm each new certificate by hand
- [ ] The certificate is stored on a hardware token owned by the user

## Capture Attacks & Side Channels
How can a password reset become a side channel?

- [x] The alternative scheme, such as a security question, is weaker than the password
- [ ] The reset email is encrypted more strongly than the original password was
- [ ] The new password is always longer, and so it is written down more often
- [ ] The server saves the old password hash and compares it with the new one

## Passkeys & Graphical Passwords
What is the defining advantage of passkeys on the server side?

- [x] The server only stores public keys, so there is no password data to steal
- [ ] The server stores the private keys, so that users can never lose them
- [ ] The server stores salted hashes, so guessing takes much longer
- [ ] The server stores nothing at all, not even which users exist

## Passkeys & Graphical Passwords
Why do passkeys protect against phishing?

- [x] The signed challenge includes the domain
- [ ] The private key is sent over TLS only
- [ ] The browser blocks all unknown websites
- [ ] The user has to type in a one-time code

## Passkeys & Graphical Passwords
What is a weak spot of passkeys?

- [x] A stolen private key gives immediate access, and recovery must be secure too
- [ ] A leaked public key lets an attacker sign in directly as the user
- [ ] Short secrets make it possible to guess the key in an online attack
- [ ] The server can sign in to other services in the name of the user

## Passkeys & Graphical Passwords
What is the main advantage of graphical passwords?

- [x] Pictures are easier to remember than words
- [ ] Pictures are faster to enter than words
- [ ] Pictures cannot be observed by others
- [ ] Pictures always give a larger password space

## Authorisation
Rights are defined per user or group and resource, and can be passed on to others. Which model?

- [x] Discretionary access control
- [ ] Mandatory access control
- [ ] Role-based access control
- [ ] Attribute-based access control

## Authorisation
Rights follow security clearances and cannot be passed on. Which model?

- [x] Mandatory access control
- [ ] Discretionary access control
- [ ] Role-based access control
- [ ] Attribute-based access control

## Authorisation
"An employee can view internal pages IF physically on company premises." Which model?

- [x] Attribute-based access control
  > It takes the environment into account.
- [ ] Role-based access control
- [ ] Mandatory access control
- [ ] Discretionary access control

## Authorisation
What is the main difference between ABAC and RBAC?

- [x] ABAC considers the environment, which gives more flexibility
- [ ] ABAC gives each user exactly one role, which is simpler
- [ ] ABAC relies on security clearances, which is stricter
- [ ] ABAC lets owners pass on rights, which is less central

## Written
> Policy: at least 10 characters with upper case, lower case, digit and special character. Must be changed every 60 days. Text passwords are stored as unsalted SHA-256.

Assess the policy and the storage, based on the evidence from the lecture.

### Answer
**Complexity rules:** confusing for users and with less effect than expected. Best practice is a length requirement, plus a blocklist.
**10 characters:** on the short side, better with more.
**Expiry:** little security gained, and users choose weaker and predictable variations. Change only when there are signs of a breach.
**Storage:** SHA-256 is fast, which helps the attacker, and without a salt equal passwords get equal hashes and rainbow tables work. Use argon2 with a salt, and possibly a pepper.

## Written
Give a formula for the theoretical password space of passwords of 10 to 20 characters made up of lower case letters (a–z) and digits.

### Answer
$P = \sum_{l=10}^{20} 36^l$, as $|A| = 26 + 10 = 36$.

## Written
Explain why passkeys resist both phishing and server breaches.

### Answer
**Phishing:** the signed challenge contains the domain, so a signature made on a fake site is useless on the real one.
**Breach:** the server only stores public keys, so there are no secrets to steal or guess.
