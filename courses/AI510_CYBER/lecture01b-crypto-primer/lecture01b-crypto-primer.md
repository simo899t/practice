# Lecture 1b: Cryptography Primer by AI

## Cryptography
What defines symmetric encryption?

- [x] Both parties use the same key to encrypt and decrypt
- [ ] Each party has a public key and a private key
- [ ] The ciphertext always has twice the length of the plaintext
- [ ] The key is thrown away after each single message

## Cryptography
Which list gives the three defining properties of a cryptographic hash function?

- [x] One-way, collision resistant, efficient
- [ ] Reversible, keyed, efficient
- [ ] One-way, randomised, slow
- [ ] Collision free, secret, reversible

## Cryptography
Why use hybrid encryption?

- [x] It pairs the speed of symmetric encryption with the easier key management of asymmetric encryption
- [ ] It pairs the speed of asymmetric encryption with the easier key management of symmetric encryption
- [ ] It encrypts everything twice, so an attacker must break two independent ciphers
- [ ] It removes the need for any key exchange between the communicating parties

## Cryptography
Two parties need to exchange confidential messages again and again, "red telephone" style. What fits best?

- [x] Symmetric encryption, e.g. AES
  > With two parties key management is easy, and symmetric encryption is more efficient.
- [ ] A One-Time-Pad reused for each message
  > Reuse breaks it, and fresh pads would need a constant flow of key material.
- [ ] Purely asymmetric encryption for all content
- [ ] A cryptographic hash of every message

## Cryptography
Encrypt $m = 1011$ with the One-Time-Pad key $k = 0110$.

- [x] 1101
  > XOR bit by bit: 1⊕0=1, 0⊕1=1, 1⊕1=0, 1⊕0=1.
- [ ] 1111
- [ ] 0010
- [ ] 0100

## Primitives
Which primitive provides which goal?

- [x] Encryption: confidentiality. Hash: integrity. MAC: authenticity.
- [ ] Encryption: integrity. Hash: confidentiality. MAC: availability.
- [ ] Encryption: authenticity. Hash: availability. MAC: confidentiality.
- [ ] Encryption: availability. Hash: authenticity. MAC: integrity.

## Primitives
Encrypt HEJ with the Caesar cipher and k = 3.

- [x] KHM
- [ ] EBG
- [ ] KHN
- [ ] LIM

## Primitives
What does Kerckhoffs's principle say?

- [x] Only the key should be secret, not the mechanism
- [ ] Both the key and the mechanism should be secret
- [ ] The mechanism should be secret, but the key may leak
- [ ] The key should be changed after every single message

## Primitives
What is security by obscurity?

- [x] Relying on the mechanism staying secret
- [ ] Hiding a message inside of an image
- [ ] Using a longer key than is necessary
- [ ] Encrypting with two different algorithms

## Primitives
Why can the One-Time Pad not be cracked by trying all keys?

- [x] Every plaintext of that length is a possible result, so none stands out
- [ ] There are too many keys for any computer to try them in one lifetime
- [ ] The algorithm is kept secret, so an attacker does not know how to try
- [ ] Each wrong key gives an error, and the system blocks after a few tries

## Primitives
What leaks if a One-Time Pad key is used for two messages?

- [x] The XOR of the two plaintexts
  > $c_1 \oplus c_2 = m_1 \oplus m_2$, since the key cancels out.
- [ ] The key itself, directly
- [ ] The length of the key only
- [ ] Nothing, if the messages differ

## Primitives
Encrypt m = 5 with k = 15 using modular addition with modulus 17.

- [x] 3
  > 20 mod 17.
- [ ] 20
- [ ] 7
- [ ] 10

## Primitives
What is the problem with Electronic Codebook mode (ECB)?

- [x] Equal plaintext blocks give equal ciphertext blocks, so structure shows
- [ ] It can only encrypt a single bit at a time, so it is far too slow
- [ ] It needs a new key for each block, so key management is impossible
- [ ] It adds random blocks, so the ciphertext grows for every message

## Primitives
Stream cipher or block cipher?

- [true] A stream cipher encrypts each bit individually.
- [true] A block cipher needs a mode of operation.
- [false] AES is a stream cipher.
  > It works on 128-bit blocks.

## Primitives
Which hash functions should no longer be used?

- [false] SHA-3
- [false] SHA-256
- [true] SHA-1
- [true] MD5

## Primitives
How do password hashes differ from ordinary cryptographic hashes?

- [x] They are deliberately expensive to compute
- [ ] They are reversible for administrators
- [ ] They give an output of variable length
- [ ] They do not need to be one-way functions

## Primitives
What does an HMAC need besides the message?

- [x] A shared secret key
- [ ] The sender's public key
- [ ] A certificate from a CA
- [ ] A random one-time pad

## Primitives
Alice wants to send Bob a confidential message with asymmetric encryption. Which key does she use?

- [x] Bob's public key
- [ ] Bob's private key
- [ ] Her own private key
- [ ] Her own public key

## Primitives
Alice wants to sign a message to Bob. Which key does she use?

- [x] Her own private key
  > Bob verifies with Alice's public key.
- [ ] Her own public key
- [ ] Bob's public key
- [ ] Bob's private key

## Primitives
10 people all want to communicate in pairs with symmetric encryption. How many keys are needed?

- [x] 45
  > $n(n-1)/2 = 10 \cdot 9 / 2$. Asymmetric cryptography needs 10 key pairs.
- [ ] 10
- [ ] 90
- [ ] 100

## Primitives
In hybrid encryption, what is encrypted with the recipient's public key?

- [x] The symmetric session key
- [ ] The whole message
- [ ] The hash of the message
- [ ] The sender's private key

## Primitives
RSA with p = 17, q = 11 and e = 7. What is a valid d?

- [x] 23
  > φ(n) = 16 · 10 = 160 and 23 · 7 = 161 ≡ 1 mod 160.
- [ ] 27
- [ ] 160
- [ ] 187

## Primitives
RSA with p = 5 and q = 11. What are n and φ(n)?

- [x] 55 and 40
  > φ(n) = 4 · 10.
- [ ] 55 and 55
- [ ] 16 and 40
- [ ] 55 and 54

## Primitives
What are two problems with textbook RSA?

- [x] It is deterministic, and ciphertexts can be modified multiplicatively
- [ ] It is slow, and it can only be used with symmetric keys
- [ ] It is randomised, and the receiver cannot always decrypt
- [ ] It is reversible, and the public key reveals the message

## Primitives
An attacker measures how long decryption takes for different inputs. What is this, and what helps?

- [x] A timing attack; make operations take a fixed time
- [ ] A power attack; make the CPU use less electricity
- [ ] A replay attack; add a sequence number to messages
- [ ] A guessing attack; make the key a few bits longer

## Written
Explain how hybrid encryption works, step by step, when Alice sends a message to Bob.

### Answer
1. Bob creates a key pair and publishes his public key.
2. Alice generates a random symmetric session key.
3. She encrypts the message with the session key (fast).
4. She encrypts the session key with Bob's public key.
5. She sends both ciphertexts.
6. Bob decrypts the session key with his private key, and then the message with the session key.
Benefit: the speed of symmetric and the easy key management of asymmetric cryptography.

## Written
A colleague has written her own encryption library "to be on the safe side". What do you tell her?

### Answer
Don't. Use modern, proven algorithms and proven libraries with good defaults. Errors are easy to make and hard to see: missing padding, deterministic encryption, reused keys, or side channels such as timing. Keeping the design secret does not help either (Kerckhoffs).
