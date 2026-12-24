# Python Cryptography Toolkit (CLI)

> A lightweight command-line learning project written in Python (`pycryptodome`) to demonstrate core cryptographic primitives: **Symmetric Encryption**, **AEAD**, **Asymmetric Encryption**, and **One-Way Hashing**.

[← Back to Profile](./profile.md) &nbsp;|&nbsp; **[Try Live Interactive Demo →](https://kluaykai.github.io/crypto-demo.html)**

---

## Overview

Built as a hands-on study project to understand how different cryptographic algorithms work in practice, how initialization vectors (IVs) / nonces prevent identical plaintexts from producing identical ciphertexts, and how authenticated encryption detects data tampering.

## Supported Algorithms

| Category | Algorithm | Key / Parameters | Key Concept Demonstrated |
| :--- | :--- | :--- | :--- |
| **Symmetric (Block)** | `AES-256-CBC` | 256-bit key, random 16-byte IV, PKCS7 padding | Random IV prevents pattern leakage across identical inputs |
| **Symmetric (Legacy)** | `3DES-CBC` | 192-bit key (parity-adjusted), random 8-byte IV | Understanding legacy block cipher structure |
| **AEAD** | `AES-256-GCM` | 256-bit key, random 12-byte nonce, 16-byte Tag | Confidentiality + Integrity (tampering triggers verification error) |
| **AEAD** | `ChaCha20-Poly1305` | 256-bit key, random 12-byte nonce, 16-byte Tag | Modern stream-based AEAD alternative to AES-GCM |
| **Asymmetric** | `RSA-2048` (`PKCS1_OAEP`) | 2048-bit keypair (PEM / Base64 DER) | Public key encrypts, private key decrypts |
| **One-Way Hash** | `SHA-256` | No key (irreversible) | Integrity checking / digest output in Hex & Base64 |

## Project Structure

```text
hour_of-code/
├── crypto_utils.py   # Shared algorithm specs, key derivation, CBC / AEAD / RSA helpers
├── encrypt.py        # CLI tool to encrypt text (Base64 output) or generate SHA-256 hash
└── decrypt.py        # CLI tool to decrypt Base64 ciphertext and verify AEAD tags
```

> **Security Note:** Generated key files (`*.pem`, especially `rsa_private.pem`) are kept **local only** and excluded via `.gitignore`—private keys should never be committed to a public repository.

## Quick Usage

### Install Dependency
```bash
pip install pycryptodome
```

### Encrypt or Hash a Message
```bash
python encrypt.py
```
Example workflow:
1. Choose an algorithm (e.g., `aes-gcm`, `chacha20`, `rsa2048`, or `sha256`).
2. Enter plaintext message and secret key (or public key path for RSA).
3. Copy the Base64 output (or Hex/Base64 digest for SHA-256).

### Decrypt & Verify Integrity
```bash
python decrypt.py
```
1. Choose the matching algorithm.
2. Paste the Base64 ciphertext and enter the secret key (or private key path for RSA).
3. For AEAD modes (`aes-gcm`, `chacha20`), modifying even 1 byte of the ciphertext causes tag verification to fail instead of returning corrupted data.

## Practical Use Cases & Key Takeaways (for Security / SOC)

- **Confidentiality vs. Integrity:** `AES-256-CBC` protects confidentiality, while `AES-256-GCM` and `ChaCha20-Poly1305` add an authentication tag that detects tampering.
- **Encryption vs. Hashing:** `SHA-256` is one-way (used for file integrity checks like `sha256sum` and verifying IOC file hashes in SOC triage), whereas encryption is reversible with the proper key.
- **Key Hygiene:** Never hardcode secret keys or commit `.pem` private keys to Git repositories.
