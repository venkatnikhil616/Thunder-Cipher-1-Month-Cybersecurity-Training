# ThunderCipher – Day 5 Class Notes
## PKI, Digital Signatures, ECDSA, X.509 Certificates, and TLS

> **Source:** Day 5 class transcript supplied by the user.  
> **Purpose:** Beginner-friendly study notes based on the topics and demonstrations covered in the class. The notes preserve the instructor's sequence and distinguish topics that were introduced from topics deferred to a later session.

---

## 1. Day 5 overview

Day 5 focused on important cryptography topics used to establish trust and protect communication over networks:

- Public Key Infrastructure (PKI)
- Digital signatures
- Elliptic Curve Digital Signature Algorithm (ECDSA)
- X.509 digital certificates
- Certificate Authorities (CAs) and certificate verification
- Transport Layer Security (TLS) and HTTPS
- OpenSSL for inspecting and verifying certificates

The instructor also revisited Question 5 from the previous hashing lab. That question involved recovering an ECDSA private key after a signature nonce was reused.

The instructor said the remaining sessions would cover real-world cryptographic attacks and case scenarios, followed by an introduction to post-quantum cryptography. The TLS handshake was mentioned but deferred to the next session.

---

## 2. ECDSA – Elliptic Curve Digital Signature Algorithm

### 2.1 What is ECDSA?

ECDSA stands for **Elliptic Curve Digital Signature Algorithm**.

It is a public-key digital signature algorithm. Its purpose is to create and verify digital signatures for data.

A digital signature helps a receiver check that:

- The data was signed by the holder of the corresponding private key.
- The signed data has not been changed since it was signed.

ECDSA is based on elliptic-curve mathematics. In the class, the instructor described the selected curve as the set of mathematical boundary rules used by the algorithm.

### 2.2 The curve in the lab clue

The lab clue specified:

```text
secp256k1
```

This identifies the elliptic curve used for the ECDSA exercise. The curve parameter tells the implementation which elliptic-curve rules and values to use.

The clue also specified:

```text
SHA-256
```

This tells us which hash function is used to hash the messages for the signature calculations.

### 2.3 Public and private key values

The ECDSA clue included:

- `QX`
- `QY`
- `R1`, `S1`
- `R2`, `S2`
- Two messages
- The curve name
- The hash algorithm

`QX` and `QY` are the x- and y-coordinates of the public point `Q` in the elliptic-curve system. The instructor's task was to recover the private key integer `D`.

The two messages shown in the class were:

```text
Transfer 10 credits to Alice
Transfer 99 credits to Bob
```

Each message had a signature with two components:

- First message: `R1` and `S1`
- Second message: `R2` and `S2`

### 2.4 ECDSA signing and verification

At a high level, ECDSA uses a key pair and two main operations:

1. **Signing:** The signer uses their private key and a per-signature nonce to generate a signature.
2. **Verification:** A verifier uses the signer's public key to check the signature against the message.

An ECDSA signature contains two values, commonly written as `r` and `s`.

The class emphasized that signatures are used to verify data; they are not the same thing as encrypting the data.

---

## 3. ECDSA nonce reuse vulnerability

### 3.1 What is a nonce?

A nonce is a number intended to be used once in a cryptographic operation.

In the ECDSA example, the nonce is represented by `k`.

A nonce should be:

- Unpredictable.
- Unique for each signature made with the same private key.
- Never reused for another message under that key.

The instructor compared a nonce to a one-time password in the sense that it should be used only once. More precisely, a cryptographic nonce is not necessarily an OTP or a password; it is a value used by a cryptographic procedure.

### 3.2 The weakness visible in the lab clue

The important clue was that the two signatures had the same `R` component:

```text
R1 = R2
```

The messages were different, but the signature component `R` was identical.

The instructor identified this as the weakness to exploit. In the demonstrated ECDSA setting, the repeated `R` indicated that the same nonce had been reused.

### 3.3 Why nonce reuse is dangerous

ECDSA relies on the nonce being unique for each signature. Reusing a nonce across different messages can expose enough information to calculate the signer's private key.

The lab's objective was to:

1. Hash both messages using the specified SHA-256 algorithm.
2. Use the signature values and the repeated nonce relationship to recover `k`.
3. Use the recovered nonce and signature information to calculate the private key `D`.
4. Use the recovered private key to decrypt the supplied encrypted flag file.

The transcript displayed formulas for recovering `k` and `D`, but the exact formula text is not reliably preserved in the transcript. Therefore, these notes do not reproduce an uncertain formula.

### 3.4 Python libraries used in the demonstration

The instructor demonstrated a Python-based approach and mentioned these libraries:

| Library | Purpose described in class |
|---|---|
| `hashlib` | Hash the two messages using SHA-256 |
| `ecdsa` | Work with ECDSA and the specified elliptic curve |
| `pycryptodome` | Help decrypt the encrypted flag file |

The instructor also referred to using the `secp256k1` curve from the ECDSA package.

### 3.5 Message-to-hash conversion

The messages are text, but Python hashing functions process bytes. The demonstration therefore converted each message into bytes before hashing it.

Conceptual example:

```python
import hashlib

message = "Transfer 10 credits to Alice"
message_bytes = message.encode()

digest = hashlib.sha256(message_bytes).digest()
```

The instructor described converting the resulting digest into a large integer for use in the ECDSA calculations.

Useful terms:

- **String:** Text such as `"Transfer 10 credits to Alice"`.
- **Bytes:** A byte representation of that text.
- **Hash:** A fixed-length digest produced by a hash function.
- **Integer conversion:** Representing the digest as a number for mathematical calculations.

### 3.6 Python operators mentioned

The instructor noted that Python's `pow()` function can perform modular exponentiation. The transcript's code demonstration used Python to implement the mathematical calculations.

The class also stressed that scripting makes these calculations much easier than performing every operation manually.

### 3.7 Main lesson from the ECDSA exercise

**Never reuse an ECDSA signing nonce with the same private key.** A repeated nonce can compromise the private key and allow an attacker to forge signatures.

---

## 4. Why digital signatures are needed

The instructor explained that the internet has a trust problem. Attackers may try to:

- Tamper with data.
- Impersonate legitimate services.
- Steal information.
- Intercept communication.

Cryptographic mechanisms help address these risks.

The three security objectives discussed in the session were:

### 4.1 Authentication

Authentication answers:

**Who are we communicating with?**

For example, when visiting a bank website, a user needs a way to verify that the site is genuinely associated with the bank and not an impostor.

### 4.2 Integrity

Integrity answers:

**Has the data been changed?**

A digital signature can help detect whether signed content has been modified after signing.

### 4.3 Confidentiality

Confidentiality answers:

**Can unauthorized people read the data?**

Encryption protects information from being read by people who do not have the required decryption key.

The class connected PKI, digital signatures, and TLS with these security objectives.

---

## 5. Digital signatures versus encryption

These two concepts have different primary purposes.

| Digital signatures | Encryption |
|---|---|
| Primarily used to provide integrity and verify the signer. | Primarily used to provide confidentiality. |
| The signer creates a signature using a private key. | Encryption transforms readable data into ciphertext. |
| A verifier checks the signature using the corresponding public key. | A recipient decrypts ciphertext using the appropriate decryption key. |
| Helps detect changes to signed data and verify its origin. | Helps prevent unauthorized parties from reading the data. |

### Important distinction

A digital signature does not, by itself, hide the message. Encryption does not, by itself, prove who created the message.

Systems can use both mechanisms together to provide stronger security.

---

## 6. Public Key Infrastructure (PKI)

### 6.1 What is PKI?

PKI stands for **Public Key Infrastructure**.

It is the framework of technologies, roles, policies, and processes used to manage public-key identities and trust.

The class introduced PKI alongside:

- Digital signatures
- Digital certificates
- Certificate Authorities
- TLS-secured communication

PKI helps users and systems establish trust in public keys and identities.

### 6.2 Why PKI matters

Suppose a user visits a bank website. The user needs to establish that the public key presented by the website belongs to the legitimate bank.

PKI supports this trust process through digital certificates and trusted Certificate Authorities.

### 6.3 Certificate Authority (CA)

A **Certificate Authority (CA)** is an entity that issues and signs digital certificates.

A certificate signed by a trusted CA can help a client verify the identity associated with a public key, provided the certificate and its trust chain pass validation.

The class referred to a root CA certificate as the trust reference used to verify the server certificates in Lab Question 2.

### 6.4 Root CA and certificate chain

A root CA certificate is a trust anchor in a certificate chain.

In the lab, several server certificates were supplied. The task was to identify which certificate was signed by the supplied root CA certificate.

The verification process checks whether the certificate's signature can be validated using the CA certificate.

---

## 7. X.509 digital certificates

### 7.1 What is X.509?

X.509 is a standard format for public-key certificates.

The class used OpenSSL to inspect a server certificate and view its fields in readable text form.

A certificate can contain information such as:

- Version
- Serial number
- Signature algorithm
- Issuer
- Validity period
- Subject
- Subject public-key information
- Extensions

### 7.2 Issuer and subject

- **Issuer:** The CA or entity that issued and signed the certificate.
- **Subject:** The identity that the certificate describes, such as a website or server.

The class specifically discussed the certificate's Common Name (CN). In Lab Question 2, the CN of the correctly signed server certificate was the flag.

### 7.3 Signature algorithm and hash

The certificate details shown in class included a signature algorithm using SHA-256.

A certificate signature protects the certificate's integrity and allows its signature to be verified using the issuer's public key.

### 7.4 Validity period

A certificate has a validity period. The browser's certificate details can show when the certificate becomes valid and when it expires.

An expired certificate may need to be renewed by the website operator.

### 7.5 Inspecting a certificate in a browser

The instructor demonstrated checking a website's connection-security information in a browser.

The browser's certificate viewer can provide details such as:

- Certificate issuer
- Certificate validity dates
- Certificate subject
- Signature or public-key algorithm details
- Whether the browser considers the connection secure

This is a useful first step when inspecting the certificate used by an HTTPS website.

---

## 8. TLS and HTTPS

### 8.1 What is TLS?

TLS stands for **Transport Layer Security**.

It is a protocol used to protect communication between systems over a network.

The class used HTTPS websites as the everyday example of TLS.

### 8.2 HTTP versus HTTPS

- **HTTP:** Does not provide TLS protection for the connection.
- **HTTPS:** HTTP communication protected using TLS.

Without transport encryption, network traffic may be exposed to someone able to observe the communication. An attacker positioned between communicating parties may attempt to read or modify unprotected traffic.

TLS helps protect communication against eavesdropping and tampering.

### 8.3 Man-in-the-middle (MITM) attack

A man-in-the-middle attack occurs when an attacker positions themselves between two communicating parties and attempts to intercept or alter their communication.

The instructor used an example of two people exchanging messages. If the communication is sent without encryption, an intermediary may be able to read or tamper with the messages.

TLS helps protect the communication channel. Certificate validation also helps the client verify the server's identity and reduce the risk of connecting to an impostor.

### 8.4 How PKI and TLS work together

The class summarized the relationship as:

- **PKI helps establish trust in identities and public keys.**
- **TLS helps protect communication between systems.**

Certificates and CA trust are important parts of authenticating the server during secure connections.

### 8.5 TLS handshake

The TLS handshake was mentioned as a topic to be covered in the next session. The transcript does not provide a complete explanation of its messages or steps, so a detailed handshake sequence is not included here.

---

## 9. OpenSSL setup and certificate inspection

OpenSSL was the main tool used for the Day 5 certificate lab.

The instructor asked students to install OpenSSL and check the installed version from a command prompt.

### 9.1 Check the OpenSSL version

```bash
openssl version
```

This displays the installed OpenSSL version.

### 9.2 Move into the challenge directory

The instructor demonstrated changing into the directory containing the certificate files using `cd`.

Example:

```bash
cd /path/to/question-1
```

The exact path depends on where the challenge files have been extracted.

### 9.3 Display directory contents

The instructor used the Windows `dir` command to list files. On Linux, the equivalent commonly used command is:

```bash
ls -lah
```

### 9.4 Display an X.509 certificate in readable text

The class demonstrated the OpenSSL X.509 command with the certificate file and text-output option.

```bash
openssl x509 -in server.pem -text -noout
```

What the options mean:

- `openssl x509`: Work with an X.509 certificate.
- `-in server.pem`: Read the certificate from `server.pem`.
- `-text`: Display certificate details in readable text.
- `-noout`: Do not print the encoded certificate itself.

The output can be inspected to find the certificate fields and the flag fragments in Question 1.

---

## 10. Day 5 lab walkthrough: Questions 1 and 2

The instructor completed the first two questions during the session. The remaining two questions were assigned for independent practice or later discussion.

### Question 1 – Find three parts hidden in the certificate

**Task:** The flag was split into three parts inside `server.pem`.

**Approach demonstrated:**

1. Install OpenSSL.
2. Open a terminal or command prompt.
3. Change into the Question 1 directory.
4. Inspect the certificate using:

   ```bash
   openssl x509 -in server.pem -text -noout
   ```

5. Read through the certificate details.
6. Locate all three flag fragments.
7. Join the fragments in the correct order to form the complete flag.

**What this teaches:** Certificate fields can contain useful information that is not obvious until the certificate is decoded and inspected.

### Question 2 – Find the server certificate signed by the root CA

**Task:** Six server certificates were provided. Identify the one signed by `root_ca.pem`. The certificate's Common Name (CN) was the flag.

**Approach demonstrated:**

1. Change into the Question 2 directory.
2. Check the supplied certificate filenames.
3. Verify each server certificate against the root CA certificate.
4. Repeat for the six candidate certificates.
5. Identify the certificate whose verification succeeds.
6. Inspect that certificate's Common Name.

The instructor showed the OpenSSL verification command using the root CA file. The general command form is:

```bash
openssl verify -CAfile root_ca.pem server_1.pem
```

Replace `server_1.pem` with each candidate certificate filename.

For example:

```bash
openssl verify -CAfile root_ca.pem server_2.pem
openssl verify -CAfile root_ca.pem server_3.pem
```

Continue until all candidates have been checked.

**What this teaches:** A certificate should not be trusted merely because it exists or looks correct. Its signature must validate against a trusted CA certificate.

---

## 11. Python and scripting advice from the instructor

The instructor recommended learning basic Python scripting to make cryptographic lab work easier.

The suggested learning progression included:

- Variables and basic data types
- Basic Python syntax
- Converting text to bytes
- Using libraries
- Understanding and implementing formulas
- Practising with small scripts

The instructor emphasized that students do not need to begin by writing hundreds of lines of code. Understanding the basic concepts and learning how to research and use libraries is important.

TryHackMe was mentioned as one learning resource for Python scripting. PicoCTF and other gamified CTF platforms were also recommended for further practice.

---

## 12. Important terminology

| Term | Meaning |
|---|---|
| ECDSA | Elliptic Curve Digital Signature Algorithm |
| Elliptic curve | The mathematical curve and parameters used by an elliptic-curve cryptographic system |
| `secp256k1` | The elliptic curve specified in the ECDSA lab clue |
| SHA-256 | A cryptographic hash function that produces a 256-bit digest |
| `QX`, `QY` | Coordinates of the ECDSA public point |
| `r`, `s` | The two components of an ECDSA signature |
| `k` | The per-signature nonce used by ECDSA |
| `D` | The ECDSA private key integer in the lab |
| Nonce | A value intended to be used once in a cryptographic operation |
| PKI | Public Key Infrastructure |
| CA | Certificate Authority |
| Root CA | A root certificate used as a trust anchor |
| X.509 | A standard format for public-key certificates |
| CN | Common Name field in a certificate |
| TLS | Transport Layer Security |
| HTTPS | HTTP protected by TLS |
| MITM | Man-in-the-middle attack |
| OpenSSL | A command-line toolkit used for cryptographic operations and certificate inspection |

---

## 13. Commands to remember

```bash
# Check OpenSSL version
openssl version

# Display a certificate in readable text
openssl x509 -in server.pem -text -noout

# Verify a server certificate against a root CA
openssl verify -CAfile root_ca.pem server_1.pem

# List files in the current directory (Linux)
ls -lah

# Change directory
cd /path/to/challenge
```

---

## 14. Day 5 revision points

1. ECDSA is a public-key digital signature algorithm based on elliptic-curve mathematics.
2. An ECDSA signature has two components: `r` and `s`.
3. The ECDSA nonce `k` must not be reused with the same private key.
4. Reusing an ECDSA nonce can expose the private key.
5. Hash the message before using it in the signature process.
6. Digital signatures primarily support integrity and authentication; encryption primarily supports confidentiality.
7. PKI provides a framework for establishing trust in public keys and identities.
8. A Certificate Authority issues and signs certificates.
9. X.509 is a standard certificate format.
10. A certificate contains fields such as issuer, subject, serial number, validity period, and signature information.
11. A root CA certificate can be used to verify a server certificate's signature.
12. TLS protects communication, and HTTPS uses TLS.
13. OpenSSL can inspect X.509 certificates and verify certificates against a CA file.

---

## 15. Topics deferred or not fully covered in this transcript

The instructor indicated that the following would be addressed later or left for practice:

- The TLS handshake: deferred to the next session.
- Real-world cryptographic attacks and case studies: planned for a later session.
- Post-quantum cryptography: planned as a future topic.
- Lab Question 3 and Question 4: not demonstrated in this session because of time constraints; students were asked to attempt them independently or revisit them later.

The transcript does not contain a complete TLS handshake explanation or the full Python code/formulas for the ECDSA nonce-recovery exercise.

---

**End of Day 5 class notes.**
