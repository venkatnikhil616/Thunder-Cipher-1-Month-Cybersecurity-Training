# ThunderCipher Day 7 – Cryptography Track Final Class Notes

## 1. Session overview

Day 7 is the final session of the first ThunderCipher training track: Cryptography. The instructor's agenda was:

- Protocol-level attacks
- Secure messaging and end-to-end encryption
- Signal Ratchet and changing message keys
- Zero Trust and cryptographic agility
- Post-quantum cryptography and future risks
- A four-question recap lab
- Revision of the seven-day cryptography track

These notes follow the uploaded class transcript. The transcript was generated automatically, so a few spoken terms were misheard. For example, “rash” refers to a **ratchet** mechanism, and “zero RT” refers to **0-RTT**.

---

# Part 1 – Attacking the protocol, not the cipher

## 2. Protocol-level attacks

A cryptographic algorithm can be strong while the system using it remains vulnerable because of weak configuration, poor implementation, missing authentication, or unsafe communication protocols.

A **protocol-level attack** targets the way two systems establish and conduct secure communication. The attacker does not necessarily need to break the encryption algorithm itself.

**Simple example:** A client and server both support a modern secure protocol and an older, weaker one. An attacker may try to interfere with their negotiation so they use the weaker option.

**Key lesson:** Security depends on the algorithm, implementation, protocol, authentication, and configuration—not just the name of the cipher.

## 3. Downgrade attacks

A **downgrade attack** attempts to make two systems use an older or weaker protocol version or cryptographic configuration than the strongest option they support.

### Simplified flow

1. A client and server support modern protocol settings.
2. During connection negotiation, an attacker interferes with or exploits weaknesses in the negotiation.
3. The connection is made to use an older or weaker option.
4. The attacker may then exploit weaknesses in that older option.

A downgrade does not automatically mean the attacker can decrypt everything. It creates an opportunity to exploit weaknesses in the downgraded protocol or configuration.

### SSL and TLS

- **SSL (Secure Sockets Layer):** An obsolete protocol family. It should not be used.
- **TLS (Transport Layer Security):** The modern protocol family used to secure many network connections.
- **TLS 1.3:** The modern version emphasized in the lecture.
- TLS 1.2 is also still deployed in some environments. A website does not automatically become insecure merely because it supports TLS 1.2; configuration and the overall security policy matter.

### Examples discussed

**FREAK (2015)**
- Related to export-grade RSA cryptography.
- The weakness involved systems being made to use weak export-grade RSA configurations.
- It is an example of how weak legacy cryptographic settings can undermine a secure connection.

**Logjam (2015)**
- Related to weak Diffie–Hellman key-exchange parameters.
- Weak or export-grade parameters could make key exchange vulnerable.
- The lecture groups it with downgrade-related weaknesses.

**POODLE**
- Mentioned in the wider course context as a historical protocol weakness. The Day 7 transcript does not explain it in detail.

### Defences against downgrade attacks

- Disable obsolete SSL versions and weak cipher suites.
- Prefer secure, well-maintained TLS configurations.
- Keep servers, libraries, and clients patched.
- Configure protocol negotiation safely.
- Monitor for unexpected use of legacy protocols.

---

# Part 2 – Compression oracles

## 4. What is compression?

Compression reduces the size of data by representing repeated patterns more efficiently. It can make network communication faster and reduce bandwidth usage.

## 5. Compression-oracle attacks

A **compression-oracle attack** can reveal secret information when an attacker can influence some input that is compressed together with secret data and can observe the resulting compressed size or related output.

### Simplified example

1. A server includes a secret token in a response.
2. The attacker can influence another part of the response.
3. The attacker submits guesses that may match parts of the secret.
4. If a guess matches, repeated text may compress more efficiently.
5. By comparing output sizes across guesses, the attacker may infer information about the secret.

The attacker does not necessarily decrypt ciphertext directly. The information leak comes from observable compression behaviour.

### Attacks named in the lecture

**CRIME (2012)**
- Exploited compression in certain TLS/SPDY contexts.
- Compression behaviour could leak information about secrets such as session cookies.

**BREACH (2013)**
- Exploited HTTP response compression in vulnerable application scenarios.
- It could allow an attacker to infer secret values from response-size differences.

### Defences

- Avoid compressing secrets together with attacker-controlled input.
- Disable vulnerable compression features where appropriate.
- Separate secret data from user-controlled reflected data.
- Use careful response design and appropriate mitigations.
- Avoid exposing unnecessary response details.

---

# Part 3 – Replay attacks and TLS 0-RTT

## 6. Replay attacks

A **replay attack** happens when an attacker captures a valid message or request and sends the same message again later.

### Payment example

1. A legitimate payment request is created.
2. An attacker records the request.
3. The attacker resends the captured request.
4. If the system does not detect that it has already processed the request, the action may happen again.

The central problem is not necessarily that the attacker can understand or modify the message. The problem is that a valid old message may be accepted a second time.

### Defences

- Use unique transaction identifiers.
- Use nonces and timestamps where appropriate.
- Track previously processed requests.
- Enforce expiration windows.
- Make sensitive operations idempotent where possible.
- Authenticate requests and validate their context.

A **nonce** is a value intended to be used once in a particular protocol context. When properly checked, it helps make messages unique and detect replay.

## 7. TLS 0-RTT (zero round-trip time)

The lecture introduces **0-RTT** as a way to send data early when resuming a TLS connection, reducing connection delay.

The trade-off is that 0-RTT application data can be replayed in some circumstances. Applications must not assume that early data is automatically safe for operations that must happen only once.

### Practical guidance

- Do not use replayable early data for sensitive non-idempotent actions such as transferring money or changing account state.
- Use replay detection and application-level safeguards.
- Require normal authenticated request handling.
- Understand the replay properties of the TLS deployment.

---

# Part 4 – Secure messaging and end-to-end encryption

## 8. Why secure messaging matters

The instructor emphasizes two important security goals.

### Confidentiality

Only the intended participants should be able to read the message. Untrusted intermediaries should not be able to read its contents.

### Integrity

The message received should be the same message the sender intended to send. An attacker should not be able to silently modify its content.

### Authentication

Participants should have confidence about who they are communicating with. Encryption alone does not prove that the person at the other end is the intended contact.

## 9. End-to-end encryption (E2EE)

In **end-to-end encryption**, a message is encrypted on the sender's device and decrypted on the intended recipient's device.

### Simplified flow

1. The sender writes plaintext.
2. The sender's device encrypts it.
3. The encrypted message travels through the messaging service.
4. The recipient's device decrypts it.
5. The recipient reads the plaintext.

The service transporting the message should not need access to the plaintext.

### What E2EE does not automatically protect

- A compromised sender or recipient device
- Screenshots or copied messages
- Insecure backups
- Metadata, such as who communicated and when
- Poor identity or key verification

E2EE is important, but it is not a complete solution to every messaging-security problem.

## 10. Signal Ratchet and key evolution

The transcript's word “rash” refers to a **ratchet** mechanism, commonly associated with the Signal Protocol.

A ratchet continually evolves cryptographic keys as messages are exchanged. In a simplified symmetric ratchet:

1. Both participants maintain related cryptographic state.
2. A key-derivation function derives a message key and the next chain key.
3. A different message key is used for a later message.
4. Old message keys can be deleted after use.

This limits the damage from a later compromise of a current key.

### Important security properties

**Forward secrecy**
- If a current key is compromised, previously protected messages should remain protected, assuming old keys were securely deleted and the protocol was correctly implemented.

**Post-compromise security**
- After a compromise, future communication may become secure again once fresh secret material is incorporated and the ratchet advances appropriately.

The lecture's explanation is simplified. Real Signal-style protocols include more than just hashing the previous key. They combine symmetric-key ratchets with public-key/Diffie–Hellman ratcheting and other protocol mechanisms.

---

# Part 5 – Zero Trust and cryptographic agility

## 11. Zero Trust

**Zero Trust** is a security approach based on the principle:

> Never trust by default; verify explicitly.

Do not automatically trust a user, device, service, or request merely because it is inside an internal network.

The instructor highlights these practices:

- Authenticate requests and data entering an application's trust boundary.
- Do not automatically trust the network.
- Verify every request before allowing access.
- Use short-lived credentials and sessions.
- Expire inactive sessions.
- Rotate keys and certificates automatically.

### Mutual TLS (mTLS)

The instructor mentions **mTLS**, or mutual TLS.

- In ordinary TLS, the server authenticates itself to the client.
- In mutual TLS, both sides authenticate using certificates.
- This can help services verify the identity of the other service before exchanging sensitive data.

mTLS is one useful control; it does not replace authorization, application security, or other Zero Trust practices.

## 12. Short-lived credentials and session management

Long-lived credentials or sessions increase the time available to an attacker if a token is stolen.

Good practices include:

- Set appropriate expiration times.
- Expire inactive sessions.
- Revoke credentials when necessary.
- Rotate credentials and certificates safely.
- Require re-authentication for sensitive actions.

## 13. Cryptographic agility

**Cryptographic agility** means designing systems so cryptographic algorithms, keys, certificates, and protocols can be replaced or upgraded without rebuilding the entire system.

Why it matters:

- Algorithms can become weak or outdated.
- New vulnerabilities may be discovered.
- Security requirements change.
- Organizations may need to migrate to post-quantum algorithms.

A cryptographically agile system can respond to these changes more safely and quickly.

---

# Part 6 – Post-quantum cryptography and future risks

## 14. Why post-quantum cryptography matters

Much of today's public-key cryptography relies on mathematical problems that are difficult for classical computers to solve at sufficient scale.

A sufficiently capable quantum computer could threaten some widely used public-key systems. This is why researchers and standards bodies are developing and deploying **post-quantum cryptography (PQC)**.

PQC aims to provide cryptographic algorithms that are designed to resist attacks from both classical and quantum computers.

### Important distinction

Post-quantum cryptography is not simply “using quantum mathematics” or requiring a quantum computer. It generally refers to classical algorithms designed to remain secure even against an attacker with a large-scale quantum computer.

## 15. Harvest now, decrypt later

The instructor names the **Harvest Now, Decrypt Later (HNDL)** risk.

It describes an attacker collecting encrypted data today and storing it, hoping to decrypt it in the future when better cryptanalytic capabilities or sufficiently powerful quantum computers become available.

This is especially concerning for information that must remain confidential for many years, such as sensitive personal, government, medical, or business records.

### Defensive approach

- Identify data that needs long-term confidentiality.
- Inventory where public-key cryptography is used.
- Plan migration to standardized post-quantum algorithms.
- Design systems with cryptographic agility.
- Follow trusted standards and vendor migration guidance.

---

# Part 7 – Day 7 lab recap

The instructor describes four questions in the Day 7 lab. The transcript provides details for the first two questions, but it does not contain the complete original lab files or all four official flags.

## Question 1 – Nested encoding

The challenge contains a string that looks like random characters, numbers, and symbols. The task is to identify and reverse multiple layers of encoding.

### What is nested encoding?

Nested encoding means data has been encoded multiple times, one layer after another.

For example:

1. Original text is encoded using one method.
2. The output is encoded again using another method.
3. More transformations are applied.
4. The solver must identify and reverse the layers in the correct order.

The instructor compares this to a nesting doll: opening one layer reveals another layer inside.

### Encoding formats discussed

**Binary**
- Represents data using 0 and 1.
- A byte contains 8 bits.

**Hexadecimal**
- Uses the symbols `0–9` and `A–F`.
- Commonly used to display bytes in a readable form.

**Base64**
- Represents binary data using 64 textual characters.
- It is an encoding format, not encryption.

**ASCII85 / Base85**
- Represents binary data using a larger set of printable characters than Base64.
- It is also encoding, not encryption.

**Base32**
- Represents data using a 32-character alphabet.

**ROT13**
- A substitution transformation that shifts letters by 13 positions.
- Applying ROT13 twice returns the original letters.

### Decoding sequence shown in the lecture

The instructor demonstrates a sequence along these lines:

1. Try Base64 decoding.
2. Try ASCII85/Base85 decoding on the output.
3. Reverse the characters when indicated by the result.
4. Try Base32 decoding.
5. Interpret the resulting data as hexadecimal and decode it.
6. Apply ROT13 or test other ROT shifts if the output suggests it.
7. Inspect the final readable output for the flag.

The exact input string and final flag are not included in the transcript text provided here, so this document does not invent them.

### Important lesson

Encoding is not encryption. Encoding does not provide confidentiality and usually does not require a secret key. Anyone who recognizes the encoding can reverse it.

## Question 2 – RSA decryption

The instructor describes a challenge that provides:

- `N` – RSA modulus
- `e` – public exponent
- `C` – ciphertext

The task is to recover the plaintext/flag by deriving the private exponent or otherwise solving the RSA instance.

### RSA formulas

RSA modulus:

\[
N = p \times q
\]

Euler's totient for two distinct primes:

\[
\varphi(N) = (p-1)(q-1)
\]

Private exponent:

\[
d \equiv e^{-1} \pmod{\varphi(N)}
\]

RSA decryption:

\[
M = C^d \bmod N
\]

Where:
- `p` and `q` are the prime factors of `N`.
- `N` is the modulus.
- `e` is the public exponent.
- `d` is the private exponent.
- `C` is the ciphertext.
- `M` is the recovered message represented as an integer.

The challenge's actual values and flag are not present in the transcript, so they must be taken from the lab files rather than guessed.

## Questions 3 and 4

The transcript confirms that the Day 7 lab contains four questions, but the provided transcript does not preserve enough detail to document the complete challenge inputs, solutions, or flags for Questions 3 and 4.

We should inspect the original Day 7 lab archive before attempting those questions.

---

# Part 8 – Revision of the seven-day cryptography track

The instructor briefly revises the major topics from each day.

| Day | Main topic | Key concepts |
|---|---|---|
| Day 1 | Cryptography foundations | Purpose of cryptography, types of cryptography, entropy, secure randomness, classical ciphers, Kerckhoffs's principle |
| Day 2 | Symmetric cryptography | Symmetric keys, AES, AES modes, encryption/decryption pipeline |
| Day 3 | Asymmetric cryptography | Public/private keys, RSA, key generation, mathematical operations |
| Day 4 | Hashing and password security | Hash functions, password hashes, MACs, brute-force and dictionary attacks |
| Day 5 | Digital trust | Digital signatures, PKI, certificates, TLS, OpenSSL |
| Day 6 | Real-world cryptographic weaknesses | Padding oracles, weak randomness, RSA broadcast attack, Wiener attack, implementation mistakes and other vulnerabilities |
| Day 7 | Protocols and the future | Downgrade attacks, compression oracles, replay attacks, secure messaging, Zero Trust, cryptographic agility, post-quantum cryptography |

## Important revision points mentioned by the instructor

### Symmetric cryptography
- AES was discussed as the standard symmetric encryption algorithm.
- The instructor highlighted AES-256 and AES-GCM.
- GCM provides authenticated encryption when used correctly, including correct nonce management.

### Asymmetric cryptography
- RSA uses public and private keys.
- The security of RSA depends on appropriate key sizes and secure implementation.
- The course also covered ECDSA.

### Hashing and password security
- Hashing is not encryption.
- Password storage should use password-hashing functions designed to resist guessing attacks.
- Dictionary and brute-force attacks try candidate passwords.

### PKI
PKI stands for **Public Key Infrastructure**.

It supports the management and validation of public-key identities and digital certificates.

### Day 6 vulnerabilities
The instructor revisited implementation weaknesses and attacks including padding oracles, weak randomness, and RSA-related attacks.

---

# Part 9 – Key takeaways

1. A strong cipher cannot compensate for a weak protocol or poor implementation.
2. Downgrade attacks try to force weaker protocol or cryptographic settings.
3. Compression behaviour can leak information about secrets.
4. Replay attacks reuse valid messages or requests.
5. TLS 0-RTT improves connection speed but requires replay-aware application design.
6. End-to-end encryption protects message contents between intended endpoints.
7. Ratcheting mechanisms evolve keys and can provide forward secrecy and post-compromise security.
8. Zero Trust requires explicit verification rather than automatic trust.
9. Short-lived credentials and automatic key rotation reduce exposure.
10. Cryptographic agility makes future algorithm migration easier.
11. Post-quantum cryptography prepares systems for potential quantum-computing threats.
12. Harvest Now, Decrypt Later is a reason to plan long-term cryptographic migration.

---

# Quick revision questions

**1. What is a protocol-level attack?**  
An attack against the way systems establish or conduct communication, rather than necessarily breaking the cipher itself.

**2. What is a downgrade attack?**  
An attempt to force a connection to use an older or weaker protocol or cryptographic configuration.

**3. What does TLS stand for?**  
Transport Layer Security.

**4. What is a compression oracle?**  
A side channel in which observable compression behaviour can reveal information about secret data.

**5. What is a replay attack?**  
Capturing and resending a previously valid message or request.

**6. What does 0-RTT mean?**  
Zero round-trip time; it allows early data during certain resumed TLS connections.

**7. What is E2EE?**  
End-to-end encryption: data is encrypted at the sender's endpoint and decrypted at the intended recipient's endpoint.

**8. What is a ratchet?**  
A mechanism that evolves cryptographic keys as communication progresses.

**9. What is Zero Trust?**  
A security model that does not trust users, devices, or requests by default and requires explicit verification.

**10. What is mTLS?**  
Mutual TLS, where both communicating sides authenticate using certificates.

**11. What is cryptographic agility?**  
The ability to replace or upgrade cryptographic algorithms and protocols without redesigning the whole system.

**12. What is post-quantum cryptography?**  
Cryptography designed to resist attacks from both classical computers and sufficiently capable quantum computers.

**13. What is Harvest Now, Decrypt Later?**  
Collecting encrypted data now with the intention of decrypting it in the future.

**14. What does PKI stand for?**  
Public Key Infrastructure.

---

## Accuracy and lab-status note

These notes are based on the uploaded Day 7 class transcript. Some explanations are clarified for readability, and the distinction between post-quantum cryptography and quantum cryptography is made explicit.

The transcript does not include the original Day 7 lab archive, the complete values for the RSA question, or all four official flags. Those details should be verified from the actual lab files. No missing flag has been guessed.

**End of Day 7 – End of the Cryptography Track (Track 1).**
