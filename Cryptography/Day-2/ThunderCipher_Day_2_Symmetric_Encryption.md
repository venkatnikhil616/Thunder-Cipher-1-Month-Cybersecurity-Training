# ThunderCipher -- Day 2: Symmetric Encryption

## 1. Session Overview

**Main topic:** Symmetric-key cryptography\
**Practical focus:** Recovering data from hexadecimal ciphertext,
identifying ECB mode, understanding AES modes, and using XOR to recover
encrypted text.

### Topics covered

-   What symmetric encryption is and why it is used
-   Plaintext, ciphertext, encryption keys, and authentication tags
-   The key-distribution problem
-   Secure random key generation, key management, key rotation, and key
    protection
-   The six-part symmetric-encryption pipeline:
    1.  Algorithm
    2.  Block size
    3.  Padding
    4.  Mode of operation
    5.  IV or nonce
    6.  Authentication tag
-   AES and ChaCha20
-   ECB, CBC, and CTR modes
-   Why AES-GCM is commonly recommended for application data
-   XOR-based encryption and brute-force key recovery
-   Practical lab approaches and Kali Linux / Termux commands

> **Transcript note:** The session transcript supplied up to 45:16 is
> timestamped text. The remainder is a close paraphrase supplied
> separately. Therefore, the later sections below summarize that
> paraphrase and are not claimed to be verbatim quotations from the
> instructor.

------------------------------------------------------------------------

## 2. What Is Symmetric-Key Cryptography?

Symmetric-key cryptography is an encryption method in which the **same
secret key** is used to encrypt and decrypt data.

-   The sender and receiver must both have access to the same secret
    key.
-   The sender uses the key to convert plaintext into ciphertext.
-   The receiver uses that same key to recover the original plaintext.
-   Symmetric encryption is generally efficient and is suitable for
    encrypting large amounts of data.

### Simple example

Suppose Alice wants to send Bob a confidential message.

1.  Alice and Bob securely obtain the same secret key.
2.  Alice writes the original message. This is the plaintext.
3.  Alice encrypts the plaintext using the secret key.
4.  The encrypted result is the ciphertext.
5.  Alice sends the ciphertext to Bob.
6.  Bob uses the same secret key to decrypt it.
7.  Bob recovers the original message.

The key must remain secret. If an attacker obtains it, the attacker may
be able to decrypt data protected by that key.

### Important terms

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Plaintext                           Original readable data before
                                      encryption

  Ciphertext                          Encrypted, usually unreadable data

  Encryption                          Converting plaintext into
                                      ciphertext

  Decryption                          Recovering plaintext from
                                      ciphertext

  Secret key                          The shared secret used by the
                                      encryption and decryption process

  Authentication tag                  A value used by an
                                      authenticated-encryption mode to
                                      verify integrity and authenticity
  -----------------------------------------------------------------------

**Remember:** Encryption protects confidentiality. It does not
automatically guarantee that ciphertext has not been modified. For
integrity and authenticity, use an authenticated-encryption construction
such as AES-GCM or ChaCha20-Poly1305.

------------------------------------------------------------------------

## 3. Why Is Symmetric Encryption Used?

Symmetric encryption is fast and efficient compared with many public-key
operations. It is therefore useful when large amounts of information
need to be protected.

Common examples include:

-   Encrypting files and disk contents
-   Protecting database backups
-   Encrypting network traffic
-   Protecting application data
-   Encrypting large messages and data streams

Modern secure protocols often use asymmetric cryptography or a
key-agreement protocol to establish shared key material, and then use
symmetric authenticated encryption to protect the actual data. This is
one reason both symmetric and asymmetric cryptography are important.

------------------------------------------------------------------------

## 4. The Key-Distribution Problem

Symmetric encryption has an important challenge: **how can two parties
securely obtain the same secret key?**

If Alice sends the key to Bob through an ordinary email, chat message,
or unprotected channel, an attacker might intercept it. If the attacker
obtains the key, the encrypted communication may no longer be
confidential.

This is called the key-distribution problem.

### Key distribution and key agreement

These terms are related but are not identical:

-   **Key distribution:** Securely providing key material to the parties
    that need it.
-   **Key agreement:** A protocol in which parties establish shared
    secret material, commonly without sending the final secret key
    directly across the network. Diffie--Hellman and elliptic-curve
    Diffie--Hellman are examples.

### KMS -- Key Management System

A Key Management System (KMS) helps manage cryptographic keys through
their lifecycle. Depending on the product, it may support:

-   Key creation
-   Key storage
-   Access control
-   Key usage policies
-   Rotation
-   Auditing and lifecycle management

### HSM -- Hardware Security Module

An HSM is a specialized hardware security device designed to protect
cryptographic keys and perform cryptographic operations in a controlled
environment.

**Important distinction:** An HSM is not simply another name for a KMS.
A KMS is a key-management service or system; an HSM is a hardware
security device. A KMS may use an HSM to protect keys.

------------------------------------------------------------------------

## 5. Secure Random Key Generation

A cryptographic key must be unpredictable. A key that is easy to guess
can make even a strong encryption algorithm ineffective.

A **CSPRNG** (Cryptographically Secure Pseudorandom Number Generator)
generates random-looking values suitable for cryptographic use. Its
output should be computationally unpredictable to an attacker.

A normal random-number generator intended for simulations or games may
not be safe for generating encryption keys.

### Key security practices

1.  Generate keys using a cryptographically secure random-number
    generator.
2.  Do not create keys from predictable values such as names, dates, or
    simple words.
3.  Do not send secret keys through ordinary unprotected channels.
4.  Restrict access to keys.
5.  Rotate keys according to a defined policy.
6.  Avoid writing secret keys into application logs.
7.  Do not hard-code production keys in source code or public
    repositories.
8.  Protect backups and copies of keys.
9.  Retire and securely dispose of keys when they are no longer needed.

### Key rotation

Key rotation means replacing an existing cryptographic key with a new
key according to a planned schedule or security event.

Reasons for rotation include:

-   Reducing the amount of data protected by one long-lived key
-   Responding to suspected key exposure
-   Meeting organizational security requirements
-   Following a cryptographic key-lifecycle policy

Rotation must be planned carefully. Data encrypted with an older key may
still need that key for decryption until it has been re-encrypted or its
retention period has ended.

------------------------------------------------------------------------

## 6. The Six-Part Symmetric-Encryption Pipeline

The instructor described six important parts involved in understanding a
symmetric-encryption setup:

1.  Algorithm
2.  Block size
3.  Padding
4.  Mode of operation
5.  IV or nonce
6.  Authentication tag

These are useful concepts to understand together. They are not six
sequential operations that every encryption algorithm necessarily
performs in exactly the same way. For example, AES is a block cipher,
while ChaCha20 is a stream cipher.

### 6.1 Algorithm

An encryption algorithm defines the cryptographic transformation used to
protect data.

Two important modern symmetric algorithms discussed in the session are:

-   **AES (Advanced Encryption Standard):** A widely used block cipher.
-   **ChaCha20:** A widely used stream cipher.

The algorithm and its parameters must be selected appropriately for the
application.

### 6.2 Block size

AES is a block cipher. It processes data in fixed-size blocks.

**AES always has a block size of 128 bits, which is 16 bytes.**

This remains true whether the AES key is 128, 192, or 256 bits long.

  AES key size   AES block size
  -------------- ---------------------
  128 bits       128 bits (16 bytes)
  192 bits       128 bits (16 bytes)
  256 bits       128 bits (16 bytes)

Do not confuse key size with block size.

### 6.3 Padding

Some AES modes operate on complete 16-byte blocks. If the plaintext does
not fill the final block, a padding scheme may be needed.

The instructor used a parcel-and-box analogy:

-   Each box represents one 16-byte AES block.
-   The data is placed into the boxes.
-   If the final box is not full, padding may be added when the selected
    mode requires complete blocks.

For example, imagine a plaintext of 20 bytes being encrypted using
AES-CBC with PKCS#7 padding:

-   The first 16 bytes fill the first block.
-   Four bytes remain.
-   Twelve padding bytes are added.
-   The final block contains 16 bytes.

**Important correction:** Padding is not required by every AES mode. CBC
and ECB commonly use padding schemes when the plaintext is not a
multiple of 16 bytes. CTR and GCM can process data of arbitrary length
and do not require block padding.

Padding must follow the scheme expected by the decryption process.
Incorrect or inconsistent padding handling can cause decryption
failures.

### 6.4 Mode of operation

A mode of operation describes how a block cipher such as AES is applied
to data longer than one block.

The mode affects how blocks are processed and what security properties
are provided.

Modes discussed in the session:

-   ECB -- Electronic Codebook
-   CBC -- Cipher Block Chaining
-   CTR -- Counter

AES-GCM, discussed later, is an authenticated-encryption mode.

### 6.5 IV or nonce

An IV (Initialization Vector) or nonce (number used once) is an
additional value used by many encryption modes.

-   It is generally not a replacement for the secret key.
-   It is often transmitted alongside the ciphertext because it is not
    necessarily secret.
-   Its required properties depend on the mode.
-   Reusing a nonce where the mode requires uniqueness can seriously
    damage security.

For AES-GCM, nonce uniqueness under the same key is especially
important. Never reuse a nonce with the same GCM key.

### 6.6 Authentication tag

An authentication tag is produced by an authenticated-encryption mode
such as AES-GCM.

It allows the receiver to detect whether the ciphertext or authenticated
associated data has been changed.

During decryption, the receiver verifies the tag. If verification fails,
the application must reject the message rather than treating the
decrypted output as valid.

A tag is not the same thing as a password or encryption key.

------------------------------------------------------------------------

## 7. AES -- Advanced Encryption Standard

AES is a widely used symmetric block cipher.

### AES key sizes

AES supports three key sizes:

-   AES-128: 128-bit key
-   AES-192: 192-bit key
-   AES-256: 256-bit key

All three use a 128-bit (16-byte) block size.

### Where AES is used

AES is used in many areas, including:

-   File and disk encryption
-   Secure network communication
-   Database and backup encryption
-   Cloud storage encryption
-   Application-level data protection

AES by itself is a block cipher. A mode of operation is needed to use it
securely for data longer than one block.

------------------------------------------------------------------------

## 8. Modes of Operation

### 8.1 ECB -- Electronic Codebook

ECB encrypts each plaintext block independently using the same key.

A major weakness is that identical plaintext blocks produce identical
ciphertext blocks under the same key.

This can reveal patterns in the original data, even though the
ciphertext itself is not readable.

**Why ECB is insecure for ordinary multi-block data:**

-   Repeated plaintext blocks produce repeated ciphertext blocks.
-   Patterns in structured data may remain visible.
-   It does not provide authentication.
-   It is generally unsuitable for encrypting ordinary files, images, or
    messages.

ECB is useful to recognize in cryptography labs because repeated
ciphertext blocks can reveal that ECB may have been used.

### 8.2 CBC -- Cipher Block Chaining

CBC combines each plaintext block with the previous ciphertext block
before encryption.

-   The first block uses an IV.
-   Each later block depends on the previous ciphertext block.
-   With a correctly used IV, identical plaintext blocks in different
    positions do not simply produce identical ciphertext blocks.

However:

-   CBC does not provide authentication by itself.
-   It generally requires padding for data that is not a multiple of the
    block size.
-   It must be combined with a sound authentication design if integrity
    is required.

CBC is a legacy mode that may be encountered in older systems. For new
application designs, authenticated-encryption modes are usually
preferable.

### 8.3 CTR -- Counter

CTR mode turns a block cipher into a stream-like construction.

-   It encrypts counter values to generate a keystream.
-   The keystream is combined with plaintext to produce ciphertext.
-   It can process data of arbitrary length without block padding.

Important security point:

-   CTR does not authenticate ciphertext.
-   Reusing the same key and nonce/counter sequence can expose
    relationships between plaintexts and seriously compromise security.
-   An integrity mechanism must be added if CTR is used.

### 8.4 Comparison of ECB, CBC, and CTR

  ------------------------------------------------------------------------
  Feature            ECB               CBC               CTR
  ------------------ ----------------- ----------------- -----------------
  Processes data     Yes               Yes               Yes, to generate
  using AES blocks                                       keystream

  Uses IV/nonce      No                IV                Nonce/counter

  Needs padding for  Usually yes       Usually yes       No
  arbitrary-length                                       
  plaintext                                              

  Identical          Yes               Not in the same   Not in the same
  plaintext blocks                     direct way when   direct way when
  reveal repeated                      correctly used    correctly used
  patterns                                               

  Provides           No                No                No
  authentication by                                      
  itself                                                 

  Suitable default   No                Usually not       Not by itself
  for new                              preferred         
  application                                            
  encryption                                             
  ------------------------------------------------------------------------

------------------------------------------------------------------------

## 9. AES-GCM -- Authenticated Encryption

The instructor recommended AES-GCM for application data.

GCM stands for **Galois/Counter Mode**. AES-GCM is an
authenticated-encryption mode with associated data (AEAD).

It provides:

1.  Confidentiality -- protects the plaintext from being read by
    unauthorized parties.
2.  Integrity -- detects unauthorized modification.
3.  Authentication -- verifies that the encrypted data and associated
    data have not been altered.

AES-GCM produces ciphertext and an authentication tag. The nonce is also
needed for decryption.

### Associated data

Associated data (AAD) is information that is authenticated but not
encrypted. For example, an application might authenticate a record
identifier or protocol header while keeping the main message encrypted.

### AES-GCM security rules

-   Use a nonce length and construction recommended by the cryptographic
    library and protocol.
-   Never reuse a nonce with the same AES-GCM key.
-   Verify the authentication tag before accepting decrypted data.
-   Do not ignore tag-verification failures.
-   Use a trusted cryptographic library rather than implementing GCM
    manually.

**Remember:** AES-GCM is generally a better application-level choice
than combining AES-CBC or AES-CTR with an improvised integrity
mechanism.

------------------------------------------------------------------------

## 10. AES and ChaCha20

The instructor identified AES and ChaCha20 as two important modern
symmetric algorithms.

  -----------------------------------------------------------------------
  Feature                 AES                     ChaCha20
  ----------------------- ----------------------- -----------------------
  Type                    Block cipher            Stream cipher

  Main operation          Processes 128-bit       Generates a keystream
                          blocks                  

  Common authenticated    AES-GCM                 ChaCha20-Poly1305
  construction                                    

  Typical use             Storage and network     Network and application
                          encryption              encryption
  -----------------------------------------------------------------------

ChaCha20 is commonly paired with Poly1305 to provide authenticated
encryption. As with AES-GCM, correct nonce handling is essential.

------------------------------------------------------------------------

## 11. Practical Lab 1 -- Recover a Flag from Hexadecimal Ciphertext

### Question

Recover the flag from the file named `ciphertext.hex`.

### Step 1: Inspect the file

Open the file using a text editor or terminal.

The content appears to be hexadecimal data.

Hexadecimal uses these characters:

-   Digits: `0` to `9`
-   Letters: `A` to `F` (or lowercase `a` to `f`)

Each hexadecimal pair represents one byte.

### Step 2: Convert hex to bytes or text

Try converting the hexadecimal input to bytes or text. The initial
output may not be readable.

Do not assume that converting from hex completes the decryption.
Hexadecimal is an encoding representation; it does not itself provide
encryption.

### Step 3: Identify the encryption operation

The instructor used a tool described as a "magic" or intensive scan to
test possible transformations.

The scan identified XOR as the likely operation.

The important lesson is to inspect the input and test plausible
transformations rather than guessing randomly.

### Step 4: Brute-force the single-byte XOR key

The instructor configured the XOR brute-force tool with:

-   Key length: 1 byte
-   Sample length: 200
-   Offset: not specified

The tool tested possible one-byte hexadecimal key values and displayed
readable output.

The key identified in the session was:

`CD`

This is a hexadecimal key byte. It is not the text string `"CD"` used as
two ASCII characters.

### Step 5: Verify the result

A candidate flag should be checked for:

-   The expected flag format
-   Readable text
-   Sensible content
-   Consistency across the full decrypted output

Do not submit a result merely because a few characters look readable.

### XOR concept

XOR is a bitwise operation. It compares two bits:

  Bit A   Bit B   A XOR B
  ------- ------- ---------
  0       0       0
  0       1       1
  1       0       1
  1       1       0

A useful property is:

`A XOR K XOR K = A`

That is why the same XOR key can encrypt and decrypt data.

------------------------------------------------------------------------

## 12. Practical Lab 2 -- Identify the AES-ECB Ciphertext

### Question

The lab asks which ciphertext line was encrypted using AES in ECB mode.
The paraphrased session says there are 61 lines.

### Main idea: repeated blocks

ECB encrypts each block independently. Therefore, identical plaintext
blocks produce identical ciphertext blocks under the same key.

This can create repeated ciphertext blocks.

### Manual approach

1.  Inspect the ciphertext lines.
2.  Identify the block size used by AES: 16 bytes.
3.  Divide each ciphertext into 16-byte blocks.
4.  Compare blocks within each line.
5.  Look for repeated blocks.
6.  Investigate the line containing repeated blocks.

If the data is represented in hexadecimal, each byte uses two hex
characters. Therefore:

-   16 bytes = 32 hexadecimal characters.
-   A 32-character hex chunk represents one AES block.

### Why Python can help

A file with 61 lines can be tedious to inspect manually. A short Python
script can split each line into 32-character hexadecimal chunks and
count repeated blocks.

A line containing repeated blocks is a strong clue for ECB, although the
lab's expected answer should still be verified against its data and
format.

### Python example: detect repeated AES-sized hex blocks

    from collections import Counter

    with open("ciphertext.txt", "r", encoding="utf-8") as file:
        for line_number, line in enumerate(file, start=1):
            ciphertext = line.strip()

            if not ciphertext:
                continue

            blocks = [
                ciphertext[i:i + 32]
                for i in range(0, len(ciphertext), 32)
            ]

            counts = Counter(blocks)
            repeated = [
                block for block, count in counts.items()
                if count > 1
            ]

            if repeated:
                print(f"Line {line_number}: repeated AES blocks found")
                for block in repeated:
                    print(f"  {block}")

**Important:** This example assumes that each line contains a continuous
hexadecimal ciphertext string with no spaces or prefixes. If the lab
file uses another format, inspect and adapt the script first. The final
partial block, if any, should not be treated as a complete AES block.

### What the lab teaches

-   AES has a 16-byte block size.
-   ECB encrypts blocks independently.
-   Repeated plaintext blocks create repeated ciphertext blocks in ECB.
-   Repeated blocks can reveal the use of ECB without knowing the key.
-   Python is useful for analysing large inputs.

------------------------------------------------------------------------

## 13. Practical Lab 3 -- Recover a Key and Decrypt XOR Ciphertext

The paraphrased session describes a question involving hexadecimal
ciphertext and a known flag prefix:

`thundercipher`

The idea is to use the known plaintext prefix to recover the
corresponding XOR key bytes.

### Why a known prefix helps

If plaintext is XORed with a key, then:

`Ciphertext = Plaintext XOR Key`

Rearranging the operation:

`Key = Ciphertext XOR Plaintext`

If the first part of the plaintext is known, the matching ciphertext
bytes can be XORed with the known plaintext bytes to recover the
corresponding key bytes.

### CyberChef workflow described in the session

1.  Load the hexadecimal ciphertext.
2.  Convert from hexadecimal to bytes.
3.  Use the known plaintext prefix `thundercipher`.
4.  Convert the known prefix to its hexadecimal byte representation.
5.  Apply XOR using the matching bytes.
6.  Interpret the resulting bytes as UTF-8 text if the output is valid
    UTF-8.

The transcript paraphrase describes the operations as:

-   From Hex
-   XOR
-   UTF-8

### Important practical detail

The known plaintext must be represented as bytes, not confused with the
visible hexadecimal characters. The XOR operation must align the known
plaintext bytes with the corresponding ciphertext bytes.

If the key is repeating, the recovered key bytes may need to be repeated
to decrypt the rest of the ciphertext. If the key is a one-time pad or a
longer independent key, knowing only the prefix does not reveal the
remaining key bytes.

Do not assume the entire key has been recovered from the prefix unless
the lab's encryption method supports that conclusion.

------------------------------------------------------------------------

## 14. Practical Lab 4 -- Four-Digit Key

The supplied paraphrase says the instructor hinted that Question 4
involves a four-digit key and that Python can also be used.

The exact ciphertext, file format, and full instructions for Question 4
were not included in the supplied transcript text. Therefore, the exact
flag and precise solution cannot be established from this material
alone.

### General approach

1.  Read the lab description carefully.
2.  Inspect the input file and identify whether it is hex, Base64, text,
    or another format.
3.  Determine which encryption or encoding operation is likely involved.
4.  If the challenge confirms a four-digit numeric key, consider the
    possible range `0000` through `9999`.
5.  Test candidates only against the provided challenge data.
6.  Use the expected flag prefix or other known structure to recognize a
    valid result.
7.  Verify the full recovered plaintext.

### Python example: iterate through four-digit values

This is only a generic template. It does not perform decryption until
the challenge's actual cipher and key-handling method are known.

    for number in range(10000):
        candidate = f"{number:04d}"
        # Apply the challenge's confirmed decryption method here.
        # Check the result against the expected format.
        print(candidate)

Do not blindly run a brute-force loop without first identifying the
cipher and input format.

------------------------------------------------------------------------

## 15. Practical Lab 5

The supplied transcript and paraphrase do not include the complete
Question 5 prompt or its exact solution steps.

The instructor indicated that learners were having difficulty with
Questions 4 and 5 and planned to revisit them during the session. The
paraphrase also says the remaining labs would be revisited.

### Recommended solving workflow

1.  Read the question and all hints.
2.  Inspect the provided files.
3.  Identify the data format.
4.  Separate encoding from encryption.
5.  Test only transformations supported by evidence.
6.  Use CyberChef for quick experiments.
7.  Use Python when the input is large or repetitive.
8.  Validate the entire recovered output and flag format.

The exact solution to Question 5 should be added after the complete lab
prompt or the relevant portion of the recording is available.

------------------------------------------------------------------------

## 16. CyberChef -- Operations Relevant to Day 2

CyberChef is a browser-based tool for transforming and analysing data.
It is useful for experimenting with encodings and simple cryptographic
operations.

Operations relevant to this session include:

  -----------------------------------------------------------------------
  Operation                           Purpose
  ----------------------------------- -----------------------------------
  From Hex                            Converts hexadecimal text into
                                      bytes

  To Hex                              Converts bytes into hexadecimal
                                      text

  XOR                                 Performs a bitwise exclusive-OR
                                      operation

  UTF-8                               Interprets bytes as UTF-8 text

  AES Decrypt                         Decrypts data when the correct
                                      algorithm parameters and key are
                                      known

  Find / search operations            Helps inspect or locate patterns in
                                      data
  -----------------------------------------------------------------------

### Suggested workflow for unknown data

1.  Inspect the original input.
2.  Identify the likely representation: hex, Base64, binary, or plain
    text.
3.  Decode the representation if necessary.
4.  Examine the resulting bytes.
5.  Test a likely cipher or transformation.
6.  Use a known plaintext prefix if the challenge provides one.
7.  Verify the result.

**Remember:** Hex and Base64 are encodings, not encryption algorithms.
Decoding them does not require a secret key.

------------------------------------------------------------------------

## 17. Kali Linux / Termux Practical Commands

These commands are suitable for a Linux shell such as Kali NetHunter or
Termux. They are general cryptography-learning commands and do not
require a graphical desktop.

### 17.1 Check available tools

    openssl version
    python --version
    xxd -h

If a command is unavailable, do not assume it is installed.

### 17.2 Create a sample plaintext file

    printf 'thundercipher symmetric encryption lab\n' > plaintext.txt
    cat plaintext.txt

### 17.3 Convert text to hexadecimal

    xxd -p plaintext.txt

To remove line breaks from the hex output:

    xxd -p -c 100000 plaintext.txt

### 17.4 Convert hexadecimal back to bytes

If the hexadecimal text is saved in `ciphertext.hex`:

    xxd -r -p ciphertext.hex recovered.bin

Inspect the result:

    file recovered.bin
    xxd recovered.bin

### 17.5 Generate cryptographically secure random bytes

Generate 16 random bytes:

    openssl rand -hex 16

Generate 32 random bytes:

    openssl rand -hex 32

These are examples of random byte generation. Use a suitable key length
for the algorithm and application.

### 17.6 Encrypt a file using AES-256-GCM with OpenSSL

OpenSSL command-line support and syntax can vary by version. Check the
available options first:

    openssl version
    openssl enc -help

The `openssl enc` command does not support GCM mode in standard OpenSSL
command-line usage. Do not try to use `-aes-256-gcm` with `openssl enc`
as though it were a supported option.

For authenticated AES-GCM encryption, use a trusted library or an
OpenSSL API that supports AEAD correctly. Do not invent or manually
construct an authentication tag.

### 17.7 AES-CBC demonstration with OpenSSL

This is a learning demonstration of CBC encryption. It is not a
recommendation for new application designs because CBC alone does not
authenticate the ciphertext.

Generate a 256-bit key and a 128-bit IV:

    KEY=$(openssl rand -hex 32)
    IV=$(openssl rand -hex 16)

Encrypt:

    openssl enc -aes-256-cbc -e -in plaintext.txt -out encrypted.bin -K "$KEY" -iv "$IV"

Decrypt:

    openssl enc -aes-256-cbc -d -in encrypted.bin -out decrypted.txt -K "$KEY" -iv "$IV"

Compare:

    cat decrypted.txt
    cmp plaintext.txt decrypted.txt

Keep the key and IV safe for this demonstration. Never publish real
secret keys.

### 17.8 Calculate a file hash

Although hashing is the subject of the next session, these commands are
useful for checking file integrity:

    sha256sum plaintext.txt
    sha512sum plaintext.txt

### 17.9 Inspect hexadecimal data

    cat ciphertext.hex
    xxd -r -p ciphertext.hex | xxd

### 17.10 XOR one byte using Python

This example demonstrates the XOR operation using a one-byte key `0xCD`.
It assumes the input is a valid hexadecimal string.

    ciphertext_hex = "00112233"
    key = 0xCD

    ciphertext = bytes.fromhex(ciphertext_hex)
    plaintext = bytes(byte ^ key for byte in ciphertext)

    print(plaintext)
    print(plaintext.hex())

Replace the sample hexadecimal value with the challenge's actual data.
This example demonstrates the operation; it does not provide a lab flag.

### 17.11 Check repeated 16-byte blocks in a hex string

    from collections import Counter

    with open("ciphertext.hex", "r", encoding="utf-8") as file:
        data = "".join(file.read().split())

    if len(data) % 2 != 0:
        raise ValueError("Hex input has an odd number of characters")

    bytes.fromhex(data)  # Validate the hexadecimal input.

    blocks = [
        data[i:i + 32]
        for i in range(0, len(data), 32)
        if len(data[i:i + 32]) == 32
    ]

    counts = Counter(blocks)

    for block, count in counts.items():
        if count > 1:
            print(f"Repeated block: {block} (count: {count})")

This script assumes the file contains one continuous hexadecimal
ciphertext. It reports repeated complete 16-byte blocks.

------------------------------------------------------------------------

## 18. Common Mistakes to Avoid

1.  **Confusing key size with block size:** AES-256 has a 256-bit key
    but still has a 128-bit block size.
2.  **Assuming all AES modes need padding:** CTR and GCM do not require
    block padding.
3.  **Thinking encryption automatically provides integrity:** ECB, CBC,
    and CTR do not authenticate ciphertext by themselves.
4.  **Reusing a GCM nonce with the same key:** This can seriously
    compromise security.
5.  **Treating hex as encryption:** Hexadecimal is a way to represent
    bytes.
6.  **Treating the authentication tag as the key:** The tag is used to
    verify authenticity and integrity.
7.  **Saving keys in logs:** Secret keys must be protected.
8.  **Using predictable keys:** Passwords, names, dates, and simple
    patterns are not suitable raw encryption keys.
9.  **Assuming every repeated ciphertext block proves ECB:** Repeated
    blocks are a strong clue in the appropriate setting, but the file
    format and construction must be checked.
10. **Accepting unauthenticated decrypted data:** If authentication
    verification fails, reject the message.

------------------------------------------------------------------------

## 19. Important Terminology

  -----------------------------------------------------------------------
  Term                                Full form / Meaning
  ----------------------------------- -----------------------------------
  Symmetric encryption                Encryption and decryption use the
                                      same secret key

  AES                                 Advanced Encryption Standard

  ChaCha20                            A modern stream cipher

  CSPRNG                              Cryptographically Secure
                                      Pseudorandom Number Generator

  KMS                                 Key Management System

  HSM                                 Hardware Security Module

  ECB                                 Electronic Codebook

  CBC                                 Cipher Block Chaining

  CTR                                 Counter mode

  GCM                                 Galois/Counter Mode

  IV                                  Initialization Vector

  Nonce                               Number used once

  AAD                                 Additional Authenticated Data

  XOR                                 Exclusive OR

  Ciphertext                          Encrypted data

  Plaintext                           Original readable data

  Padding                             Bytes added to fill a block when a
                                      mode requires complete blocks

  Authentication tag                  Value used to verify data integrity
                                      and authenticity

  Key rotation                        Replacing a cryptographic key
                                      according to a policy

  Key agreement                       Protocol for establishing shared
                                      secret material

  Key distribution                    Securely providing key material to
                                      authorized parties
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 20. Revision Questions and Answers

### Q1. What is symmetric-key cryptography?

Symmetric-key cryptography uses the same secret key for encryption and
decryption.

### Q2. Why is symmetric encryption suitable for large amounts of data?

It is generally fast and efficient, making it suitable for encrypting
large files, messages, and data streams.

### Q3. What is the key-distribution problem?

It is the challenge of securely providing the same secret key to the
sender and receiver without exposing it to an attacker.

### Q4. What is a CSPRNG?

A Cryptographically Secure Pseudorandom Number Generator creates
unpredictable random-looking values suitable for cryptographic use.

### Q5. What is KMS?

A Key Management System helps create, store, control, rotate, and manage
cryptographic keys.

### Q6. What is an HSM?

A Hardware Security Module is a specialized hardware device that
protects cryptographic keys and performs cryptographic operations.

### Q7. What is key rotation?

Key rotation is the process of replacing an existing key with a new key
according to a planned security policy or event.

### Q8. What are two widely used symmetric algorithms discussed in the session?

AES and ChaCha20.

### Q9. What is the block size of AES?

AES has a fixed block size of 128 bits, which is 16 bytes.

### Q10. What key sizes does AES support?

AES supports 128-bit, 192-bit, and 256-bit keys.

### Q11. What is padding?

Padding adds bytes to a plaintext so that it fits the block size when
the selected mode requires complete blocks.

### Q12. Does every AES mode require padding?

No. ECB and CBC commonly require padding for arbitrary-length data. CTR
and GCM do not require block padding.

### Q13. What is ECB mode?

Electronic Codebook mode encrypts each block independently. Identical
plaintext blocks produce identical ciphertext blocks under the same key.

### Q14. Why is ECB not recommended for ordinary data encryption?

It can reveal patterns because repeated plaintext blocks create repeated
ciphertext blocks. It also does not provide authentication.

### Q15. What is CBC mode?

Cipher Block Chaining combines each plaintext block with the previous
ciphertext block before encryption. The first block uses an IV.

### Q16. Does CBC provide authentication by itself?

No. CBC alone does not authenticate ciphertext.

### Q17. What is CTR mode?

Counter mode encrypts counter values to generate a keystream, which is
combined with plaintext. It does not require block padding.

### Q18. What is AES-GCM?

AES-GCM is an authenticated-encryption mode that provides
confidentiality, integrity, and authenticity.

### Q19. What is an IV?

An Initialization Vector is an additional value used by certain
encryption modes. Its security requirements depend on the mode.

### Q20. What is a nonce?

A nonce is a number used once. Some encryption modes require nonce
uniqueness under a given key.

### Q21. What is an authentication tag?

It is a value used by an authenticated-encryption mode to detect
unauthorized changes to ciphertext or associated data.

### Q22. What does XOR mean?

XOR means Exclusive OR. It outputs 1 when the input bits differ and 0
when they are the same.

### Q23. Why can XOR encryption sometimes be brute-forced?

If the key is short, an attacker can test all possible key values and
look for readable plaintext or a known format.

### Q24. How can repeated blocks help identify ECB?

ECB encrypts blocks independently. Repeated plaintext blocks therefore
produce repeated ciphertext blocks, which can be detected by comparing
blocks.

### Q25. Why is Python useful in cryptography labs?

Python can automate repetitive tasks such as splitting ciphertext into
blocks, counting repeated blocks, testing candidate keys, and checking
output formats.

------------------------------------------------------------------------

## 21. Quick Revision Sheet

-   Symmetric encryption uses **one shared secret key** for encryption
    and decryption.
-   It is generally fast and suitable for large amounts of data.
-   Key distribution and key protection are major challenges.
-   CSPRNGs generate cryptographically secure random values.
-   KMS manages keys; HSM is specialized hardware for protecting keys
    and cryptographic operations.
-   AES and ChaCha20 are important symmetric algorithms.
-   AES block size is always **128 bits (16 bytes)**.
-   AES key sizes are **128, 192, and 256 bits**.
-   Padding is needed by some block-cipher modes, not every mode.
-   ECB reveals repeated-block patterns and is unsuitable for ordinary
    multi-block data.
-   CBC chains blocks but does not authenticate data by itself.
-   CTR generates a keystream and does not authenticate data by itself.
-   AES-GCM provides authenticated encryption.
-   A nonce must never be reused with the same AES-GCM key.
-   XOR can be used to demonstrate simple encryption and decryption.
-   A short XOR key may be recovered by brute force.
-   Hexadecimal is an encoding representation, not encryption.

------------------------------------------------------------------------

## 22. Day 2 Learning Checklist

-   [ ] I can explain symmetric encryption.
-   [ ] I understand plaintext, ciphertext, and secret keys.
-   [ ] I can explain the key-distribution problem.
-   [ ] I understand CSPRNG, KMS, HSM, and key rotation.
-   [ ] I know the difference between AES and ChaCha20.
-   [ ] I remember that AES has a 16-byte block size.
-   [ ] I understand when padding is needed.
-   [ ] I can explain ECB, CBC, and CTR.
-   [ ] I understand why ECB leaks patterns.
-   [ ] I can explain why AES-GCM provides authentication.
-   [ ] I understand IVs, nonces, and authentication tags.
-   [ ] I can recognize hexadecimal data.
-   [ ] I understand the XOR operation.
-   [ ] I can use Python to inspect repeated AES blocks.
-   [ ] I can explain the general approach used in the Day 2 labs.

------------------------------------------------------------------------

## 23. What Comes Next?

The instructor said that the next session would cover **hashing and
password hashing**. The remaining Day 2 lab questions, especially
Questions 4 and 5, were also expected to be revisited.

Before moving on, practise identifying encodings, recognizing repeated
AES blocks, and understanding XOR. Focus on explaining *why* a technique
works rather than memorizing only the steps.
