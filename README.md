# Cryptography & Password Cracking — OpenSSL, RSA & Hydra

A hands-on walkthrough of applied cryptography and password cracking techniques. Part A covers **symmetric and asymmetric encryption using OpenSSL** including AES, RSA key generation, digital signatures, and certificate creation. Part B covers **password cracking using Hydra** against SSH services.

---

## Tools & Environment

| Tool | Purpose |
|------|---------|
| OpenSSL | Symmetric/asymmetric encryption, key generation, certificates |
| Hydra | Brute-force password cracking |
| Kali Linux | Lab environment |

---

## Part A — Cryptography with OpenSSL

### Step 1 — Symmetric Encryption (AES)

Used OpenSSL to encrypt and decrypt files using AES symmetric encryption:

![screenshot-01](screenshots/screenshot-01.png)

![screenshot-02](screenshots/screenshot-02.png)

---

### Step 2 — Encryption with Salt & IV

Encrypted the same plaintext multiple times to observe different ciphertext outputs:

![screenshot-03](screenshots/screenshot-03.png)

**Key Finding:** OpenSSL generates a new random **salt** and **Initialization Vector (IV)** for every encryption operation. This means identical plaintext and password inputs produce different ciphertexts each time — a critical security property that prevents pattern-based attacks and ensures that repeated encryptions cannot be correlated.

---

### Step 3 — Hashing

Generated cryptographic hashes (MD5, SHA-256) to demonstrate data integrity verification:

![screenshot-04](screenshots/screenshot-04.png)

---

### Step 4 — Base64 Encoding/Decoding

Encoded and decoded data using Base64:

![screenshot-05](screenshots/screenshot-05.png)

---

### Step 5 — Asymmetric Encryption Comparison

Compared the performance and output of different encryption algorithms:

![screenshot-06](screenshots/screenshot-06.png)

---

### Step 6 — RSA Key Generation (3072-bit)

Generated a 3072-bit RSA key pair:

![screenshot-07](screenshots/screenshot-07.png)

![screenshot-08](screenshots/screenshot-08.png)

**Key Strength Analysis:**
A **3072-bit RSA key** provides approximately **128-bit security** — equivalent to AES-128 symmetric encryption. This meets NIST standards for data protection beyond 2030 and exceeds the older RSA-2048 standard (~112-bit security). The higher the RSA key size, the stronger the protection but at a greater computational cost.

---

### Step 7 — Public/Private Key Operations

Extracted the public key from the RSA key pair and performed encryption/decryption operations:

![screenshot-09](screenshots/screenshot-09.png)

---

### Step 8 — Digital Signatures

Generated a digital signature using the private key and verified it using the public key — demonstrating non-repudiation and integrity:

![screenshot-10](screenshots/screenshot-10.png)

---

### Step 9 — Diffie-Hellman Key Exchange

Implemented Diffie-Hellman key exchange to demonstrate how two parties can securely establish a shared secret over an insecure channel:

![screenshot-11](screenshots/screenshot-11.png)

![screenshot-12](screenshots/screenshot-12.png)

![screenshot-13](screenshots/screenshot-13.png)

---

### Step 10 — Certificate Signing Request (CSR) & Self-Signed Certificate

Generated a Certificate Signing Request and created a self-signed SSL/TLS certificate:

![screenshot-14](screenshots/screenshot-14.png)

![screenshot-15](screenshots/screenshot-15.png)

![screenshot-16](screenshots/screenshot-16.png)

![screenshot-17](screenshots/screenshot-17.png)

![screenshot-18](screenshots/screenshot-18.png)

![screenshot-19](screenshots/screenshot-19.png)

---

### Step 11 — Certificate Verification

Verified the generated certificate and inspected its properties:

![screenshot-20](screenshots/screenshot-20.png)

![screenshot-21](screenshots/screenshot-21.png)

![screenshot-22](screenshots/screenshot-22.png)

![screenshot-23](screenshots/screenshot-23.png)

---

## Part B — Password Cracking with Hydra

### Step 1 — Brute-Force SSH with Hydra

Used **Hydra** to perform a dictionary-based brute-force attack against an SSH service running on localhost:

```bash
hydra -l test -P /usr/share/wordlists/rockyou.txt ssh://127.0.0.1
```

![screenshot-24](screenshots/screenshot-24.png)

**Results:**
- **Time to crack:** 14 minutes 8 seconds
- **Cracked credentials:** `login: test` / `password: ant`

---

### Step 2 — Wordlist-Based Attack

Ran a second cracking session using a targeted wordlist:

![screenshot-25](screenshots/screenshot-25.png)

**Results:**
- **Time to crack:** 9 minutes 10 seconds
- **Top cracked passwords found:** `123456`, `12345`, `123456789`, `password`, `iloveyou`

**Key insight:** The most commonly used passwords are cracked within minutes — reinforcing why password complexity policies and account lockout mechanisms are essential.

---

## Key Takeaways

- Random salts and IVs are fundamental to preventing pattern-based attacks on encrypted data
- 3072-bit RSA provides future-proof security meeting NIST post-2030 standards
- Digital signatures provide both integrity verification and non-repudiation
- Weak and commonly used passwords are cracked in minutes with dictionary attacks
- SSH services exposed to the internet must enforce key-based authentication and disable password login

---

## Disclaimer

All cryptographic operations and password cracking were performed in a controlled lab environment on systems owned by the tester. These techniques must only be used on systems you own or have explicit authorization to test.
