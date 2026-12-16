# ThunderCipher Lab 3 — Asymmetric Encryption

**Difficulty:** Easy  
**Author:** p4nth3r  
**Result:** 5/5 flags recovered

This write-up explains the five Lab 3 challenges in beginner-friendly language. It covers the mathematical idea behind each solution and provides Python examples that can be adapted to the values in the challenge files.

> Run these techniques only against challenge files and systems you are authorized to test.

---

## Table of Contents

1. [RSA Fundamentals](#1-rsa-fundamentals)
2. [Small Public Exponent Attack](#2-small-public-exponent-attack)
3. [Fermat Factorization](#3-fermat-factorization)
4. [Common Modulus Attack](#4-common-modulus-attack)
5. [Weak Diffie–Hellman and Baby-Step Giant-Step](#5-weak-diffiehellman-and-baby-step-giant-step)
6. [Important Python Functions](#6-important-python-functions)
7. [Quick Revision](#7-quick-revision)

---

## 1. RSA Fundamentals

**Flag:**

```text
ThunderCipher{rs4_101_ph1_4nd_d}
```

### What the challenge gives us

The challenge provides:

- `p` — first prime number
- `q` — second prime number
- `e` — public exponent
- `c` — encrypted message (ciphertext)

The objective is to calculate the private exponent `d` and decrypt the ciphertext.

### Step 1: Calculate the modulus

RSA uses two prime numbers to create the modulus:

\[
n = p \times q
\]

### Step 2: Calculate Euler's totient

Because `p` and `q` are prime:

\[
\phi(n) = (p-1)(q-1)
\]

### Step 3: Calculate the private exponent

The private exponent is the modular inverse of `e` modulo \(\phi(n)\):

\[
d = e^{-1} \pmod{\phi(n)}
\]

This means:

\[
(e \times d) \bmod \phi(n) = 1
\]

Python can calculate the modular inverse using `pow()`:

```python
d = pow(e, -1, phi)
```

### Step 4: Decrypt the ciphertext

RSA decryption is:

\[
m = c^d \bmod n
\]

Python:

```python
m = pow(c, d, n)
```

Convert the resulting integer into readable bytes:

```python
message = m.to_bytes((m.bit_length() + 7) // 8, "big")
print(message.decode())
```

### Complete Python template

```python
p = ...  # prime 1 from the challenge
q = ...  # prime 2 from the challenge
e = ...  # public exponent
c = ...  # ciphertext

n = p * q
phi = (p - 1) * (q - 1)

d = pow(e, -1, phi)
m = pow(c, d, n)

message = m.to_bytes((m.bit_length() + 7) // 8, "big")
print(message.decode())
```

### What we learned

RSA is not difficult to decrypt when the prime factors `p` and `q` are already known. The security of RSA depends heavily on keeping those prime factors secret.

---

## 2. Small Public Exponent Attack

**Flag:**

```text
ThunderCipher{sm4ll_3_n0_p4dd1ng_n0_pr0bl3m}
```

### What the challenge gives us

The challenge provides an RSA modulus, a small public exponent (`e = 3`), and a ciphertext.

Normally, RSA encryption is:

\[
c = m^e \bmod n
\]

When `e = 3`:

\[
c = m^3 \bmod n
\]

If the original message is small enough that \(m^3 < n\), the modular operation does not wrap the value around the modulus. In that case:

\[
c = m^3
\]

We can recover the message by calculating the ordinary integer cube root of `c`. No private key is needed.

### Python solution

Python's standard library does not provide an integer cube-root function, so we can use a small binary-search implementation:

```python
def integer_cube_root(n):
    low, high = 0, 1

    while high ** 3 <= n:
        high *= 2

    while low + 1 < high:
        mid = (low + high) // 2

        if mid ** 3 <= n:
            low = mid
        else:
            high = mid

    return low


m = integer_cube_root(c)

if m ** 3 == c:
    print("Exact cube root found")
    message = m.to_bytes((m.bit_length() + 7) // 8, "big")
    print(message.decode())
else:
    print("The ciphertext is not an exact integer cube.")
```

Replace `c` with the ciphertext from the challenge file.

### Why did this work?

The RSA message was not protected with secure randomized padding. The small exponent made it possible to recover the plaintext using a simple cube-root calculation.

### What we learned

Raw RSA should not be used to encrypt messages directly. Secure RSA encryption uses a suitable padding scheme, such as RSA-OAEP.

A small exponent alone does not automatically break every RSA ciphertext. The attack works here because the message is small enough and the ciphertext is an exact cube.

---

## 3. Fermat Factorization

**Flag:**

```text
ThunderCipher{f3rm4t_l0v3s_cl0s3_pr1m3s}
```

### What the challenge gives us

The challenge provides:

- RSA modulus `n`
- Public exponent `e`
- Ciphertext `c`

It does not provide the prime factors `p` and `q`.

The weakness is that the two prime factors are very close to each other.

### The mathematical idea

Fermat factorization uses the difference of two squares:

\[
a^2-b^2 = (a-b)(a+b)
\]

Since:

\[
n = p \times q
\]

we try to express `n` as:

\[
n = a^2-b^2
\]

Start with:

\[
a = \lceil\sqrt n\rceil
\]

Then calculate:

\[
b^2 = a^2-n
\]

If `b²` is a perfect square, we have found the factors:

\[
p=a-b
\]

\[
q=a+b
\]

### Python solution

```python
import math

def fermat_factor(n):
    a = math.isqrt(n)

    if a * a < n:
        a += 1

    while True:
        b_squared = a * a - n
        b = math.isqrt(b_squared)

        if b * b == b_squared:
            p = a - b
            q = a + b
            return p, q

        a += 1


p, q = fermat_factor(n)

print("p =", p)
print("q =", q)
print("Check:", p * q == n)
```

Once `p` and `q` are recovered, calculate the private key and decrypt as in Question 1:

```python
phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
m = pow(c, d, n)

message = m.to_bytes((m.bit_length() + 7) // 8, "big")
print(message.decode())
```

### Why did this work?

Fermat factorization is efficient when the two factors are close. If the prime factors are far apart, the search may take much longer.

### What we learned

RSA prime factors must be generated carefully. Choosing two primes that are too close can make the modulus vulnerable to factorization.

---

## 4. Common Modulus Attack

**Flag:**

```text
ThunderCipher{c0mm0n_m0dulus_3xt3nd3d_3ucl1d}
```

### What the challenge gives us

The challenge provides two ciphertexts encrypted using the same RSA modulus `n`, but with different public exponents.

The exponents are:

```text
e1 = 65537
e2 = 257
```

Both ciphertexts represent the same original message.

The weakness is reusing the same RSA modulus with different public exponents.

### The mathematical idea

The Extended Euclidean Algorithm can find integers `a` and `b` such that:

\[
a e_1 + b e_2 = 1
\]

For the exponents in this challenge:

\[
-128(65537)+32641(257)=1
\]

The ciphertexts are:

\[
c_1=m^{e_1}\bmod n
\]

\[
c_2=m^{e_2}\bmod n
\]

Using the Bézout coefficients:

\[
m=c_1^a \times c_2^b \bmod n
\]

Because `a` is negative, we first calculate the modular inverse of `c1`.

### Python solution

```python
from math import gcd

# Values from the challenge
# n = ...
# c1 = ...
# c2 = ...
e1 = 65537
e2 = 257

# Extended Euclidean Algorithm
def extended_gcd(a, b):
    if b == 0:
        return a, 1, 0

    g, x1, y1 = extended_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1

    return g, x, y


g, a, b = extended_gcd(e1, e2)

assert g == 1
assert a * e1 + b * e2 == 1

# Handle negative exponents with modular inverses
if a < 0:
    c1 = pow(c1, -1, n)
    a = -a

if b < 0:
    c2 = pow(c2, -1, n)
    b = -b

m = (pow(c1, a, n) * pow(c2, b, n)) % n

message = m.to_bytes((m.bit_length() + 7) // 8, "big")
print(message.decode())
```

### Important condition

The modular inverse exists only when the relevant ciphertext is relatively prime to `n`. In this challenge, the required inverse is available.

### What we learned

An RSA modulus should not be reused carelessly across different keys. Reusing the same modulus with different public exponents can expose the plaintext when the exponents are relatively prime and the same message was encrypted.

---

## 5. Weak Diffie–Hellman and Baby-Step Giant-Step

**Flag:**

```text
ThunderCipher{d1scr3t3_l0g_1s_e4sy_w1th_sm4ll_p}
```

### What the challenge gives us

The challenge provides Diffie–Hellman public information:

- `p` — prime modulus
- `g` — generator
- `A` — Alice's public value
- `B` — Bob's public value
- AES initialization vector (IV)
- Encrypted message

Alice calculates:

\[
A=g^a\bmod p
\]

Bob calculates:

\[
B=g^b\bmod p
\]

Here, `a` and `b` are their private exponents.

Both calculate the same shared secret:

\[
S=B^a\bmod p
\]

\[
S=A^b\bmod p
\]

The challenge uses a small enough modulus that we can recover a private exponent using a discrete logarithm attack.

### Baby-Step Giant-Step (BSGS)

BSGS is an algorithm for solving the discrete logarithm problem:

\[
g^x \equiv A \pmod p
\]

It is much faster than checking every possible exponent one by one for a suitably sized search range.

### Python solution for discrete logarithm

```python
import math

def baby_step_giant_step(g, h, p):
    m = math.isqrt(p - 1) + 1

    # Baby steps: store g^j mod p
    table = {}
    value = 1

    for j in range(m):
        table[value] = j
        value = (value * g) % p

    # Giant-step multiplier: g^(-m) mod p
    factor = pow(pow(g, m, p), -1, p)
    gamma = h

    for i in range(m + 1):
        if gamma in table:
            return i * m + table[gamma]

        gamma = (gamma * factor) % p

    return None


alice_private = baby_step_giant_step(g, A, p)
bob_private = baby_step_giant_step(g, B, p)

print("Alice private exponent:", alice_private)
print("Bob private exponent:", bob_private)
```

### Challenge's recovered values

| Value | Result |
|---|---:|
| Alice's private exponent | `345290145` |
| Bob's private exponent | `897523515` |
| Shared secret | `1029571160` |

Calculate the shared secret:

```python
shared_secret = pow(B, alice_private, p)

# Verify using Bob's private exponent
assert shared_secret == pow(A, bob_private, p)

print(shared_secret)
```

### Derive the AES key

The challenge derives the AES key by hashing the decimal representation of the shared secret with SHA-256:

```python
import hashlib

key = hashlib.sha256(
    str(shared_secret).encode()
).digest()
```

### Decrypt AES-CBC ciphertext

The following is a template. Set `iv` and `ciphertext` to the byte values supplied by the challenge. Install PyCryptodome if it is not already available:

```bash
python -m pip install pycryptodome
```

```python
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad
import hashlib

shared_secret = 1029571160

key = hashlib.sha256(
    str(shared_secret).encode()
).digest()

iv = bytes.fromhex("REPLACE_WITH_IV_HEX")
ciphertext = bytes.fromhex("REPLACE_WITH_CIPHERTEXT_HEX")

cipher = AES.new(key, AES.MODE_CBC, iv)
plaintext = unpad(cipher.decrypt(ciphertext), AES.block_size)

print(plaintext.decode())
```

### Why did this work?

Diffie–Hellman relies on the difficulty of the discrete logarithm problem. The challenge uses a small modulus, making it practical to recover the private exponents with BSGS.

### What we learned

Use appropriately large, securely generated Diffie–Hellman parameters. A small prime modulus makes the discrete logarithm problem much easier than it should be.

---

## 6. Important Python Functions

| Function | Purpose |
|---|---|
| `pow(a, b, n)` | Calculates \(a^b \bmod n\) efficiently |
| `pow(e, -1, phi)` | Calculates a modular inverse |
| `math.isqrt(n)` | Calculates the integer square root |
| `int.to_bytes()` | Converts an integer into bytes |
| `hashlib.sha256()` | Calculates a SHA-256 hash |
| `bytes.fromhex()` | Converts hexadecimal text into bytes |
| `gcd(a, b)` | Calculates the greatest common divisor |

### Useful Kali NetHunter / Termux commands

Check Python:

```bash
python --version
```

Install the AES library:

```bash
python -m pip install pycryptodome
```

If pip installation is restricted in your Kali environment, use a virtual environment or your distribution's supported package manager.

Extract the challenge archive:

```bash
unzip Lab3-Asymmetric-Encryption.zip -d lab3
cd lab3
find . -maxdepth 3 -type f
```

Run a Python solution:

```bash
python solution.py
```

---

## 7. Quick Revision

| Question | Technique | Weakness |
|---|---|---|
| 1 | RSA key calculation | Prime factors were provided |
| 2 | Integer cube root | Small exponent and no padding |
| 3 | Fermat factorization | Prime factors were too close |
| 4 | Common modulus attack | Same modulus used with different exponents |
| 5 | Baby-Step Giant-Step | Small Diffie–Hellman modulus |

### Important formulas

**RSA modulus**

\[
n=pq
\]

**Euler's totient**

\[
\phi(n)=(p-1)(q-1)
\]

**RSA private exponent**

\[
ed\equiv1\pmod{\phi(n)}
\]

**RSA decryption**

\[
m=c^d\bmod n
\]

**Fermat factorization**

\[
n=a^2-b^2=(a-b)(a+b)
\]

**Common modulus attack**

\[
ae_1+be_2=1
\]

\[
m=c_1^a c_2^b\bmod n
\]

**Diffie–Hellman shared secret**

\[
S=B^a\bmod p=A^b\bmod p
\]

---

## Final Takeaway

Lab 3 demonstrates that cryptographic algorithms can fail when they are implemented with weak parameters or unsafe practices.

The five challenges covered:

1. Calculating an RSA private key when the prime factors are known.
2. Recovering an RSA message using an integer cube root.
3. Factoring an RSA modulus when its prime factors are too close.
4. Recovering a message from two ciphertexts that reuse the same RSA modulus.
5. Recovering a Diffie–Hellman shared secret using a discrete logarithm attack.

**Completed: 5/5 flags.**
