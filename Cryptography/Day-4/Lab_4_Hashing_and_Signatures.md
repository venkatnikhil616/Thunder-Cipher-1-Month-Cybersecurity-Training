# ThunderCipher Lab 4 — Hashing and Signatures

**Difficulty:** Easy  
**Challenge archive:** `Lab4-Hashing-and-Signatures.zip`  
**Result:** 5/5 flags recovered and checked against the supplied challenge files.

This write-up follows the five questions in the lab. It explains the techniques, gives reproducible Python/OpenSSL examples, and records the recovered flags.

> Run these exercises only against the supplied lab files or systems you are authorized to test.

---

## Table of Contents

1. [Question 1 — Identify and Recover the Hashes](#1-question-1--identify-and-recover-the-hashes)
2. [Question 2 — Recover the Salted Admin PIN](#2-question-2--recover-the-salted-admin-pin)
3. [Question 3 — Find the Weak HMAC Secret](#3-question-3--find-the-weak-hmac-secret)
4. [Question 4 — Verify the Signed Orders](#4-question-4--verify-the-signed-orders)
5. [Question 5 — ECDSA Nonce Reuse and AES Decryption](#5-question-5--ecdsa-nonce-reuse-and-aes-decryption)
6. [Useful Commands and Python Functions](#6-useful-commands-and-python-functions)
7. [Quick Revision](#7-quick-revision)

---

## 1. Question 1 — Identify and Recover the Hashes

**Challenge file:** `question-1/hashes.txt`

**Task:** Recover the three passwords and submit them in the given order.

### Hashes supplied

```text
1: 0571749e2ac330a7455809c6b0e7af90
2: af8978b1797b72acfff9595a5a2a373ec3d9106d
3: 04e77bf8f95cb3e1a36a59d1e93857c411930db646b46c218a0352e432023cf2
```

### Step 1: Identify the likely algorithms

The digest lengths give us a useful clue:

| Hash | Length in hexadecimal | Likely algorithm |
|---|---:|---|
| 1 | 32 characters | MD5 |
| 2 | 40 characters | SHA-1 |
| 3 | 64 characters | SHA-256 |

Digest length alone is not absolute proof of the algorithm, but it is a useful first identification step in this lab.

### Step 2: Recover the passwords

The recovered values are:

| Hash | Algorithm | Password |
|---|---|---|
| 1 | MD5 | `sunshine` |
| 2 | SHA-1 | `dragon` |
| 3 | SHA-256 | `princess` |

These values were checked by hashing each candidate and comparing its digest with the corresponding value in `hashes.txt`.

### Verify with Python

```python
import hashlib

checks = [
    (hashlib.md5, "sunshine",
     "0571749e2ac330a7455809c6b0e7af90"),

    (hashlib.sha1, "dragon",
     "af8978b1797b72acfff9595a5a2a373ec3d9106d"),

    (hashlib.sha256, "princess",
     "04e77bf8f95cb3e1a36a59d1e93857c411930db646b46c218a0352e432023cf2"),
]

for algorithm, password, expected in checks:
    actual = algorithm(password.encode()).hexdigest()
    print(password, actual == expected)
```

Each check should print `True`.

### Flag 1

```text
ThunderCipher{sunshine_dragon_princess}
```

### What we learned

- MD5 produces a 128-bit digest, usually shown as 32 hexadecimal characters.
- SHA-1 produces a 160-bit digest, usually shown as 40 hexadecimal characters.
- SHA-256 produces a 256-bit digest, usually shown as 64 hexadecimal characters.
- Weak passwords can be recovered by testing candidate passwords and comparing their hashes.
- MD5 and SHA-1 are not suitable for new security-sensitive designs.

---

## 2. Question 2 — Recover the Salted Admin PIN

**Challenge file:** `question-2/shadow.txt`

### Challenge data

```text
algorithm = sha256(salt + pin)
salt = 202c4c5c0c6cf422
hash = 08320af4f436e74f3a26b6d036b82c9730d1cf3602bf812ad84ca860d6c1fd31
```

The task is to recover the six-digit PIN.

### Understand the construction

The challenge explicitly tells us that the hash is calculated as:

\[
H=\operatorname{SHA256}(\text{salt}+\text{PIN})
\]

The salt is treated as text and concatenated before the PIN.

A salt makes identical passwords produce different stored hashes when different salts are used. However, it does not make a short PIN impossible to guess. There are only one million possible six-digit PINs, including leading zeroes.

### Python solution

```python
import hashlib

salt = "202c4c5c0c6cf422"
target_hash = (
    "08320af4f436e74f3a26b6d036b82c9730d1cf3602bf812ad84ca860d6c1fd31"
)

for number in range(1_000_000):
    pin = f"{number:06d}"

    candidate_hash = hashlib.sha256(
        (salt + pin).encode()
    ).hexdigest()

    if candidate_hash == target_hash:
        print("Recovered PIN:", pin)
        break
```

### Recovered PIN

```text
120728
```

### Flag 2

```text
ThunderCipher{s4lt_c4nt_s4v3_sh0rt_p1ns_120728}
```

### What we learned

- A salt is not a secret key; it is normally stored alongside the password hash.
- A unique random salt prevents simple precomputed hash tables from being reused across accounts.
- A salt does not increase the number of possible PINs.
- A short PIN can still be checked offline if an attacker obtains the hash and salt.
- Real password storage should use a dedicated password-hashing function such as Argon2id, scrypt, bcrypt or PBKDF2 with appropriate parameters—not a single fast SHA-256 operation.

---

## 3. Question 3 — Find the Weak HMAC Secret

**Challenge file:** `question-3/cookie.txt`

### Challenge data

```text
message = user=student;role=guest;expires=2026-12-20
hmac_sha256 = afb0e7e37854d2abd3963813bcc34234406238130e2fb511a5b6ddca51f4fb5a
```

The task is to find the secret key used to generate the HMAC-SHA256 value.

### What is HMAC?

HMAC stands for **Hash-based Message Authentication Code**. It combines a hash function with a secret key.

It helps verify:

- **Integrity:** the message has not been changed.
- **Authenticity:** the creator knows the shared secret key.

HMAC does not encrypt the message. The message remains readable.

### Why is the key weak?

The lab uses a short, guessable secret. If the possible key format is known or constrained, candidate keys can be tested by calculating an HMAC for the supplied message and comparing it with the target tag.

The recovered key is:

```text
upxe
```

### Verify the key with Python

```python
import hmac
import hashlib

message = b"user=student;role=guest;expires=2026-12-20"
secret_key = b"upxe"

calculated = hmac.new(
    secret_key,
    message,
    hashlib.sha256
).hexdigest()

expected = (
    "afb0e7e37854d2abd3963813bcc34234406238130e2fb511a5b6ddca51f4fb5a"
)

print("HMAC matches:", hmac.compare_digest(calculated, expected))
```

The result should be:

```text
HMAC matches: True
```

### Optional: search a known four-lowercase-letter key space

This example is appropriate for reproducing the small, constrained lab search. It tests only four-character lowercase keys.

```python
import hmac
import hashlib
from itertools import product
import string

message = b"user=student;role=guest;expires=2026-12-20"
expected = (
    "afb0e7e37854d2abd3963813bcc34234406238130e2fb511a5b6ddca51f4fb5a"
)

alphabet = string.ascii_lowercase

for chars in product(alphabet, repeat=4):
    candidate = "".join(chars).encode()

    tag = hmac.new(
        candidate,
        message,
        hashlib.sha256
    ).hexdigest()

    if hmac.compare_digest(tag, expected):
        print("Recovered key:", candidate.decode())
        break
```

### Flag 3

```text
ThunderCipher{w34k_hm4c_k3y_upxe}
```

### What we learned

- HMAC uses a secret key; a plain hash does not.
- A strong hash algorithm cannot compensate for a weak secret key.
- Use long, random, securely generated keys.
- Use `hmac.compare_digest()` to compare authentication tags safely.
- HMAC authenticates data but does not hide or encrypt it.

---

## 4. Question 4 — Verify the Signed Orders

**Challenge directory:** `question-4/`

Files include:

- `public_key.pem`
- `messages/order_1.txt` through `messages/order_8.txt`
- `messages/order_1.sig` through `messages/order_8.sig`

Only one order has a valid RSA signature under the supplied public key.

### What is a digital signature?

A digital signature provides a way to verify the origin and integrity of a message.

In a typical public-key signature system:

1. The signer uses their private key to create a signature.
2. The receiver uses the corresponding public key to verify it.
3. If verification succeeds, the signed message matches the signature under that public key.

A signature does not automatically mean that the content is safe or true. It tells us that the signature verifies under the key we chose to trust.

### Verify an order with OpenSSL

The `.sig` files in this challenge contain Base64-encoded RSA signatures. OpenSSL expects the decoded signature bytes, so decode each file before verification.

From the extracted `Lab4-Hashing-and-Signatures` directory:

```bash
cd question-4

for i in 1 2 3 4 5 6 7 8
do
    base64 -d "messages/order_${i}.sig" > "/tmp/order_${i}.bin"

    echo "Checking order $i"

    openssl dgst -sha256 \
        -verify public_key.pem \
        -signature "/tmp/order_${i}.bin" \
        "messages/order_${i}.txt"
done
```

The genuine order returns:

```text
Verified OK
```

The other seven return:

```text
Verification failure
```

### Result

Only `order_3.txt` has a valid signature.

Its contents include:

```text
ThunderCipher{0nly_tru5t_v3r1f13d_s1gn4tur3s}
```

### Flag 4

```text
ThunderCipher{0nly_tru5t_v3r1f13d_s1gn4tur3s}
```

### What we learned

- A signature must be verified, not merely observed.
- Use the trusted public key to verify the signed data.
- A valid signature detects changes to the signed content.
- The identity attached to a file name or message is not a substitute for cryptographic verification.
- Trust depends on whether the public key itself is authentic and trusted.

---

## 5. Question 5 — ECDSA Nonce Reuse and AES Decryption

**Challenge directory:** `question-5/`

Files:

- `signatures.txt`
- `flag.enc`

This is the most mathematical question in the lab.

### Understand ECDSA

ECDSA stands for **Elliptic Curve Digital Signature Algorithm**.

The challenge uses the `secp256k1` elliptic curve and SHA-256 to hash each signed message.

The signature contains two values:

- `r`
- `s`

ECDSA signing uses a secret private key `d` and a per-signature secret nonce `k`.

A critical rule is:

**The nonce `k` must never be reused for different messages with the same private key.**

If it is reused, an attacker who sees the two signatures and the messages can recover the private key.

### Values from signatures.txt

The challenge gives:

```text
curve = secp256k1
hash = sha256 (z = int(sha256(message)))

message1 = Transfer 10 credits to Alice
r1 = 0x3ec8e3d3d69c76847633ae0ef743f0bb6da0baf1597cc4a998347e2b41188ab6
s1 = 0xa4c1894efde0ef8fe71b14b6bc4a7d2de6406383db2637c4461eebf05494ee33

message2 = Transfer 99 credits to Bob
r2 = 0x3ec8e3d3d69c76847633ae0ef743f0bb6da0baf1597cc4a998347e2b41188ab6
s2 = 0x335c9f40667745f30cef0c91a890b6f4c2a0fd32dfa3f3f6bcaa0b906d736963
```

Notice:

\[
r_1=r_2
\]

This is the warning sign that the same nonce was reused in this challenge.

### ECDSA equations

Let:

- `n` be the order of the secp256k1 base point.
- `z1` and `z2` be the integer SHA-256 hashes of the two messages.
- `r` be the common signature component.
- `s1` and `s2` be the signature components.
- `k` be the reused nonce.
- `d` be the private key.

For each signature:

\[
s_1=k^{-1}(z_1+rd)\pmod n
\]

\[
s_2=k^{-1}(z_2+rd)\pmod n
\]

Subtracting the equations gives:

\[
k=(z_1-z_2)(s_1-s_2)^{-1}\pmod n
\]

Then recover the private key:

\[
d=(s_1k-z_1)r^{-1}\pmod n
\]

The inverse operations are modular inverses modulo the curve order `n`.

### Python: recover the nonce and private key

```python
import hashlib

# Order of the secp256k1 base point
n = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141

message1 = b"Transfer 10 credits to Alice"
message2 = b"Transfer 99 credits to Bob"

r1 = int(
    "3ec8e3d3d69c76847633ae0ef743f0bb6da0baf1597cc4a998347e2b41188ab6",
    16
)

s1 = int(
    "a4c1894efde0ef8fe71b14b6bc4a7d2de6406383db2637c4461eebf05494ee33",
    16
)

r2 = int(
    "3ec8e3d3d69c76847633ae0ef743f0bb6da0baf1597cc4a998347e2b41188ab6",
    16
)

s2 = int(
    "335c9f40667745f30cef0c91a890b6f4c2a0fd32dfa3f3f6bcaa0b906d736963",
    16
)

assert r1 == r2

z1 = int.from_bytes(hashlib.sha256(message1).digest(), "big")
z2 = int.from_bytes(hashlib.sha256(message2).digest(), "big")

r = r1

k = ((z1 - z2) * pow((s1 - s2) % n, -1, n)) % n
d = ((s1 * k - z1) * pow(r, -1, n)) % n

print("Recovered nonce k:", hex(k))
print("Recovered private key d:", hex(d))
```

### Recovered values

```text
k = 0x53dfb02028606a452b7755dac02a21244dbbc5cc18b70398b211ba3bb32dc93d

d = 0x06badb3bfa2dcc023741bc6e1f5707398dc8666bab4b7d3af882781c1c460458
```

The private key can be checked by deriving its public key and comparing the public coordinates with `Qx` and `Qy` in `signatures.txt`.

### Verify the recovered public key with Python

Install the cryptography library if needed:

```bash
python -m pip install cryptography
```

Then run:

```python
from cryptography.hazmat.primitives.asymmetric import ec

d = int(
    "06badb3bfa2dcc023741bc6e1f5707398dc8666bab4b7d3af882781c1c460458",
    16
)

private_key = ec.derive_private_key(d, ec.SECP256K1())
public_numbers = private_key.public_key().public_numbers()

print("Qx:", hex(public_numbers.x))
print("Qy:", hex(public_numbers.y))
```

The result matches the public coordinates supplied in the challenge:

```text
Qx = 0x276ef9ab080c7645e613f6a791b715b1832f018ef763b652f912471db71038d9
Qy = 0x7cac65b1982cb4a9f2bf8a43de08a48cf51b6275b37c8a212ded86e10731685
```

### Decrypt flag.enc

The encrypted file is structured as:

- First 16 bytes: AES-CBC initialization vector (IV)
- Remaining bytes: AES ciphertext

The challenge derives the AES key as the first 16 bytes of:

\[
\operatorname{SHA256}(d_{\text{32-byte big-endian}})
\]

In other words, encode the recovered private scalar as exactly 32 big-endian bytes, hash those bytes with SHA-256, and take the first 16 bytes for the AES-128 key.

Install the required library:

```bash
python -m pip install cryptography
```

### Python decryption code

Run this script from the extracted `question-5` directory:

```python
import hashlib
from pathlib import Path
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.padding import PKCS7

d = int(
    "06badb3bfa2dcc023741bc6e1f5707398dc8666bab4b7d3af882781c1c460458",
    16
)

# Convert private scalar to exactly 32 big-endian bytes
private_key_bytes = d.to_bytes(32, "big")

# SHA-256, then use the first 16 bytes as the AES-128 key
aes_key = hashlib.sha256(private_key_bytes).digest()[:16]

encrypted_file = Path("flag.enc").read_bytes()

iv = encrypted_file[:16]
ciphertext = encrypted_file[16:]

cipher = Cipher(
    algorithms.AES(aes_key),
    modes.CBC(iv)
)

decryptor = cipher.decryptor()
padded_plaintext = decryptor.update(ciphertext) + decryptor.finalize()

unpadder = PKCS7(algorithms.AES.block_size).unpadder()
plaintext = unpadder.update(padded_plaintext) + unpadder.finalize()

print(plaintext.decode())
```

The decrypted message is:

```text
ThunderCipher{r3us3d_n0nc3_l34ks_3cdsa_k3y}
```

### Flag 5

```text
ThunderCipher{r3us3d_n0nc3_l34ks_3cdsa_k3y}
```

### What we learned

- ECDSA depends on a secret nonce for every signature.
- Reusing the same nonce for different messages can reveal the private key.
- The repeated `r` value was the clue in this challenge.
- Once the private key was recovered, its public key was derived and matched against the supplied public key.
- The recovered private key was then used in the challenge's SHA-256 key derivation and AES-CBC decryption process.

---

## 6. Useful Commands and Python Functions

### Extract the challenge archive

```bash
unzip Lab4-Hashing-and-Signatures.zip -d lab4
cd lab4/Lab4-Hashing-and-Signatures
find . -type f
```

### Check available tools

```bash
python --version
openssl version
```

### Install Python libraries used in the examples

```bash
python -m pip install cryptography
```

### Useful Python functions

| Function | Purpose |
|---|---|
| `hashlib.md5()` | Calculates an MD5 digest |
| `hashlib.sha1()` | Calculates a SHA-1 digest |
| `hashlib.sha256()` | Calculates a SHA-256 digest |
| `hmac.new()` | Calculates an HMAC |
| `hmac.compare_digest()` | Compares authentication tags safely |
| `pow(a, -1, n)` | Calculates the modular inverse of `a` modulo `n` |
| `int.from_bytes()` | Converts bytes into an integer |
| `int.to_bytes()` | Converts an integer into bytes |
| `hashlib.sha256(data).digest()` | Returns the raw 32-byte SHA-256 digest |
| `hashlib.sha256(data).hexdigest()` | Returns the digest as hexadecimal text |

---

## 7. Quick Revision

| Question | Topic | Main weakness or technique |
|---|---|---|
| 1 | Hash identification | Weak passwords matched against MD5, SHA-1 and SHA-256 |
| 2 | Salted PIN | Small six-digit search space |
| 3 | HMAC | Weak four-character secret key |
| 4 | RSA signatures | Verify each signature against the trusted public key |
| 5 | ECDSA | Reused nonce exposes the private key |

### Important concepts

**Hashing:** A one-way transformation that produces a fixed-length digest.

**Salt:** A random value added to a password before password hashing. It prevents simple precomputed-table reuse but does not make a short PIN unguessable.

**HMAC:** A keyed message authentication code that provides message integrity and authenticity, not encryption.

**Digital signature:** A cryptographic mechanism used to verify that data matches a signature created by the corresponding private key.

**Nonce:** A value intended for one-time use. Reusing an ECDSA nonce for different messages can expose the private key.

**AES-CBC:** A block cipher mode that uses an initialization vector. The IV is not the encryption key.

---

## Final Flag List

```text
FLAG 1:
ThunderCipher{sunshine_dragon_princess}

FLAG 2:
ThunderCipher{s4lt_c4nt_s4v3_sh0rt_p1ns_120728}

FLAG 3:
ThunderCipher{w34k_hm4c_k3y_upxe}

FLAG 4:
ThunderCipher{0nly_tru5t_v3r1f13d_s1gn4tur3s}

FLAG 5:
ThunderCipher{r3us3d_n0nc3_l34ks_3cdsa_k3y}
```

**Lab 4 completed: 5/5 flags.**

The main lesson is that strong cryptographic algorithms can still fail when passwords are weak, secrets are guessable, signatures are not verified, or cryptographic nonces are reused.
