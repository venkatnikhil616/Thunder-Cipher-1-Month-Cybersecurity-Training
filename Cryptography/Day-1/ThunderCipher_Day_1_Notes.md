# ThunderCipher – Day 1
## Introduction to Cryptography, Entropy and Classical Ciphers

These notes explain the main concepts covered in Day 1 in beginner-friendly language, with examples and practical commands for revision.

---

## 1. What is Cryptography?

**Cryptography** is the science of protecting information using mathematical techniques. The word is commonly explained as:
- **Crypto** – hidden or secret
- **Graphy** – writing

Cryptography helps protect data and communications from unauthorized access or modification.

### Basic terminology

| Term | Meaning |
|---|---|
| Plaintext | Original readable information |
| Ciphertext | Encrypted information |
| Encryption | Converting plaintext into ciphertext |
| Decryption | Recovering plaintext using the appropriate key |
| Key | A value used by a cryptographic algorithm |
| Algorithm | The mathematical procedure used for a cryptographic operation |

Example:

1. Alice writes `Meet me at 5 PM.` This is plaintext.
2. An encryption algorithm uses a key to transform it into ciphertext.
3. Bob receives the ciphertext.
4. Bob uses the appropriate decryption key to recover the original message.

The ciphertext should not reveal the message to an unauthorized person.

## 2. Four Main Objectives of Cryptography

### 2.1 Confidentiality
Ensures that information is accessible only to authorized people.

**Example:** A private message should not be readable by someone who intercepts it.

### 2.2 Integrity
Helps ensure that data has not been changed without authorization.

**Example:** If a transaction amount is changed while being transmitted, integrity mechanisms should help detect the modification.

### 2.3 Authentication
Helps verify the identity of a user, device or communicating party.

**Example:** A banking application verifies that the person logging in is an authorized user.

### 2.4 Non-repudiation
Provides evidence that a particular party performed an action, making it difficult for that party to credibly deny it later.

**Example:** A properly verified digital signature can provide evidence linking a signer to a document.

Digital signatures and suitable verification processes support non-repudiation. Ordinary logs alone do not guarantee it.

## 3. CIA Triad and Cryptography

The CIA Triad is a fundamental information-security model:

| Principle | Meaning |
|---|---|
| Confidentiality | Keep information private |
| Integrity | Protect information from unauthorized modification |
| Availability | Keep systems and information accessible when needed |

Cryptography strongly supports confidentiality and integrity. It also supports authentication and non-repudiation.

**Remember:** Availability is part of the CIA Triad. It is not one of the four cryptographic objectives listed above.

## 4. Where Is Cryptography Used?

Cryptography is used in everyday technology, including:

- **Messaging applications:** End-to-end encryption can protect message contents.
- **Banking and payments:** Cryptographic mechanisms protect transactions and sensitive information.
- **HTTPS websites:** TLS protects communications between a browser and a website.
- **Wi-Fi:** WPA2 and WPA3 use cryptographic mechanisms to protect wireless networks.
- **Digital certificates:** Certificates help establish trust in the identity of websites and services.

## 5. Basic Cryptographic Communication Flow

The instructor used Alice as the sender and Bob as the receiver.

1. Alice creates a message in plaintext.
2. An encryption algorithm processes the plaintext using a key.
3. The result is ciphertext.
4. The ciphertext is transmitted to Bob.
5. Bob uses the appropriate decryption key.
6. Bob recovers the original plaintext.

This is the basic encryption and decryption process.

## 6. Kerckhoffs's Principle

Kerckhoffs's Principle states that a cryptographic system should remain secure even if everything about the system is public, except the secret key.

Think of a lock:
- People may know how the lock is designed.
- They may understand how its mechanism works.
- The key must still remain secret.

**Remember:** The algorithm can be public; the secret key must remain protected.

Modern cryptographic security should not depend on keeping the algorithm secret.

## 7. Entropy

**Entropy** describes randomness and unpredictability. In cryptography, strong entropy is important for generating secure keys and other random values.

A predictable key is dangerous because an attacker may be able to guess it.

For example:
- `12345678` is predictable.
- A securely generated, sufficiently long random value is much harder to predict.

The important factor is not simply whether a value looks complicated. It must be generated using a cryptographically secure random-number generator.

### Why weak entropy is dangerous

If a software bug causes keys to be generated from a small or predictable set of values, attackers may be able to guess or recover those keys. Even a strong encryption algorithm cannot protect data properly when its keys are predictable.

### eMudhra example mentioned in class

The instructor described an alleged eMudhra certificate-authority key-generation incident as an example of how weak randomness can undermine cryptographic security.

The lesson from the example is that a key-generation flaw can make supposedly secure keys predictable. The specific incident details in the lecture should be independently verified before being treated as established facts.

**Key takeaway:** Strong encryption with a predictable key is still insecure.

## 8. Three Main Cryptographic Mechanisms

The lecture introduced:
1. Symmetric encryption
2. Asymmetric encryption
3. Hashing

### 8.1 Symmetric Encryption

Symmetric encryption uses the **same secret key** for encryption and decryption.

Think of two people sharing one house key:
- One person uses it to lock the door.
- The other uses the same key to unlock it.

Common algorithms:
- **AES** – Advanced Encryption Standard
- **ChaCha20** – A modern stream cipher

AES key sizes:
- AES-128 uses a 128-bit key.
- AES-256 uses a 256-bit key.

Advantages:
- Fast encryption and decryption.
- Efficient for large amounts of data.
- Commonly used to protect files, storage and network traffic.

Main challenge:
- The communicating parties need a secure way to obtain or establish the shared secret key.
- If an attacker obtains the key, the protected data may be exposed.

### 8.2 Asymmetric Encryption

Asymmetric cryptography uses a mathematically related pair of keys:

1. **Public key:** Can be shared with others.
2. **Private key:** Must be kept secret by its owner.

For confidentiality:
1. Bob shares his public key with Alice.
2. Alice encrypts a message using Bob's public key.
3. Alice sends the ciphertext to Bob.
4. Bob decrypts it using his corresponding private key.

A common algorithm discussed in class is **RSA**.

Advantages:
- Public keys can be shared openly.
- Supports public-key encryption and digital signatures.
- Helps solve key-distribution problems.

Disadvantages:
- Generally slower than symmetric encryption.
- Public-key encryption is usually not used directly for large files.

Asymmetric cryptography is also used in key establishment and digital-signature systems. The exact key operations depend on the cryptographic scheme.

### 8.3 Hashing

Hashing converts input data of any size into a fixed-length output called a **hash** or **digest**.

For example, SHA-256 always produces a 256-bit digest, usually displayed as 64 hexadecimal characters.

Important properties:
- Hashing does not use an encryption key.
- It is designed to be a one-way operation.
- The same input produces the same digest.
- A small change in input should produce a substantially different digest.
- It should be computationally difficult to find an input matching a given digest or two different inputs with the same digest.

Common hash algorithms:

| Algorithm | Notes |
|---|---|
| MD5 | Not secure against collision attacks |
| SHA-1 | Not secure against collision attacks |
| SHA-256 | Widely used cryptographic hash function |
| SHA-512 | Widely used cryptographic hash function |

### Where is hashing used?

**Password storage:** Systems should store password hashes rather than plaintext passwords. Modern password storage should use a dedicated password-hashing algorithm such as Argon2id, bcrypt, scrypt or PBKDF2, with a unique salt. Plain SHA-256 is not recommended for password storage.

**File integrity:** A file's hash can be calculated before and after transfer. Matching hashes provide evidence that the file has not changed.

**Digital signatures:** Hash functions are used as part of many digital-signature processes.

## 9. Symmetric vs Asymmetric vs Hashing

| Feature | Symmetric encryption | Asymmetric cryptography | Hashing |
|---|---|---|---|
| Keys | One shared secret key | Public and private key pair | No encryption key |
| Reversible? | Yes, with the key | Depends on operation; encryption can be decrypted with the corresponding key | Designed to be one-way |
| Typical use | Protecting bulk data | Key establishment, encryption, signatures | Integrity checks and verification |
| Examples | AES, ChaCha20 | RSA, ECC | SHA-256, SHA-512 |

Easy way to remember:
- **Symmetric:** Same shared key.
- **Asymmetric:** Public and private keys.
- **Hashing:** One-way digital fingerprint.

## 10. Encoding vs Encryption

Encoding and encryption are different.

### Encoding
Encoding changes data into another representation for storage, transmission or compatibility. It does not provide confidentiality and does not require a secret key.

Example: Base64

- Original: `Hello`
- Base64: `SGVsbG8=`

Anyone can decode Base64. It is not encryption.

### Encryption
Encryption protects information using a cryptographic algorithm and key. The appropriate key is needed to decrypt the ciphertext.

| Feature | Encoding | Encryption |
|---|---|---|
| Purpose | Data representation | Confidentiality |
| Secret key | Not required | Required |
| Reversible | Yes | Yes, with the appropriate key |
| Security by itself | No | Designed to provide confidentiality |
| Example | Base64 | AES, RSA |

**CTF tip:** A string such as `SGVsbG8=` may be Base64. Try decoding it before assuming it is encrypted.

## 11. Caesar Cipher

Caesar Cipher is a classical substitution cipher. It shifts each letter by a fixed number of positions in the alphabet.

For a shift of 3:

| Plaintext | Ciphertext |
|---|---|
| A | D |
| B | E |
| C | F |
| H | K |
| E | H |
| L | O |
| O | R |

Therefore:
- `HELLO` becomes `KHOOR`.
- To decrypt, shift each letter backward by 3.

Caesar Cipher is weak because there are only 25 possible non-zero shifts in the English alphabet. An attacker can try every shift. This is a brute-force approach.

## 12. CyberChef and the Classical Ciphers Lab

The final part of the lecture introduced the ThunderCipher Classical Ciphers lab and CyberChef.

**CyberChef** is a browser-based tool developed by GCHQ. It helps with encoding, decoding, encryption, decryption, data transformation and analysis.

Official tool: https://gchq.github.io/CyberChef/

Common operations to practise:

| CyberChef operation | Purpose |
|---|---|
| From Base64 | Decode Base64 |
| To Base64 | Encode as Base64 |
| From Hex | Convert hexadecimal data into bytes |
| From Binary | Convert binary data into bytes |
| ROT13 | Rotate letters by 13 positions |
| ROT47 | Rotate printable ASCII characters |
| XOR | Apply an XOR operation |
| URL Decode | Decode URL-encoded data |
| Reverse | Reverse the input |

### Example: Base64 decoding

Input:

`SGVsbG8gV29ybGQ=`

Steps:
1. Open CyberChef.
2. Paste the text into the Input area.
3. Search for `From Base64`.
4. Add it to the Recipe area.
5. Read the Output.

Output:

`Hello World`

The lecture asks participants to register or log in to ThunderCipher, open the Classical Ciphers lab, use CyberChef for the challenges and complete the remaining questions independently.

## 13. Practical Commands for Kali NetHunter / Termux

These commands let you practise some Day 1 concepts from a terminal.

### 13.1 Base64 encoding

```bash
echo -n "Hello World" | base64
```

### 13.2 Base64 decoding

```bash
echo -n "SGVsbG8gV29ybGQ=" | base64 -d
```

Expected output:

```text
Hello World
```

### 13.3 SHA-256 hashing

```bash
echo -n "Hello" | sha256sum
```

### 13.4 Caesar Cipher: shift forward by 3

```bash
echo "HELLO" | tr 'A-Z' 'D-ZABC'
```

Expected output:

```text
KHOOR
```

### 13.5 Caesar Cipher: shift backward by 3

```bash
echo "KHOOR" | tr 'D-ZABC' 'A-Z'
```

Expected output:

```text
HELLO
```

### 13.6 Calculate a file's SHA-256 hash

```bash
sha256sum filename.txt
```

Run the command again after transferring the file and compare the results. Matching hashes provide evidence that the file contents are unchanged.

## 14. Additional Technical Terms

| Term | Full form / meaning |
|---|---|
| KMS | Key Management System or Service; manages cryptographic keys |
| HSM | Hardware Security Module; dedicated hardware that protects cryptographic keys |
| TLS | Transport Layer Security; protects network communications |
| PKI | Public Key Infrastructure; manages public-key trust and digital certificates |
| CA | Certificate Authority; issues digital certificates |
| RSA | Rivest–Shamir–Adleman; asymmetric cryptographic algorithm |
| AES | Advanced Encryption Standard; symmetric encryption algorithm |
| SHA-256 | Secure Hash Algorithm producing a 256-bit digest |

### Three states of data

- **Data at rest:** Data stored on disks, databases or other storage.
- **Data in transit:** Data travelling across a network.
- **Data in use:** Data currently being processed.

All three states may require protection. Protecting data in use can require additional technologies beyond ordinary storage and transport encryption.

## 15. Day 1 CTF Revision Checklist

Use this checklist to track your revision:

- [ ] Understand plaintext and ciphertext.
- [ ] Know encryption and decryption.
- [ ] Understand confidentiality, integrity and authentication.
- [ ] Remember Kerckhoffs's Principle.
- [ ] Understand entropy and secure random key generation.
- [ ] Know symmetric encryption: AES and ChaCha20.
- [ ] Know asymmetric cryptography: RSA and public/private keys.
- [ ] Understand hashing: SHA-256 and SHA-512.
- [ ] Know encoding versus encryption.
- [ ] Practise Base64, hexadecimal and binary decoding.
- [ ] Understand Caesar Cipher and ROT13.
- [ ] Practise CyberChef operations.

## 16. Quick Knowledge Test

Try answering these questions without looking at the notes.

1. Which type of encryption uses the same key for encryption and decryption?
2. Which cryptographic mechanism is designed to be one-way?
3. What does entropy represent in cryptography?
4. Which key decrypts a message encrypted using the receiver's public key?
5. Is Base64 encryption?
6. What is the main purpose of Kerckhoffs's Principle?
7. Which algorithm is commonly used for symmetric encryption?
8. Why is Caesar Cipher easy to break?
9. What is the purpose of a cryptographic hash?
10. What is the difference between data at rest and data in transit?

### Answers

1. Symmetric encryption.
2. Hashing.
3. Randomness and unpredictability.
4. The corresponding private key.
5. No. Base64 is encoding.
6. A cryptographic system should remain secure even when its design is public, except for the secret key.
7. AES or ChaCha20.
8. It has only 25 possible non-zero shifts in the English alphabet.
9. To produce a fixed-length digest used for integrity checks and other verification tasks.
10. Data at rest is stored; data in transit is travelling across a network.

---

## 17. Day 1 Summary

The main topics covered in this class were:

1. Introduction to cryptography and its purpose.
2. Four objectives: confidentiality, integrity, authentication and non-repudiation.
3. CIA Triad.
4. Basic encryption and decryption workflow.
5. Kerckhoffs's Principle.
6. Entropy and secure key generation.
7. Symmetric encryption, asymmetric cryptography and hashing.
8. Encoding versus encryption.
9. Caesar Cipher.
10. CyberChef and the ThunderCipher Classical Ciphers lab.

**Most important takeaway:** Understand the difference between encryption, hashing and encoding. Recognising these correctly is especially useful when solving classical cryptography and encoding challenges in CTF competitions.

**Next class:** The instructor announced that Day 2 would focus on symmetric encryption.
