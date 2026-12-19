# ThunderCipher – Day 5: PKI & Certificates

## Challenge information

- **Lab:** Lab 5 – PKI & Certificates
- **Difficulty:** Easy
- **Author:** p4nth3r
- **Flag format:** `ThunderCipher{...}`

This document records the four flags captured during Day 5. Question 3's decryption procedure is documented from the successful terminal output. Questions 1, 2, and 4 are recorded from the earlier challenge-solving results.

---

## Question 1 – Extract information from an X.509 certificate

**Flag:**

```text
ThunderCipher{x509_f13lds_h1d3_s3cr3ts}
```

The flag was assembled from three separate parts hidden in the `server.pem` X.509 certificate:

1. `ThunderCipher{x509_`
2. `f13lds_`
3. `h1d3_s3cr3ts}`

**Concept:** X.509 certificates contain structured fields and extensions. Certificate metadata can contain information beyond the obvious subject and issuer details, so inspect the certificate fields carefully.

---

## Question 2 – Identify the certificate signed by the root CA

**Flag:**

```text
ThunderCipher{ch41n_0f_trust_v3r1f13d}
```

The certificate identified during the challenge was `server_5.pem`.

**Concept:** A certificate authority (CA) signs certificates to establish trust. The certificate's signature and issuer chain can be checked against the trusted root CA certificate.

---

## Question 3 – Unlock a private key and decrypt the flag

**Flag:**

```text
ThunderCipher{w34k_p4ssphr4s3_w34k_pr1v4t3_k3y}
```

### Steps performed

The encrypted private key was protected by the weak passphrase:

```text
iloveyou
```

The key was unlocked with:

```bash
openssl pkey -in private_key.pem -out unlocked_key.pem
```

The first decryption attempt used OpenSSL's default RSA padding and produced binary output rather than readable text. An OAEP attempt with the default digest also failed.

The successful command used RSA-OAEP with SHA-256:

```bash
openssl pkeyutl -decrypt \
  -inkey unlocked_key.pem \
  -in flag.enc \
  -out decrypted_sha256.bin \
  -pkeyopt rsa_padding_mode:oaep \
  -pkeyopt rsa_oaep_md:sha256
```

The plaintext was checked with:

```bash
file decrypted_sha256.bin
strings -a decrypted_sha256.bin
```

The output revealed the flag.

**Concepts:**
- Private-key passphrase protection
- RSA public-key encryption and private-key decryption
- RSA-OAEP padding
- Selecting the correct OAEP digest (SHA-256)

---

## Question 4 – Recover gamma's private key

**Flag:**

```text
ThunderCipher{sh4r3d_pr1m3s_br34k_c3rt1f1c4t3s}
```

The challenge involved a weakness caused by RSA certificates sharing a prime factor. A shared-prime weakness can allow an attacker to factor an RSA modulus and recover the corresponding private key.

**Concept:** RSA security depends on the difficulty of factoring the public modulus. If two RSA moduli share a prime factor, a greatest-common-divisor (GCD) calculation can reveal that factor and undermine the affected private key.

---

## Day 5 flag summary

| Question | Topic | Flag |
|---|---|---|
| 1 | X.509 certificate fields | `ThunderCipher{x509_f13lds_h1d3_s3cr3ts}` |
| 2 | Root CA and certificate trust | `ThunderCipher{ch41n_0f_trust_v3r1f13d}` |
| 3 | Weak private-key passphrase and RSA-OAEP | `ThunderCipher{w34k_p4ssphr4s3_w34k_pr1v4t3_k3y}` |
| 4 | Shared RSA primes and private-key recovery | `ThunderCipher{sh4r3d_pr1m3s_br34k_c3rt1f1c4t3s}` |

---

## Key takeaways

1. X.509 certificates contain structured metadata that should be inspected carefully.
2. A certificate's trust depends on a valid signature chain to a trusted CA.
3. Weak passphrases can expose encrypted private keys to offline guessing.
4. RSA decryption must use the padding scheme and digest expected by the encryption process.
5. Reusing prime factors across RSA keys can compromise the affected private keys.

**End of Day 5 challenge flag record.**
