# ThunderCipher -- Day 2: Symmetric Encryption

## Practical Lab Write-up

This write-up explains how the five challenges in
`Lab2-Symmetric-Encryption.zip` were solved. The explanations are
written in simple English and focus on the evidence and cryptographic
ideas used.

------------------------------------------------------------------------

## Challenge 1 -- Single-Byte XOR

### What we found

The challenge used XOR encryption with a single-byte key. XOR is a
bitwise operation. When the same key is applied to the encrypted bytes
again, the original plaintext is recovered:

`Ciphertext XOR Key = Plaintext`

### How it was solved

1.  Inspected the provided ciphertext and identified it as hexadecimal
    data.
2.  Converted the hexadecimal text into bytes.
3.  Tested the single-byte XOR key against the ciphertext.
4.  Checked the output for readable text and the expected ThunderCipher
    flag format.
5.  The valid key was `CD` (hexadecimal).

### Result

**Flag:**

``` text
ThunderCipher{s1ngl3_byt3_x0r_1s_w34k}
```

**Key:** `CD` (hex)

### What this teaches

A single-byte XOR key has a very small key space. It is not suitable for
protecting sensitive information because it can be recovered by testing
possible byte values and checking for meaningful plaintext.

------------------------------------------------------------------------

## Challenge 2 -- Detecting AES-ECB

### What we found

The challenge provided encrypted data arranged in lines. The task was to
identify the line that showed the use of AES in ECB mode.

AES has a block size of 16 bytes. In ECB mode, identical plaintext
blocks encrypted with the same key produce identical ciphertext blocks.
Repeated ciphertext blocks can therefore reveal patterns.

### How it was solved

1.  Inspected the encrypted lines.
2.  Split the ciphertext into 16-byte (32-hex-character) blocks.
3.  Compared blocks within each line.
4.  Looked for a line containing repeated ciphertext blocks.
5.  The repeated-block pattern was found on **line 23**.

### Result

**Flag:**

``` text
ThunderCipher{3cb_l34ks_p4tt3rns_l1n3_23}
```

**Evidence:** Repeated AES ciphertext blocks on line `23`.

### What this teaches

ECB does not hide repeated patterns in the plaintext. This is why ECB is
generally unsuitable for encrypting structured or patterned data. Secure
modes such as AES-GCM are preferred for application data because they
provide confidentiality and integrity.

------------------------------------------------------------------------

## Challenge 3 -- Known-Plaintext XOR

### What we found

The challenge provided XOR-encrypted data and a known plaintext prefix.
The expected flag format gave us a useful clue about the beginning of
the original message.

For XOR encryption:

`Ciphertext = Plaintext XOR Key`

Rearranging it gives:

`Key = Ciphertext XOR Plaintext`

### How it was solved

1.  Converted the ciphertext from hexadecimal into bytes.
2.  Used the known plaintext prefix to recover the corresponding key
    bytes.
3.  Examined the recovered bytes and identified the repeating key.
4.  Used the recovered key to decrypt the complete ciphertext.
5.  Checked that the result was readable and contained the expected
    flag.

### Result

**Flag:**

``` text
ThunderCipher{kn0wn_pl41nt3xt_br34ks_x0r}
```

**Recovered repeating key:** `Kr4k3n!`

### What this teaches

A known-plaintext attack can expose an XOR key when the encryption
reuses a predictable or repeating key. Reusing a short XOR key is
unsafe.

------------------------------------------------------------------------

## Challenge 4 -- Four-Digit PIN

### What we found

The challenge used a four-digit numeric PIN as the key. A four-digit
value has only 10,000 possible combinations, from `0000` to `9999`.

### How it was solved

1.  Inspected the encrypted data and the challenge hint.
2.  Identified that the key was a four-digit PIN.
3.  Tested candidate PINs against the supplied challenge data using the
    indicated decryption method.
4.  Recognized the correct result by checking for readable plaintext and
    the expected flag format.
5.  The correct PIN was `6219`.

### Result

**Flag:**

``` text
ThunderCipher{4_d1g1t_p1n_1s_n0t_4_k3y}
```

**PIN:** `6219`

### What this teaches

A four-digit PIN is not a strong cryptographic key. There are only
10,000 possible values, so it is vulnerable to exhaustive guessing when
there is no effective rate limit or additional protection.

------------------------------------------------------------------------

## Challenge 5 -- Reused XOR Keystream

### What we found

The challenge involved multiple encrypted messages that reused the same
XOR keystream. A keystream is a sequence of bytes combined with
plaintext using XOR.

If two messages use the same keystream:

`C1 = P1 XOR K`

`C2 = P2 XOR K`

XORing the ciphertexts cancels the shared key:

`C1 XOR C2 = P1 XOR P2`

This can reveal relationships between the original plaintexts.

### How it was solved

1.  Inspected the supplied encrypted messages.
2.  Identified that the same keystream had been reused.
3.  Compared the ciphertexts using the XOR property.
4.  Used the resulting relationships and the challenge's expected
    message structure to recover the intended plaintext.
5.  Verified the recovered flag.

### Result

**Flag:**

``` text
ThunderCipher{n0nc3_r3us3_k1lls_ctr_m0d3}
```

### What this teaches

CTR mode requires a unique nonce/counter combination for each encryption
under the same key. Reusing a keystream can expose relationships between
plaintexts and seriously weaken confidentiality.

------------------------------------------------------------------------

## Final Answers

``` text
1. ThunderCipher{s1ngl3_byt3_x0r_1s_w34k}
2. ThunderCipher{3cb_l34ks_p4tt3rns_l1n3_23}
3. ThunderCipher{kn0wn_pl41nt3xt_br34ks_x0r}
4. ThunderCipher{4_d1g1t_p1n_1s_n0t_4_k3y}
5. ThunderCipher{n0nc3_r3us3_k1lls_ctr_m0d3}
```

------------------------------------------------------------------------

## Key Concepts Learned

-   **XOR:** A reversible bitwise operation often used in simple
    encryption examples.
-   **Single-byte XOR:** Weak because the key space is very small.
-   **AES:** A symmetric block cipher that processes 16-byte blocks.
-   **ECB mode:** Reveals repeated patterns because identical plaintext
    blocks produce identical ciphertext blocks.
-   **Known-plaintext attack:** Uses a known portion of the original
    message to recover information about the key.
-   **Weak PINs:** Short numeric secrets have a small search space.
-   **Keystream reuse:** Reusing the same keystream for multiple
    messages can expose plaintext relationships.
-   **Nonce:** A value that must be unique where required by the
    encryption mode, such as AES-CTR.

## Conclusion

The five challenges demonstrated why key length, secure modes of
operation, and correct nonce handling matter. XOR with short or reused
keys, ECB mode, and weak numeric secrets can all expose encrypted
information. In real systems, use well-reviewed authenticated encryption
such as AES-GCM or ChaCha20-Poly1305, generate strong keys, and follow
the algorithm's nonce requirements.
