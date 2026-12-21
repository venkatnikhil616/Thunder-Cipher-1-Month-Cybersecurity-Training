# ThunderCipher – Day 7 Final Cryptography Challenge

**Author:** p4nth3r  
**Difficulty:** Easy  
**Challenges:** 4  
**Archive:** `Lab7-Final-Challenge.zip`

This write-up documents the four challenges using the files supplied in the archive. All four flags below were recovered from the provided challenge data.

---

## Flag #1 – Open every doll in `matryoshka.txt`

### Objective
Decode the nested data in `question-1/matryoshka.txt` until the flag is revealed.

### Solution
The file is Base64-encoded. Decoding it produces data that is valid ASCII85. The subsequent layers are identified by inspecting the output and testing the likely encoding formats.

**Decoding sequence:**

1. Base64 decode.
2. ASCII85 decode.
3. Reverse the resulting byte string.
4. Base32 decode.
5. Hexadecimal decode.
6. ROT13.
7. Base64 decode one final time.

### Python solution

```python
import base64
import codecs

with open("matryoshka.txt", "r") as f:
    data = f.read().strip()

step1 = base64.b64decode(data)
step2 = base64.a85decode(step1)
step3 = step2[::-1]
step4 = base64.b32decode(step3, casefold=True)
step5 = bytes.fromhex(step4.decode())
step6 = codecs.decode(step5.decode(), "rot_13")
flag = base64.b64decode(step6)

print(flag.decode())
```

### Explanation
Each layer produces the input expected by the next decoder. Reversing the ASCII85 output exposes Base32 data. Base32 then produces hexadecimal text; the hex bytes become ROT13-encoded Base64 text. The final Base64 decode reveals the flag.

### Verified flag

```text
ThunderCipher{m4tryoshk4_d0lls_4ll_th3_w4y_d0wn}
```

---

## Flag #2 – Break the intern's RSA key and decrypt `c`

### Objective
Use the public values `n`, `e`, and `c` in `question-2/public.txt` to recover the plaintext.

### Observation
The modulus `n` is composed of many relatively small prime factors rather than the usual two large RSA primes. Factoring the modulus makes it possible to calculate Euler's totient.

### Mathematical steps

For the distinct prime factors \(p_i\) of this square-free modulus:

\[
\varphi(n)=\prod_i(p_i-1)
\]

Then calculate the private exponent:

\[
d=e^{-1}\pmod{\varphi(n)}
\]

Finally decrypt:

\[
m=c^d\pmod n
\]

Convert the resulting integer `m` to bytes to read the plaintext.

### Python solution

```python
import sympy as sp
from math import prod

n = 5455614459252993330530525638066247375104150058962214513690644387713172695291538173024204814340806805320245819611191666762968793335995950261071371005089966319711031068926096416568189667547893
e = 65537
c = 3680154061764307701656838682188100722401134640401754676182053755534105692469143928130225488600397913563277325060612732197030347771398085481931358395425982473608729158120242457973334321937931

factors = sp.factorint(n)
phi = prod(int(p - 1) for p in factors)
d = pow(e, -1, phi)
m = pow(c, d, n)
plaintext = m.to_bytes((m.bit_length() + 7) // 8, "big")
print(plaintext.decode())
```

### Explanation
The weakness is the factorisation of the RSA modulus. Once all prime factors are known, the totient and private exponent can be calculated. This is a multi-prime RSA instance; using only two factors would be incorrect.

### Verified flag

```text
ThunderCipher{sm00th_mult1_pr1m3_rs4}
```

---

## Flag #3 – Decrypt `ciphertext.hex` without knowing the secret parameters

### Objective
Recover the plaintext encrypted by the LCG-based stream cipher in `question-3/lcg_cipher.py`.

### Relevant implementation
The challenge publishes the modulus:

```python
M = 2**31 - 1
```

The secret parameters are the multiplier `a`, increment `c`, and initial seed. Each generated state is converted to four big-endian bytes and XORed with the plaintext.

### Weakness and recovery method
The plaintext uses the recognizable flag prefix `ThunderCipher{`. XORing this known plaintext prefix with the first ciphertext bytes reveals the corresponding keystream bytes. The first three complete 4-byte keystream blocks reveal three consecutive LCG states, `s1`, `s2`, and `s3`.

The recurrence is:

\[
s_{i+1}=(a s_i+c)\bmod M
\]

Subtracting consecutive states gives:

\[
s_3-s_2=a(s_2-s_1)\pmod M
\]

Therefore:

\[
a=(s_3-s_2)(s_2-s_1)^{-1}\pmod M
\]

Then:

\[
c=s_2-a s_1\pmod M
\]

The modular inverse exists for the recovered values. With `a` and `c`, generate the remaining states, reconstruct the keystream, and XOR it with the ciphertext.

### Python solution

```python
M = 2**31 - 1

with open("ciphertext.hex", "r") as f:
    ciphertext = bytes.fromhex(f.read().strip())

known = b"ThunderCipher{"
known_keystream = bytes(x ^ y for x, y in zip(ciphertext, known))

s1 = int.from_bytes(known_keystream[0:4], "big")
s2 = int.from_bytes(known_keystream[4:8], "big")
s3 = int.from_bytes(known_keystream[8:12], "big")

a = ((s3 - s2) * pow((s2 - s1) % M, -1, M)) % M
c = (s2 - a * s1) % M

states = [s1, s2, s3]
while len(states) * 4 < len(ciphertext):
    states.append((a * states[-1] + c) % M)

keystream = b"".join(s.to_bytes(4, "big") for s in states)
plaintext = bytes(x ^ y for x, y in zip(ciphertext, keystream))
print(plaintext.decode())
```

### Explanation
This is a known-plaintext attack against a predictable linear congruential generator. The flag prefix supplies enough known plaintext to recover three consecutive generator states. Those states reveal the LCG parameters, allowing the rest of the keystream to be reproduced.

The decrypted file contains the flag followed by an explanatory trailing message. The flag itself is the text inside the `ThunderCipher{...}` braces.

### Verified flag

```text
ThunderCipher{l1n34r_c0ngru3nc3_1s_pr3d1ct4bl3}
```

---

## Flag #4 – The Thunder Vault

### Objective
Decrypt the memo, unwrap the AES key, and decrypt `vault.bin`.

### Files

- `question-4/memo.enc`
- `question-4/rsa_wrap.txt`
- `question-4/vault.bin`

### Stage 1 – Decode and decrypt the memo

`memo.enc` is Base64-encoded. Base64 decoding produces a Vigenère-encrypted memo. The key recovered from the ciphertext is:

```text
lightning
```

Decrypting with that key reveals these important instructions:

- The AES key protecting `vault.bin` was wrapped using the RSA values in `rsa_wrap.txt`.
- RSA public exponent `e = 3` was used without padding.
- The AES key is 16 bytes (AES-128).
- `vault.bin` begins with a 16-byte IV; the remainder is AES-CBC ciphertext.
- Padding is PKCS#7.

### Python snippet for memo decryption

```python
import base64

encoded = open("memo.enc", "r").read().strip()
ciphertext = base64.b64decode(encoded).decode()

# Vigenere decryption, preserving punctuation and spaces.
def vigenere_decrypt(text, key):
    out = []
    j = 0
    for ch in text:
        if ch.isalpha():
            base = ord('A') if ch.isupper() else ord('a')
            shift = ord(key[j % len(key)].lower()) - ord('a')
            out.append(chr((ord(ch) - base - shift) % 26 + base))
            j += 1
        else:
            out.append(ch)
    return ''.join(out)

print(vigenere_decrypt(ciphertext, "lightning"))
```

### Stage 2 – Unwrap the AES key using RSA

The challenge uses `e = 3` and no RSA padding. The wrapped integer is an exact cube, smaller than the modulus, so the original AES key integer is its ordinary integer cube root rather than a modular RSA operation requiring factorisation.

```python
import sympy as sp

wrapped_key = 284135207720322775029045630978183767863621339660474675467804238045960767354666891691667277062259103215111696265144

key_int, exact = sp.integer_nthroot(wrapped_key, 3)
assert exact
key = int(key_int).to_bytes(16, "big")
print(key.hex())
```

Recovered AES-128 key:

```text
317569af51d68ad4b61a7e98a1d741ce
```

### Stage 3 – Decrypt the vault with AES-128-CBC

The first 16 bytes of `vault.bin` are the IV. OpenSSL can decrypt the remaining ciphertext using the recovered key and PKCS#7 padding.

```bash
openssl enc -d -aes-128-cbc \
  -K 317569af51d68ad4b61a7e98a1d741ce \
  -iv 19d84d35862d941dd48066b416aac369 \
  -in vault.bin -out vault_plain.txt

cat vault_plain.txt
```

The IV above is the first 16 bytes of the supplied `vault.bin` file.

### Explanation
The memo provides the cryptographic design and file layout. The Vigenère layer is decrypted first. The RSA wrapping is vulnerable because exponent 3 is used without padding and the wrapped message is small enough that its cube does not cross the modulus; taking the exact integer cube root recovers the AES key. Finally, the IV and key are used for AES-128-CBC decryption with PKCS#7 unpadding.

### Verified flag

```text
ThunderCipher{y0u_0p3n3d_th3_thund3r_v4ult}
```

---

## Final flag summary

| # | Challenge | Verified flag |
|---|---|---|
| 1 | Matryoshka | `ThunderCipher{m4tryoshk4_d0lls_4ll_th3_w4y_d0wn}` |
| 2 | Intern's RSA | `ThunderCipher{sm00th_mult1_pr1m3_rs4}` |
| 3 | Unknown LCG ciphertext | `ThunderCipher{l1n34r_c0ngru3nc3_1s_pr3d1ct4bl3}` |
| 4 | The Thunder Vault | `ThunderCipher{y0u_0p3n3d_th3_thund3r_v4ult}` |

**Completion:** 4/4 flags recovered from the supplied archive.

## Key lessons

1. Encoded data can contain several nested representations; inspect each output before choosing the next decoder.
2. RSA security depends on the difficulty of factoring the modulus. Multi-prime moduli made from small factors are not secure.
3. LCGs are not cryptographically secure pseudorandom generators. Known plaintext can expose their output states and reveal their parameters.
4. RSA encryption without padding can be catastrophically unsafe, especially with a small public exponent and a sufficiently small message.
5. A secure cipher such as AES does not protect a system if key wrapping, randomness, or protocol design is weak.
