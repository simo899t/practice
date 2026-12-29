# Lecture 1b: Cryptography Primer by AI

## 1.1 Primitives
What is the difference between symmetric and asymmetric encryption? Explain in 1-2 sentences. (1 point)

### Answer
In symmetric encryption, both parties use the same secret key. In asymmetric encryption, each party has a key pair: anyone can encrypt with the public key, but only the private key can decrypt.

## 1.2 Primitives
Which protection goal does each of the following provide? a) Encryption. b) A hash. c) A MAC. (1 point)

### Answer
a) Confidentiality
b) Integrity
c) Authenticity (and integrity)

## 1.3 Primitives
Name three properties of a cryptographic hash function. (1 point)

### Answer
One-way, collision resistant and efficient to compute

## 1.4 Primitives
Why should passwords not be hashed with an ordinary hash function such as SHA-256? (1 point)

### Answer
It is made to be fast, which also makes guessing fast. Password hashes such as argon2 are deliberately expensive to compute.

## 1.5 Primitives
What does an HMAC need in addition to the message, and why does it give authenticity while a plain hash does not? (1 point)

### Answer
A shared secret key. Anyone can compute a plain hash of a changed message, but only someone with the key can compute a valid HMAC.

## 2.1 Keys
Alice wants to send Bob a message that is both confidential and signed, using asymmetric cryptography. Which key does she use for each? (1 point)

### Answer
**Encryption:** Bob's public key.
**Signature:** her own private key. Bob verifies it with Alice's public key.

## 2.2 Keys
10 people all want to communicate confidentially in pairs with symmetric encryption. How many keys are needed? Give the formula with values set in. (1 point)

### Answer
$\frac{n(n-1)}{2} = \frac{10 \cdot 9}{2} = 45$
With asymmetric cryptography, 10 key pairs are enough.

## 2.3 Keys
What does Kerckhoffs's principle say, and what is the opposite approach called? (1 point)

### Answer
The security must depend only on the key being secret, not the mechanism. The opposite is security by obscurity.

## 3.1 Ciphers
Encrypt HEJ with the Caesar cipher and k = 3. (1 point)

### Answer
KHM

## 3.2 Ciphers
Encrypt m = 1011 with the One-Time Pad key k = 0110. (1 point)

### Answer
1101
Bit by bit with XOR: 1⊕0 = 1, 0⊕1 = 1, 1⊕1 = 0, 1⊕0 = 1.

## 3.3 Ciphers
Why can the One-Time Pad not be broken by trying all keys? What must never be done with a key? (2 points)

### Answer
Every plaintext of the same length is a possible result, so the attacker cannot tell which one is right.
A key must never be **reused**. Then $c_1 \oplus c_2 = m_1 \oplus m_2$, because the key cancels out.

## 3.4 Ciphers
What is the problem with using a block cipher in Electronic Codebook mode (ECB)? (1 point)

### Answer
Equal plaintext blocks give equal ciphertext blocks, so patterns in the plaintext remain visible.

## 4.1 RSA & hybrid encryption
> RSA with p = 5 and q = 11.

Find n and φ(n). (1 point)

### Answer
$n = 5 \cdot 11 = 55$
$\varphi(n) = (5-1)(11-1) = 40$

## 4.2 RSA & hybrid encryption
> RSA with p = 17, q = 11 and e = 7.

Show that d = 23 is a valid private exponent. (1 point)

### Answer
$\varphi(n) = 16 \cdot 10 = 160$, and $e \cdot d = 7 \cdot 23 = 161 \equiv 1 \pmod{160}$.

## 4.3 RSA & hybrid encryption
Give two problems with textbook RSA. (1 point)

### Answer
1. It is deterministic: the same message always gives the same ciphertext.
2. It is malleable: a ciphertext can be multiplied by another to change the message in a predictable way.
Both are why padding is used in practice.

## 4.4 RSA & hybrid encryption
Explain how hybrid encryption works when Alice sends a message to Bob, and why it is used. (2 points)

### Answer
1. Alice generates a random symmetric session key.
2. She encrypts the message with the session key, and the session key with Bob's public key.
3. Bob decrypts the session key with his private key, and then the message.
**Why:** it combines the speed of symmetric encryption with the easier key management of asymmetric encryption.

## 5.1 In practice
An attacker measures how long decryption takes for different inputs. What is this attack called, and what helps against it? (1 point)

### Answer
A timing attack, which is a side channel. Operations should take the same time regardless of the input.

## 5.2 In practice
A colleague has written her own encryption library "to be on the safe side". What do you tell her? Answer in 2-3 sentences. (1 point)

### Answer
Use proven algorithms and proven libraries instead. Mistakes such as missing padding, reused keys or timing leaks are easy to make and hard to notice. Keeping the design secret does not help either (Kerckhoffs).
