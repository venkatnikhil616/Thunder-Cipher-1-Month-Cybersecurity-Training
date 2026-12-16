# ThunderCipher -- Day 3: Asymmetric Encryption and RSA

## Session overview

This document follows the Day 3 video transcript. The session begins
with a short revision of Day 2's symmetric-encryption labs, then
introduces asymmetric cryptography and the RSA algorithm. The instructor
also demonstrates how Python can be used to perform RSA calculations.

> **Scope note:** The transcript ends by previewing password hashing and
> password security as the next session's topics. Those topics are not
> included as Day 3 lesson material here.

------------------------------------------------------------------------

# Part 1 -- Revision of Day 2

## 1. CyberChef overview

CyberChef is a browser-based tool used to inspect, transform, encode,
decode, encrypt, and decrypt data. It provides operations that can be
arranged into a recipe.

The instructor's general approach when given an unfamiliar hexadecimal
input was:

1.  Inspect the input and identify its likely format.
2.  If it looks like hexadecimal, try **From Hex** first.
3.  Examine the output and look for clues.
4.  Use the challenge wording and known patterns to choose the next
    operation.
5.  Avoid guessing randomly; use evidence from the challenge.

### Recognizing hexadecimal

Hexadecimal uses these characters:

-   Digits: `0` to `9`
-   Letters: `a` to `f` (uppercase letters may also appear)

A long string containing only these characters may be hexadecimal data.
This is a clue, not proof: always inspect the challenge context too.

## 2. Day 2 -- Question 3: Recovering a repeating XOR key

The instructor demonstrated a known-plaintext approach using the common
flag prefix:

``` text
ThunderCipher
```

The basic XOR relationship is:

``` text
Ciphertext = Plaintext XOR Key
Key        = Ciphertext XOR Plaintext
Plaintext  = Ciphertext XOR Key
```

### CyberChef workflow shown in the session

1.  Copy the hexadecimal input into CyberChef.
2.  Apply **From Hex** to convert the hex representation into bytes.
3.  Add the XOR operation.
4.  Use the known flag text `ThunderCipher` as a clue for the key.
5.  Set the key input format to **UTF-8**, because the key is being
    entered as ordinary text rather than hexadecimal bytes.
6.  Inspect the output for readable text and repeated patterns.
7.  Use the recovered clue/key to decrypt the complete ciphertext and
    identify the flag.

The instructor identified this as a repeating XOR exercise and explained
that the known flag prefix helps recover the key.

### Important idea

A predictable plaintext prefix can help reveal information about an XOR
key. Reusing a short repeating key is insecure.

## 3. Day 2 -- Question 2: Detecting AES-ECB patterns

The challenge contained many lines of hexadecimal ciphertext. The goal
was to find the line encrypted using AES in ECB mode.

### Why ECB leaks patterns

AES operates on blocks of 16 bytes. In ECB mode, each plaintext block is
encrypted independently using the same key.

Therefore:

``` text
Same plaintext block + same key = same ciphertext block
```

If a plaintext contains repeated blocks, its ECB ciphertext can contain
repeated ciphertext blocks. This visible repetition can reveal patterns
about the original data.

### CyberChef/manual workflow from the session

1.  Upload or load the ciphertext text file in CyberChef.
2.  Separate the input into individual lines using the split/fork-style
    operation demonstrated by the instructor.
3.  Divide each line into blocks of 32 hexadecimal characters.
    -   32 hex characters represent 16 bytes.
4.  Use a duplicate-string detection operation/tool to identify repeated
    blocks.
5.  Match the repeated block to its original line in the input file.
6.  The demonstrated result was **line 23**.

### Python approach explained by the instructor

The instructor also showed that Python can automate the process:

1.  Open the ciphertext file.
2.  Read it line by line.
3.  Divide each line into 16-byte blocks.
4.  Check whether any block repeats within a line.
5.  Print the line number containing repeated blocks.

This is faster and less error-prone than manually inspecting dozens of
long lines.

### Main lesson

Remember:

``` text
AES-ECB = repeated plaintext blocks can produce repeated ciphertext blocks
```

ECB is not recommended for protecting structured data because it does
not conceal repeated patterns.

## 4. Why Python scripting matters in cybersecurity

The instructor emphasized Python scripting for security testing and
penetration testing, including web, API, and mobile application testing.

Python is useful because it can automate repetitive tasks such as:

-   Reading files and processing their contents.
-   Splitting data into blocks.
-   Detecting repeated patterns.
-   Performing encryption/decryption calculations.
-   Testing many candidate values in a controlled lab.
-   Printing useful results automatically.

The important skill is understanding the problem well enough to describe
the steps a script must perform. The script then saves time and reduces
manual effort.

## 5. Reconnaissance

The instructor repeatedly highlighted reconnaissance as an important
part of security testing.

Reconnaissance means gathering information about the target or the
supplied evidence before attempting to solve or test anything.

For a cryptography challenge, useful initial checks include:

-   Read the challenge description carefully.
-   Identify the supplied files and their formats.
-   Look for hints such as `hex`, `key`, `ciphertext`, `RSA`, or `ECB`.
-   Identify what values are known and what values must be recovered.
-   Choose tools based on the evidence.

------------------------------------------------------------------------

# Part 2 -- Asymmetric Cryptography

## 6. What is asymmetric cryptography?

Asymmetric cryptography is a cryptographic method that uses a pair of
mathematically related keys:

1.  **Public key** -- can be shared with other people.
2.  **Private key** -- must be kept secret by its owner.

The session introduces asymmetric cryptography as a way to address the
key-distribution problem found in symmetric encryption.

## 7. Symmetric vs. asymmetric encryption

### Symmetric encryption

-   Uses one shared secret key.
-   The sender and receiver both need access to the same key.
-   The same key is used to encrypt and decrypt.
-   The key must be shared securely.
-   If an attacker obtains the shared key, protected messages may be
    exposed.

### Asymmetric encryption

-   Uses a public/private key pair.
-   The public key can be shared openly.
-   The private key remains secret.
-   For confidentiality, a sender encrypts data with the recipient's
    public key.
-   The recipient decrypts it using the matching private key.

  -----------------------------------------------------------------------
  Feature                 Symmetric encryption    Asymmetric encryption
  ----------------------- ----------------------- -----------------------
  Keys                    One shared secret key   Public and private key
                                                  pair

  Encryption/decryption   Same shared key         Different, related keys

  Key sharing             Shared key must be      Public key can be
                          protected               distributed

  Main issue addressed    Efficient data          Key distribution
                          encryption              
  -----------------------------------------------------------------------

## 8. The key-distribution problem

In symmetric encryption, Alice and Bob must both possess the same secret
key.

For example:

1.  Alice wants to send Bob a confidential message.
2.  Alice encrypts the message using a secret key.
3.  Bob needs the same key to decrypt it.
4.  Alice must get the key to Bob securely.
5.  If someone steals the key while it is being shared or stored, the
    communication may be compromised.

This difficulty is called the **key-distribution problem**.

Asymmetric cryptography helps address this problem by allowing the
public key to be shared openly while the private key remains secret.

## 9. How public-key encryption works

Imagine Alice wants to receive a confidential message from Bob.

1.  Alice generates a public key and a private key.
2.  Alice shares her public key with Bob.
3.  Bob uses Alice's public key to encrypt the message.
4.  Bob sends the encrypted message to Alice.
5.  Alice uses her private key to decrypt it.

Remember the basic confidentiality use case:

``` text
Public key  -> Encryption
Private key -> Decryption
```

The public key is not a secret. The private key must be protected and
must not be shared.

**Important clarification:** This public-key/private-key direction
describes RSA encryption for confidentiality. Digital signatures use the
key pair for a different purpose and are a separate RSA use case.

------------------------------------------------------------------------

# Part 3 -- RSA Algorithm

## 10. What is RSA?

RSA is a public-key cryptographic algorithm. The name RSA comes from the
surnames of its creators: Rivest, Shamir, and Adleman.

In the session, RSA is introduced as the mathematical mechanism used to
generate a public/private key pair.

RSA key generation uses two prime numbers and several mathematical
calculations.

## 11. Important RSA variables

  -----------------------------------------------------------------------
  Symbol                              Meaning
  ----------------------------------- -----------------------------------
  `p`                                 First prime number

  `q`                                 Second prime number

  `n`                                 Product of `p` and `q`

  `φ(n)`                              Euler's totient of `n`; for RSA
                                      with distinct primes,
                                      `(p - 1)(q - 1)`

  `e`                                 Public exponent

  `d`                                 Private exponent

  `M`                                 Original message represented as a
                                      number

  `C`                                 Ciphertext represented as a number
  -----------------------------------------------------------------------

The transcript sometimes refers to the totient value as "phi" or sounds
like "five." The correct mathematical symbol is **φ (phi)**.

## 12. Step 1 -- Choose two prime numbers

RSA starts with two distinct prime numbers:

``` text
p = first prime
q = second prime
```

A prime number is an integer greater than 1 whose only positive divisors
are 1 and itself.

The instructor's small example uses:

``` text
p = 5
q = 11
```

Real RSA uses extremely large prime numbers. The values above are only
for learning the calculations.

## 13. Step 2 -- Calculate n

Multiply the two prime numbers:

``` text
n = p × q
```

Using the example:

``` text
p = 5
q = 11

n = 5 × 11
n = 55
```

The value `n` is called the RSA modulus. It is used in both the public
and private keys.

## 14. Step 3 -- Calculate Euler's totient φ(n)

For two distinct prime numbers:

``` text
φ(n) = (p - 1) × (q - 1)
```

Using the example:

``` text
p = 5
q = 11

φ(n) = (5 - 1) × (11 - 1)
φ(n) = 4 × 10
φ(n) = 40
```

The totient value is important because it is used to calculate the
private exponent.

## 15. Step 4 -- Choose the public exponent e

The public exponent `e` is selected so that:

``` text
1 < e < φ(n)
gcd(e, φ(n)) = 1
```

The second condition means that `e` and `φ(n)` must be coprime: their
greatest common divisor must be 1.

For the small example:

``` text
φ(n) = 40
e = 3
```

This is valid because:

``` text
gcd(3, 40) = 1
```

The public key is:

``` text
(e, n)
```

## 16. Step 5 -- Calculate the private exponent d

The private exponent `d` is the modular multiplicative inverse of `e`
modulo `φ(n)`.

The correct condition is:

``` text
(e × d) mod φ(n) = 1
```

Using the example:

``` text
e = 3
φ(n) = 40
```

We need a value of `d` such that:

``` text
(3 × d) mod 40 = 1
```

One valid value is:

``` text
d = 27
```

Check:

``` text
3 × 27 = 81
81 mod 40 = 1
```

Therefore:

``` text
d = 27
```

The private key is:

``` text
(d, n)
```

### Important correction to the spoken formula

At one point, the transcript describes the relationship using
`e × d mod n`. For standard RSA key generation, the modulus in this
relationship is **φ(n)** (or, in some formulations, Carmichael's
function λ(n)), not `n`.

Use this correct formula in the lab:

``` text
(e × d) mod φ(n) = 1
```

------------------------------------------------------------------------

# Part 4 -- RSA Encryption and Decryption

## 17. RSA encryption formula

To encrypt a message represented as an integer `M`, use:

``` text
C = M^e mod n
```

Where:

-   `M` is the original message as an integer.
-   `e` is the public exponent.
-   `n` is the modulus.
-   `C` is the resulting ciphertext integer.

The sender uses the recipient's public key `(e, n)`.

## 18. RSA decryption formula

To decrypt the ciphertext, use:

``` text
M = C^d mod n
```

Where:

-   `C` is the ciphertext integer.
-   `d` is the private exponent.
-   `n` is the modulus.
-   `M` is the recovered original message integer.

The recipient uses the private key `(d, n)`.

### Formula summary

``` text
Key generation:
n      = p × q
φ(n)   = (p - 1) × (q - 1)
(e × d) mod φ(n) = 1

Public key:
(e, n)

Private key:
(d, n)

Encryption:
C = M^e mod n

Decryption:
M = C^d mod n
```

## 19. What does modulo mean?

Modulo returns the remainder after division.

Examples:

``` text
17 mod 5 = 2
20 mod 6 = 2
81 mod 40 = 1
```

In RSA, modular arithmetic keeps the result within the range defined by
the modulus.

## 20. Python's `pow()` function for modular arithmetic

The instructor demonstrates using Python instead of trying to calculate
large powers manually.

Python supports modular exponentiation with:

``` python
pow(base, exponent, modulus)
```

This calculates:

``` text
(base^exponent) mod modulus
```

It is efficient for large RSA calculations and avoids creating an
enormous intermediate power.

Example:

``` python
print((3 * 27) % 40)
```

Output:

``` text
1
```

This verifies that `d = 27` is the modular inverse of `e = 3` modulo
`40`.

Python can also calculate the modular inverse directly:

``` python
d = pow(3, -1, 40)
print(d)
```

Output:

``` text
27
```

------------------------------------------------------------------------

# Part 5 -- Python RSA Lab Walkthrough

## 21. Lab 3 -- Asymmetric Encryption

The instructor introduced Lab 3 as an RSA/asymmetric-encryption lab. The
challenges require applying the formulas rather than relying only on a
CyberChef recipe.

The session specifically discusses the first two questions.

## 22. Question 1 -- Given p, q, e and C

### What the question provides

-   `p` -- first prime number.
-   `q` -- second prime number.
-   `e` -- public exponent.
-   `C` -- ciphertext.

### What the question asks

Recover the private exponent `d`, then decrypt `C` to obtain the
original message and flag.

### Steps to solve

1.  Read the provided values carefully.
2.  Calculate `n = p × q`.
3.  Calculate `φ(n) = (p - 1) × (q - 1)`.
4.  Find `d`, the modular inverse of `e` modulo `φ(n)`.
5.  Decrypt the ciphertext using `M = C^d mod n`.
6.  Interpret the recovered integer/message as required by the
    challenge.
7.  Check the result for the expected flag format.

### Python template

Replace the example values with the values supplied in the challenge:

``` python
p = 5
q = 11
e = 3
c = 12  # Replace with the challenge ciphertext

n = p * q
phi = (p - 1) * (q - 1)

# d is the modular inverse of e modulo phi
d = pow(e, -1, phi)

# RSA decryption
m = pow(c, d, n)

print("n =", n)
print("phi(n) =", phi)
print("d =", d)
print("Decrypted message =", m)
```

Python's three-argument `pow()` performs modular exponentiation. The
form `pow(e, -1, phi)` calculates the modular inverse when one exists.

## 23. Question 2 -- Given n, e and C, without d

### What the question provides

-   `n` -- the RSA modulus.
-   `e` -- the public exponent.
-   `C` -- the ciphertext.

The private exponent `d` is not provided.

### What the question asks

Decrypt the ciphertext without being given the private exponent.

### Mathematical idea

For the small, deliberately weak lab values, the intended approach is to
factor `n` into its prime factors:

``` text
n = p × q
```

Once `p` and `q` are recovered:

``` text
φ(n) = (p - 1) × (q - 1)
```

Then calculate:

``` text
d = e^(-1) mod φ(n)
```

Finally decrypt:

``` text
M = C^d mod n
```

### Steps to solve

1.  Read `n`, `e`, and `C`.
2.  Factor `n` to recover `p` and `q`.
3.  Calculate `φ(n)`.
4.  Calculate the modular inverse `d`.
5.  Use modular exponentiation to decrypt `C`.
6.  Convert the recovered message into the required format and inspect
    the flag.

### Python template for small lab numbers

``` python
n = 55
e = 3
c = 12  # Replace with the challenge ciphertext

# Find prime factors of n (simple method for small lab values)
p = None
q = None

for candidate in range(2, int(n ** 0.5) + 1):
    if n % candidate == 0:
        p = candidate
        q = n // candidate
        break

if p is None:
    raise ValueError("Could not factor n using this simple method")

phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
m = pow(c, d, n)

print("p =", p)
print("q =", q)
print("phi(n) =", phi)
print("d =", d)
print("Decrypted message =", m)
```

**Note:** Trial division is suitable only for small classroom examples.
It is not a practical way to factor properly generated RSA moduli.

## 24. Python concepts used in the lab

  -----------------------------------------------------------------------
  Python feature                      Purpose
  ----------------------------------- -----------------------------------
  `*`                                 Multiplication

  `-`                                 Subtraction

  `%`                                 Modulo/remainder

  `pow(a, b, n)`                      Calculates `a^b mod n`

  `pow(e, -1, phi)`                   Calculates the modular inverse of
                                      `e` modulo `phi`

  `range()`                           Generates candidate factor values

  `if`                                Checks whether a candidate divides
                                      `n`

  `print()`                           Displays calculated values
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part 6 -- Important Security Lessons

## 25. Why prime numbers are used

RSA uses the product of two large prime numbers.

Multiplying two primes to obtain `n` is straightforward. Recovering the
original prime factors from a properly generated, sufficiently large `n`
is computationally difficult with currently known classical methods.

The security of RSA depends on using appropriately large keys and
correct implementation practices. Small classroom numbers such as `5`
and `11` are intentionally easy to factor and are not secure.

## 26. Why a small RSA modulus is weak

If `n` is small, an attacker may be able to factor it and recover `p`
and `q`.

Once those factors are known, the attacker can calculate `φ(n)` and
derive `d` from `e`.

That is why the second lab question asks the learner to decrypt a
message even though `d` is not directly provided.

## 27. Reconnaissance before solving RSA challenges

Before writing code, identify which values the challenge gives you.

  -----------------------------------------------------------------------
  Values provided                     Likely next step
  ----------------------------------- -----------------------------------
  `p`, `q`, `e`, `C`                  Calculate `n`, `φ(n)`, then `d`,
                                      then decrypt

  `n`, `e`, `C`                       Factor `n`, calculate `φ(n)`,
                                      recover `d`, then decrypt

  `n`, `e`, `d`, `C`                  Decrypt directly using modular
                                      exponentiation

  `p`, `q`, `n`                       Calculate `φ(n)` and inspect what
                                      other values are required
  -----------------------------------------------------------------------

Always read the challenge description more than once. Keywords such as
**prime**, **public exponent**, **private exponent**, **modulus**, and
**ciphertext** are clues.

------------------------------------------------------------------------

# Part 7 -- Quick Revision

## 28. Important terms

-   **Cryptography:** Techniques for protecting information using
    mathematical methods.
-   **Plaintext:** Original readable message before encryption.
-   **Ciphertext:** Encrypted message.
-   **Symmetric encryption:** Encryption that uses one shared secret
    key.
-   **Asymmetric cryptography:** Cryptography that uses a public/private
    key pair.
-   **Public key:** Key that can be shared; used for RSA encryption in
    the confidentiality example.
-   **Private key:** Secret key; used for RSA decryption in the
    confidentiality example.
-   **Key-distribution problem:** Difficulty of securely sharing a
    symmetric secret key.
-   **RSA:** Public-key cryptographic algorithm based on modular
    arithmetic and the difficulty of factoring large integers.
-   **Prime number:** Integer greater than 1 divisible only by 1 and
    itself.
-   **Modulus (`n`):** Product of RSA's two prime factors.
-   **Euler's totient (`φ(n)`):** For RSA with distinct primes,
    `(p - 1)(q - 1)`.
-   **Public exponent (`e`):** Public part of the RSA key.
-   **Private exponent (`d`):** Private part of the RSA key.
-   **Modulo:** Remainder operation.
-   **Ciphertext (`C`):** RSA-encrypted integer.
-   **Message (`M`):** Original integer represented by the message.
-   **Reconnaissance:** Gathering and examining information before
    testing or solving.

## 29. Formula revision sheet

``` text
n = p × q

φ(n) = (p - 1) × (q - 1)

gcd(e, φ(n)) = 1

(e × d) mod φ(n) = 1

Public key  = (e, n)
Private key = (d, n)

Encryption:
C = M^e mod n

Decryption:
M = C^d mod n
```

## 30. Revision questions

1.  What is symmetric encryption?
2.  What is asymmetric cryptography?
3.  What problem does asymmetric cryptography help solve?
4.  What are the two keys used in RSA?
5.  Which key is shared openly?
6.  Which key must remain secret?
7.  What is the key-distribution problem?
8.  What does RSA stand for?
9.  Why does RSA use prime numbers?
10. What do `p` and `q` represent?
11. How is `n` calculated?
12. How is `φ(n)` calculated when `p` and `q` are distinct primes?
13. What is the role of the public exponent `e`?
14. What is the role of the private exponent `d`?
15. What condition must `e` and `φ(n)` satisfy?
16. What does modulo mean?
17. What is the RSA encryption formula?
18. What is the RSA decryption formula?
19. How can Python's `pow()` help with RSA?
20. If a challenge provides `n`, `e`, and `C`, what information might
    you need to recover first?

## 31. Short answers

1.  **Symmetric encryption:** A method that uses the same shared secret
    key to encrypt and decrypt.
2.  **Asymmetric cryptography:** A method that uses a mathematically
    related public and private key pair.
3.  **Problem addressed:** It helps with secure key distribution by
    allowing public keys to be shared openly.
4.  **RSA keys:** Public key and private key.
5.  **Shared key:** Public key.
6.  **Secret key:** Private key.
7.  **Key-distribution problem:** The challenge of securely getting a
    shared secret key to all communicating parties.
8.  **RSA:** Rivest, Shamir, and Adleman.
9.  **Prime numbers:** Their product is easy to calculate, while
    factoring a sufficiently large product is computationally difficult.
10. **p and q:** The two distinct prime numbers used to create the RSA
    modulus.
11. **n:** `p × q`.
12. **φ(n):** `(p - 1) × (q - 1)`.
13. **e:** Public exponent used in encryption.
14. **d:** Private exponent used in decryption.
15. **Condition:** `gcd(e, φ(n)) = 1`.
16. **Modulo:** The remainder after division.
17. **Encryption:** `C = M^e mod n`.
18. **Decryption:** `M = C^d mod n`.
19. **Python pow:** It performs modular exponentiation efficiently;
    `pow(e, -1, phi)` can calculate the modular inverse.
20. **Given n, e, C:** For a small vulnerable lab modulus, factor `n` to
    recover `p` and `q`, then calculate `φ(n)` and `d`.

------------------------------------------------------------------------

# Conclusion

Day 3 moves from symmetric encryption to asymmetric cryptography. The
key idea is that RSA uses a public/private key pair instead of one
shared secret key. Its key generation and encryption/decryption steps
depend on prime numbers, Euler's totient, modular inverses, and modular
exponentiation.

The practical lesson is to identify the values supplied by a challenge,
calculate only what is missing, and use Python to perform the arithmetic
accurately.

**The next step:** Apply these concepts to the Day 3 Asymmetric
Encryption lab and verify each recovered flag against the challenge
platform.
