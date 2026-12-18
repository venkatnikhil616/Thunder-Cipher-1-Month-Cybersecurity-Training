# ThunderCipher Day 4 — Password Security, Hashing and HMAC

**Session instructor:** Deepmala Singh  
**Topics:** Password security, cryptographic hash functions, password verification, hash-cracking concepts, salting, SHA-256 and HMAC  
**Notes basis:** The session outline and close paraphrase supplied by the learner.

> Use these techniques only with sample data, challenge files, or systems you are authorized to test.

## Table of Contents

1. [Day 3 Revision: RSA](#1-day-3-revision-rsa)
2. [What Is Hashing?](#2-what-is-hashing)
3. [Common Hash Algorithms](#3-common-hash-algorithms)
4. [How Password Verification Works](#4-how-password-verification-works)
5. [Brute-Force and Dictionary Attacks](#5-brute-force-and-dictionary-attacks)
6. [What Makes a Hash Function Secure?](#6-what-makes-a-hash-function-secure)
7. [How SHA-256 Works](#7-how-sha-256-works)
8. [Salted Password Hashes and PIN Recovery](#8-salted-password-hashes-and-pin-recovery)
9. [HMAC and Authentication Cookies](#9-hmac-and-authentication-cookies)
10. [Python Practice](#10-python-practice)
11. [Quick Revision](#11-quick-revision)
12. [Day 4 Takeaways](#12-day-4-takeaways)

---

## 1. Day 3 Revision: RSA

The session begins by revisiting the previous day's RSA challenges.

RSA is an asymmetric cryptographic algorithm. It uses a public key and a private key.

Important values:

- `p` and `q`: prime numbers
- `n`: modulus, calculated as `p × q`
- `e`: public exponent
- `d`: private exponent
- `c`: ciphertext
- `m`: original message represented as an integer

### RSA formulas

Calculate the modulus:

\[
n=pq
\]

Calculate Euler's totient:

\[
\phi(n)=(p-1)(q-1)
\]

Calculate the private exponent:

\[
d=e^{-1}\pmod{\phi(n)}
\]

Decrypt:

\[
m=c^d\bmod n
\]

Python supports modular exponentiation directly:

```python
plaintext_number = pow(ciphertext, d, n)
```

### Factoring a weak RSA modulus with SymPy

For a deliberately weak or small lab modulus:

```python
from sympy import factorint

factors = factorint(n)
print(factors)
```

If the result contains two prime factors, use them as `p` and `q`, calculate `phi`, find `d`, and decrypt. Properly generated RSA moduli of secure sizes are not practically factored this way.

### Convert an integer into readable text

```python
message = plaintext_number.to_bytes(
    (plaintext_number.bit_length() + 7) // 8,
    "big"
)
print(message.decode())
```

---

## 2. What Is Hashing?

A cryptographic hash function takes input data and produces a fixed-length output called a **hash** or **digest**.

Example:

```text
Input: hello
SHA-256:
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
```

### Main properties

1. **Deterministic:** The same input produces the same hash when the algorithm and encoding are the same.
2. **Fixed-length output:** A given algorithm always produces a digest of a fixed size.
3. **One-way:** It should be computationally infeasible to recover the original input from the digest.
4. **Preimage resistance:** Given a digest, it should be difficult to find an input that produces it.
5. **Second-preimage resistance:** Given one input, it should be difficult to find a different input with the same digest.
6. **Collision resistance:** It should be difficult to find any two different inputs with the same digest.
7. **Avalanche effect:** A tiny input change should produce a substantially different-looking digest.

### Hashing is not encryption

| Hashing | Encryption |
|---|---|
| Designed to be one-way | Designed to be reversible with a key |
| No decryption key | Uses encryption/decryption keys |
| Used for integrity checks and password verification | Used to protect confidentiality |

A hash is not normally “decrypted.” In a password audit, candidate passwords are guessed, hashed using the same process, and compared with the stored digest.

---

## 3. Common Hash Algorithms

The session discusses MD5, SHA-1 and SHA-256.

| Algorithm | Digest length | Security status |
|---|---:|---|
| MD5 | 128 bits (32 hex characters) | Broken for collision resistance; not suitable for password storage |
| SHA-1 | 160 bits (40 hex characters) | Deprecated for collision-resistant security uses |
| SHA-256 | 256 bits (64 hex characters) | Secure for general cryptographic hashing when used appropriately |

### Why MD5 and SHA-1 are not recommended

Practical collision attacks have been demonstrated against MD5 and SHA-1. A collision means two different inputs produce the same digest.

Do not use MD5 or SHA-1 for new security-sensitive designs.

### Is SHA-256 enough for password storage?

Not by itself. SHA-256 is fast, which is useful for integrity applications but also lets an attacker test many password guesses quickly if a password database is stolen.

Password storage should use a dedicated password-hashing algorithm with a salt and configurable work factor, such as:

- Argon2id
- scrypt
- bcrypt
- PBKDF2, configured appropriately

---

## 4. How Password Verification Works

A secure application should not store users' plaintext passwords.

### Registration

1. The user chooses a password.
2. The server generates a unique random salt.
3. The server runs a password-hashing function on the password and salt.
4. The server stores the salt, resulting password hash and algorithm parameters.

### Login

1. The user enters their password.
2. The server retrieves the stored salt and parameters for that account.
3. The server runs the same password-hashing process on the entered password.
4. The server compares the calculated result with the stored result.
5. If they match, authentication succeeds.

The server does not need to recover or decrypt the original password.

### Simplified flow

```text
Registration:
Password + unique salt
        |
        v
Password-hashing algorithm
        |
        v
Store salt + password hash

Login:
Entered password + stored salt
        |
        v
Same password-hashing algorithm
        |
        v
Compare calculated hash with stored hash
        |
        v
Accept or reject login
```

Real password-storage formats also store algorithm parameters. Use a maintained password-hashing library rather than designing your own scheme.

---

## 5. Brute-Force and Dictionary Attacks

Both methods try candidate passwords, but they choose candidates differently.

### Brute-force attack

A brute-force attack systematically tries combinations from a defined character set.

A small PIN search might try:

```text
0000
0001
0002
0003
...
9999
```

If there are `N` possible characters and the password has length `L`, a fixed-length search has:

\[
N^L
\]

possible combinations.

### Dictionary attack

A dictionary attack tries likely passwords from a wordlist or candidate list, such as common passwords, dictionary words, names, predictable number patterns and common substitutions.

### Comparison

| Brute force | Dictionary |
|---|---|
| Systematically tries combinations | Tries selected likely candidates |
| Search space can become enormous | Depends on candidate-list quality |
| Can cover a defined search space | May miss unusual passwords |
| Useful for small, constrained spaces | Effective against common or predictable passwords |

### Password strength

Long, unique and unpredictable passwords are generally harder to guess than short, predictable ones. The session recommends aiming for around 14–16 characters with a mixture of character types. Length and unpredictability matter more than simply adding symbols to a predictable word.

Use a password manager to generate and store unique passwords. Enable multi-factor authentication where available.

---

## 6. What Makes a Hash Function Secure?

### Preimage resistance

Given a hash value `h`, it should be infeasible to find an input `x` such that:

\[
H(x)=h
\]

### Second-preimage resistance

Given an input `x1`, it should be infeasible to find a different input `x2` such that:

\[
H(x1)=H(x2)
\]

### Collision resistance

It should be infeasible to find any two different inputs `x1` and `x2` for which:

\[
H(x1)=H(x2)
\]

### Avalanche effect

A tiny change to the input should change many bits of the digest.

```text
SHA256("hello") != SHA256("Hello")
```

The outputs should look unrelated, even though the inputs differ only in letter case.

---

## 7. How SHA-256 Works

SHA-256 belongs to the SHA-2 family. It processes input data in 512-bit blocks and produces a 256-bit digest.

At a high level:

1. **Padding:** The message is padded to fit the required block structure.
2. **Length encoding:** The original message length is included at the end of the padded message.
3. **Block processing:** The padded message is split into 512-bit blocks.
4. **Message schedule:** Each block is expanded into 64 words for processing.
5. **Compression rounds:** The algorithm performs 64 rounds of bitwise operations, modular additions and logical functions.
6. **Final digest:** The internal state is combined to produce the 256-bit hash.

### Padding overview

SHA-256 appends a single `1` bit, then enough `0` bits, and finally a 64-bit representation of the original message length. The padded message length becomes a multiple of 512 bits.

### Calculate SHA-256 in Python

```python
import hashlib

text = "hello"
digest = hashlib.sha256(text.encode()).hexdigest()

print(digest)
```

`.encode()` converts text into bytes. `.hexdigest()` returns the digest as hexadecimal text.

---

## 8. Salted Password Hashes and PIN Recovery

A **salt** is a random value added to a password before password hashing.

Conceptually:

\[
\text{digest}=H(\text{salt}\ ||\ \text{password})
\]

Here, `||` means concatenation.

### Why use a salt?

A unique random salt for each password:

- Makes identical passwords produce different stored results.
- Prevents direct reuse of precomputed hash lookup tables across accounts.
- Makes each password hash require its own guessing work.

A salt does not make a weak PIN strong. A short PIN still has a small search space. If an attacker obtains the salt and hash, they can test possible PINs offline.

### Lab concept: checking a small PIN space

1. Read the salt and target digest from the challenge.
2. Generate a candidate PIN in the allowed range.
3. Combine it with the salt using the exact order and encoding specified by the challenge.
4. Calculate SHA-256.
5. Compare the candidate digest with the target digest.
6. If they match, the candidate is the recovered PIN.

### Python example with sample data

This example demonstrates the method with a sample PIN and salt. It is not the challenge's actual answer.

```python
import hashlib

salt = "lab-salt"
target_pin = "0427"

# Example format: salt followed by PIN
target_hash = hashlib.sha256(
    (salt + target_pin).encode()
).hexdigest()

for number in range(10000):
    candidate = f"{number:04d}"

    candidate_hash = hashlib.sha256(
        (salt + candidate).encode()
    ).hexdigest()

    if candidate_hash == target_hash:
        print("Recovered PIN:", candidate)
        break
```

### Details to verify in a real challenge

The exact construction matters. A challenge might use `salt + pin`, `pin + salt`, or a salt represented as raw bytes rather than text. Inspect the challenge instructions and files to determine:

- Salt value
- Salt representation
- Concatenation order
- Character encoding
- Hash algorithm
- PIN length and allowed characters

Do not assume every salted hash uses the same format.

### Why this is not recommended for real password storage

A single SHA-256 operation is very fast. Real password storage should use a dedicated password-hashing algorithm such as Argon2id, scrypt, bcrypt or PBKDF2, with unique salts and appropriate parameters.

---

## 9. HMAC and Authentication Cookies

HMAC means **Hash-based Message Authentication Code**. It combines a cryptographic hash function with a secret key to authenticate a message.

\[
\operatorname{HMAC}(K,m)
\]

Where:

- `K` is the secret key.
- `m` is the message.
- The result is a message authentication code (tag).

HMAC helps a receiver verify:

1. **Integrity:** The message has not been modified.
2. **Authenticity:** The message was created by someone who knows the shared secret key.

HMAC does not encrypt or hide the message.

### HMAC-SHA256 in Python

```python
import hmac
import hashlib

secret_key = b"example-secret-key"
message = b"user=alice;role=user"

tag = hmac.new(
    secret_key,
    message,
    hashlib.sha256
).hexdigest()

print(tag)
```

### Verify an HMAC

```python
expected_tag = hmac.new(
    secret_key,
    message,
    hashlib.sha256
).hexdigest()

is_valid = hmac.compare_digest(tag, expected_tag)

print("Valid:", is_valid)
```

Use `hmac.compare_digest()` when comparing authentication tags to reduce timing-leak risks.

### HMAC and cookies

A web application may issue a cookie containing data and an authentication tag. When the browser sends the cookie back, the server verifies the tag using its secret key.

Conceptually:

```text
Cookie data + HMAC tag
```

If an attacker changes the cookie data without knowing the secret key, HMAC verification should fail.

**Important:** HMAC does not encrypt cookie contents. If the contents are sensitive, encryption and other appropriate protections are needed. Cookies should also use suitable attributes such as `Secure`, `HttpOnly` and `SameSite`, depending on the application.

### Hash versus HMAC

| Hash | HMAC |
|---|---|
| Does not require a secret key | Requires a shared secret key |
| Produces a digest of input data | Produces a keyed authentication tag |
| Anyone can calculate the hash | Only someone with the secret can create a valid tag |
| Can provide a fingerprint for integrity checks | Provides message integrity and authentication |

---

## 10. Python Practice

### A. Calculate MD5, SHA-1 and SHA-256

```python
import hashlib

message = b"ThunderCipher"

print("MD5:    ", hashlib.md5(message).hexdigest())
print("SHA-1:  ", hashlib.sha1(message).hexdigest())
print("SHA-256:", hashlib.sha256(message).hexdigest())
```

This is useful for recognizing digest formats in beginner labs. Do not use MD5 or SHA-1 for new security-sensitive designs.

### B. Demonstrate the avalanche effect

```python
import hashlib

first = hashlib.sha256(b"hello").hexdigest()
second = hashlib.sha256(b"Hello").hexdigest()

print("First: ", first)
print("Second:", second)
print("Same:", first == second)
```

The outputs should be different.

### C. Hash a file

```python
import hashlib

hasher = hashlib.sha256()

with open("sample.txt", "rb") as file:
    for chunk in iter(lambda: file.read(4096), b""):
        hasher.update(chunk)

print(hasher.hexdigest())
```

File hashing can help check whether a file has changed, provided the expected digest comes from a trusted source.

### D. Create an HMAC-SHA256 tag

```python
import hmac
import hashlib

key = b"my-secret-key"
message = b"important message"

tag = hmac.new(key, message, hashlib.sha256).hexdigest()
print(tag)
```

---

## 11. Quick Revision

| Term | Meaning |
|---|---|
| Hash function | Converts input data into a fixed-length digest |
| Digest | Output produced by a hash function |
| One-way | Designed to make recovering the input infeasible |
| Collision | Two different inputs produce the same digest |
| Preimage | An input that produces a given hash |
| Avalanche effect | A small input change causes a large output change |
| Salt | Random value added to a password before hashing |
| Brute force | Systematically tries possible candidates |
| Dictionary attack | Tries likely passwords from a candidate list |
| SHA-256 | A 256-bit cryptographic hash from the SHA-2 family |
| HMAC | A keyed message authentication code |
| Integrity | Assurance that data has not been changed |
| Authentication | Verification of identity or message origin |

### Quick questions

**1. Can a hash normally be decrypted?**  
No. Hash functions are designed to be one-way. Candidate inputs can be tested, but there is no general decryption operation.

**2. Why should passwords not be stored in plaintext?**  
A database leak would expose users' actual passwords immediately.

**3. Why is a salt used?**  
A unique random salt makes identical passwords produce different stored password hashes and prevents simple precomputed-table reuse.

**4. Does a salt make a weak PIN impossible to crack?**  
No. A small PIN space can still be searched offline if an attacker has the hash and salt.

**5. Why is MD5 unsuitable for modern security?**  
Practical collision attacks have broken its collision-resistance property.

**6. Is SHA-256 recommended for direct password storage?**  
No. Use a dedicated password-hashing function such as Argon2id, scrypt, bcrypt or PBKDF2.

**7. What does HMAC provide?**  
Message integrity and authentication for parties that share a secret key. It does not encrypt the message.

**8. What is the difference between brute force and dictionary attacks?**  
Brute force systematically tries combinations; a dictionary attack tries a selected list of likely passwords.

---

## 12. Day 4 Takeaways

Day 4 introduces the security concepts behind password storage and message authentication.

The key lessons are:

1. Hashing is one-way; it is not encryption.
2. MD5 and SHA-1 should not be used for new security-sensitive applications.
3. SHA-256 is useful for general cryptographic hashing, but it is too fast to use alone for password storage.
4. Passwords should be stored using a dedicated password-hashing function, a unique random salt and appropriate work parameters.
5. Brute-force and dictionary attacks exploit weak or predictable passwords.
6. A salt prevents simple precomputed-table reuse, but it does not make a weak password unguessable.
7. HMAC-SHA256 authenticates data and detects tampering; it does not hide the data.
8. Python's `hashlib` and `hmac` modules provide standard tools for practicing these concepts.

**Next:** Day 4 Lab — inspect the supplied challenge files, identify the hash formats and salt construction, solve each task, and verify every recovered flag against the expected `ThunderCipher{...}` format.
