# Classical Ciphers CTF – Challenge Solutions

This document explains how I solved the five challenges in `Lab1-Classical-Ciphers.zip` in simple English.

## Challenge 1 – Intercepted transmission

**File:** `question-1/transmission.txt`

The message contained a long string ending in `=`. This is a common sign of Base64 encoding.

I copied the encoded text and decoded it using Base64. The result was readable English and included the flag.

**Flag:**
```text
ThunderCipher{b4s364_1s_n0t_3ncrypt10n}
```

## Challenge 2 – Multiple encoding layers

**File:** `question-2/layers.txt`

This file contained groups of 8 binary digits separated by spaces. Each group represents one character in binary.

I solved it layer by layer:

1. Converted each 8-bit binary group into its ASCII character. This produced a string of hexadecimal characters.
2. Converted the hexadecimal string into bytes. The result looked like Base64 because it used the familiar Base64 character set and ended with `=`.
3. Decoded the Base64 text to reveal the readable message and flag.

The important part was to keep decoding the output until it became readable text.

**Flag:**
```text
ThunderCipher{3nc0d1ng_l4y3rs_4r3_n0t_s3cur1ty}
```

## Challenge 3 – Recover the original message

**File:** `question-3/message.txt`

The text looked like English, but the letters had been shifted. This suggested a Caesar cipher.

I tried Caesar shifts until the sentence became readable. Shifting each letter 11 positions backwards revealed the original message. Spaces and punctuation stayed the same.

The decoded message also contained the flag.

**Flag:**
```text
ThunderCipher{c43s4r_w0uld_b3_pr0ud}
```

## Challenge 4 – Find the secret key

**File:** `question-4/note.txt`

The letters did not become readable with a single Caesar shift, so I treated it as a Vigenère cipher. This cipher uses a repeating keyword to shift letters by different amounts.

I used the key `STORM` and decrypted the text. The result was a readable message explaining that the relay would open at midnight. The decrypted text contained the flag.

**Secret key:** `STORM`

**Flag:**
```text
ThunderCipher{v1g3n3r3_squ4r3_c0nqu3r3d}
```

## Challenge 5 – Intercepted report

**File:** `question-5/report.txt`

The report used a substitution cipher. In this type of cipher, each encrypted letter is replaced by another letter, and the same replacement is used throughout the message.

I used the repeated letters and common English word patterns to work out the letter substitutions. The known flag format, `ThunderCipher{...}`, was also a useful clue for identifying the correct letter mapping. After applying the substitutions consistently, the report became readable and revealed the flag.

**Flag:**
```text
ThunderCipher{fr3qu3ncy_4n4lys1s_w1ns}
```

## Final list of flags

```text
1. ThunderCipher{b4s364_1s_n0t_3ncrypt10n}
2. ThunderCipher{3nc0d1ng_l4y3rs_4r3_n0t_s3cur1ty}
3. ThunderCipher{c43s4r_w0uld_b3_pr0ud}
4. ThunderCipher{v1g3n3r3_squ4r3_c0nqu3r3d}
5. ThunderCipher{fr3qu3ncy_4n4lys1s_w1ns}
```

## What I learned

- Base64 is an encoding method, not encryption.
- Encoded data can contain multiple layers, so each layer must be identified and removed in order.
- A Caesar cipher shifts every letter by the same number of positions.
- A Vigenère cipher uses a repeating key to apply different letter shifts.
- A substitution cipher can be solved by studying letter frequency and repeated word patterns.

These challenges helped me practise identifying classical ciphers, testing possible decoding methods, and checking whether the output makes sense as normal English.
