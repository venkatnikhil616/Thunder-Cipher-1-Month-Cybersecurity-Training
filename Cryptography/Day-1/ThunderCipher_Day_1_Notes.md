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
# 14. Kali Linux / Termux Practical Commands

These commands can be practised in Kali NetHunter or Termux.

## 14.1 Update Packages

Kali Linux:
sudo apt update && sudo apt upgrade -y

Termux:
pkg update && pkg upgrade -y

## 14.2 Install Required Packages

Kali Linux:
sudo apt install openssl coreutils xxd -y

Termux:
pkg install openssl coreutils xxd -y

## 14.3 Check OpenSSL Version

openssl version

## 14.4 Base64 Encoding

echo -n "Hello World" | base64

Expected output:
SGVsbG8gV29ybGQ=

## 14.5 Base64 Decoding

echo -n "SGVsbG8gV29ybGQ=" | base64 -d

Expected output:
Hello World

## 14.6 Hexadecimal Encoding

echo -n "Hello" | xxd -p

Expected output:
48656c6c6f

## 14.7 Hexadecimal Decoding

echo "48656c6c6f" | xxd -r -p

Expected output:
Hello

## 14.8 Binary Representation

echo -n "A" | xxd -b

## 11.9 Generate SHA-256 Hash

echo -n "Hello" | sha256sum

## 14.10 Generate SHA-512 Hash

echo -n "Hello World" | sha512sum

## 14.11 Hash a File

echo "This is a test file" > test.txt

sha256sum test.txt

## 14.12 Verify File Integrity

sha256sum test.txt > checksum.txt

sha256sum -c checksum.txt

Expected output:
test.txt: OK

## 14.13 Caesar Cipher Encryption

Encrypt HELLO using a shift of +3.

echo "HELLO" | tr 'A-Z' 'D-ZABC'

Expected output:
KHOOR

## 14.14 Caesar Cipher Decryption

Decrypt KHOOR using a shift of -3.

echo "KHOOR" | tr 'D-ZABC' 'A-Z'

Expected output:
HELLO

## 14.15 ROT13 Encoding

echo "HELLO WORLD" | tr 'A-Za-z' 'N-ZA-Mn-za-m'

Expected output:
URYYB JBEYQ

## 14.16 ROT13 Decoding

echo "URYYB JBEYQ" | tr 'A-Za-z' 'N-ZA-Mn-za-m'

Expected output:
HELLO WORLD

## 14.17 Reverse a String

echo -n "HELLO" | rev

Expected output:
OLLEH

## 14.18 URL Encoding

python3 -c "import urllib.parse; print(urllib.parse.quote('Hello World!'))"

Expected output:
Hello%20World%21

## 14.19 URL Decoding

python3 -c "import urllib.parse; print(urllib.parse.unquote('Hello%20World%21'))"

Expected output:
Hello World!

## 14.20 Generate Random Bytes in Hexadecimal

openssl rand -hex 16

This generates 16 random bytes represented by 32 hexadecimal characters.

## 14.21 Generate Random Bytes in Base64

openssl rand -base64 16

## 14.22 Generate a Random 256-bit Key

openssl rand -hex 32

A 256-bit key contains 32 bytes.

## 14.23 Generate Random Bytes

openssl rand -hex 32

## 14.24 AES-256 Encryption Demonstration

Create a sample file:

echo "This is a secret message" > message.txt

Generate a random key:

openssl rand -hex 32

Generate a random IV:

openssl rand -hex 16

Set the generated values:

KEY="PASTE_YOUR_64_HEX_CHARACTER_KEY"

IV="PASTE_YOUR_32_HEX_CHARACTER_IV"

Encrypt the file:

openssl enc -aes-256-cbc -e -in message.txt -out encrypted.bin -K "$KEY" -iv "$IV"

## 14.25 AES-256 Decryption Demonstration

Decrypt the file using the same key and IV:

openssl enc -aes-256-cbc -d -in encrypted.bin -out decrypted.txt -K "$KEY" -iv "$IV"

View the decrypted message:

cat decrypted.txt

Expected output:
This is a secret message

Note: AES-CBC does not provide authentication. This is an educational demonstration, not a recommended design for protecting real-world data.

## 14.26 ⁹7XOR Operation Using Python

python3 -c "print(''.join(chr(ord(c)^ord('K')) for c in 'HELLO'))"

## 14.27 XOR Encryption and Decryption

python3 - <<'PY'
plaintext = "HELLO"
key = "K"

ciphertext = bytes([ord(c) ^ ord(key) for c in plaintext])
print("Encrypted (hex):", ciphertext.hex())

decrypted = bytes([b ^ ord(key) for b in ciphertext])
print("Decrypted:", decrypted.decode())
PY

## 14.28 View File Contents

cat message.txt

## 14.29 List Files

ls -la

## 14.30 Identify File Type

file encrypted.bin

## 14.31 View Hexadecimal File Contents

xxd encrypted.bin
