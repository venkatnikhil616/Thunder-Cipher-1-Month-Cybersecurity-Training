# ThunderCipher --- Day 6 Lab Write-up

## Questions 1, 2 and 3 --- Solved Challenges

**Session:** Day 6 --- Cryptographic Attacks\
**Status:** Q1, Q2 and Q3 solved\
**Scope:** This document covers only the three challenges successfully
solved. Q4 and Q5 are excluded because their official flags have not yet
been recovered.

## Challenge Summary

  Question   Technique                 Status
  ---------- ------------------------- --------
  Q1         RSA Broadcast Attack      Solved
  Q2         Wiener's Attack           Solved
  Q3         Predictable Random Seed   Solved

------------------------------------------------------------------------

# Q1 --- RSA Broadcast Attack

## Flag

``` text
ThunderCipher{h4st4d_br04dc4st_cr7_m4g1c}
```

## Concept

The RSA Broadcast Attack can occur when the same plaintext is encrypted
for multiple recipients using textbook RSA, a small public exponent, and
no secure randomized padding.

RSA encryption is represented as:

\[ c = m\^e `\bmod `{=tex}n \]

Where `m` is the plaintext as an integer, `e` is the public exponent,
`n` is the RSA modulus, and `c` is the ciphertext.

A classic example uses public exponent `e = 3`.

## Why it works

If the same message is encrypted for three recipients using different
pairwise-coprime RSA moduli, the attacker may obtain:

\[ c_1 = m\^3 `\bmod `{=tex}n_1, `\quad`{=tex} c_2 = m\^3
`\bmod `{=tex}n_2, `\quad`{=tex} c_3 = m\^3 `\bmod `{=tex}n_3 \]

When the mathematical conditions hold, the Chinese Remainder Theorem
(CRT) combines the congruences to recover the integer value `m³`. Taking
its integer cube root reveals the original message.

## General solving approach

1.  Inspect the supplied RSA public values and ciphertexts.
2.  Check whether the same message was encrypted with a small public
    exponent.
3.  Confirm that the moduli satisfy the required coprimality conditions.
4.  Use the Chinese Remainder Theorem to reconstruct the combined value.
5.  Calculate the appropriate integer root to recover the message.
6.  Inspect the recovered plaintext for the challenge flag.

## Security lesson

Do not use textbook RSA directly for encryption. Use secure randomized
padding such as RSA-OAEP and trusted cryptographic libraries.

------------------------------------------------------------------------

# Q2 --- Wiener's Attack

## Flag

``` text
ThunderCipher{w13n3r_s4ys_d_t00_sm4ll}
```

## Concept

Wiener's Attack is a mathematical attack against certain weak RSA keys.
It can recover the private exponent when that exponent is unusually
small and the key satisfies specific mathematical conditions.

RSA public and private exponents are related by:

\[ ed `\equiv 1`{=tex} `\pmod{\phi(n)}`{=tex} \]

Where `e` is the public exponent, `d` is the private exponent, and
`φ(n)` is Euler's totient function of the RSA modulus.

## Why it works

When the private exponent `d` is too small, the fraction `e/n` can be
closely approximated by a fraction involving the private exponent.

Wiener's method uses the continued-fraction expansion of `e/n` to find
candidate fractions. Under the attack's assumptions, one candidate
reveals the private exponent.

## General solving approach

1.  Inspect the RSA public key values, especially `e` and `n`.
2.  Calculate the continued-fraction expansion of `e/n`.
3.  Generate its convergents.
4.  Test candidate numerator and denominator values against the RSA
    relationships.
5.  Identify a valid private exponent candidate.
6.  Use the recovered private key information to decrypt the challenge
    ciphertext.
7.  Read the flag from the recovered plaintext.

## Security lesson

RSA private exponents must be generated with secure parameters. Use
established cryptographic libraries and avoid weak or improperly
generated RSA keys.

------------------------------------------------------------------------

# Q3 --- Predictable Random Seed

## Flag

``` text
ThunderCipher{t1m3_1s_n0t_4_s33d}
```

## Concept

Cryptographic systems need unpredictable values for keys, initialization
vectors, nonces, and session secrets.

A normal pseudorandom number generator is not automatically suitable for
cryptography. If its seed is predictable, its generated sequence may
also be reproducible.

## Why it works

The challenge used Python's ordinary `random` generator with a seed
derived from the current time.

If the attacker knows the approximate time when the values were
generated, the possible seed range may be small enough to test.

By trying candidate timestamps and reproducing the pseudorandom
sequence, the attacker can identify the sequence that matches the
challenge data.

## General solving approach

1.  Inspect the challenge source or supporting files to understand how
    randomness is generated.
2.  Identify the seed source.
3.  Examine available timestamps or time-window clues.
4.  Generate candidate seeds within the likely time range.
5.  Reproduce the pseudorandom sequence for each candidate.
6.  Compare generated values with the challenge's encrypted data or
    other known values.
7.  Use the matching sequence to recover the required secret and flag.

## Security lesson

Do not use timestamps or Python's ordinary `random` module to generate
cryptographic secrets. Use a cryptographically secure random-number
generator, such as Python's `secrets` module or an appropriate
operating-system cryptographic source.

------------------------------------------------------------------------

# Final Results

  ---------------------------------------------------------------------------------------------
  Question                Technique               Recovered flag
  ----------------------- ----------------------- ---------------------------------------------
  Q1                      RSA Broadcast Attack    `ThunderCipher{h4st4d_br04dc4st_cr7_m4g1c}`

  Q2                      Wiener's Attack         `ThunderCipher{w13n3r_s4ys_d_t00_sm4ll}`

  Q3                      Predictable Random Seed `ThunderCipher{t1m3_1s_n0t_4_s33d}`
  ---------------------------------------------------------------------------------------------

## Lab Status

-   Q1: Solved.
-   Q2: Solved.
-   Q3: Solved.
-   Q4: Official flag not yet recovered.
-   Q5: Official flag not yet recovered.

This write-up records only the three flags successfully recovered during
the Day 6 lab work. The explanations describe the attack principles and
general solving workflow; they do not claim commands, outputs, or
intermediate values that were not recorded.
