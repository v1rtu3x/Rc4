# RC4

> **Educational / maintenance status.** This repository is a small C implementation and example for studying RC4's KSA/PRGA flow. It is not a production cryptographic library and should not be used to protect data.

A simple implementation of the RC4 (Rivest Cipher 4) stream cipher.

## Overview

RC4 is a symmetric stream cipher designed by Ron Rivest. It generates a pseudorandom keystream that is XORed with plaintext to produce ciphertext. The same operation is used for decryption.

This repository provides a minimal and easy-to-understand RC4 implementation for educational and experimental purposes.

## Features

- RC4 Key Scheduling Algorithm (KSA)
- RC4 Pseudo-Random Generation Algorithm (PRGA)
- Encryption and decryption support
- Lightweight and dependency-free

## How It Works

1. **Key Scheduling Algorithm (KSA)**  
   Initializes a 256-byte state array using the provided key.

2. **Pseudo-Random Generation Algorithm (PRGA)**  
   Generates the keystream byte-by-byte from the internal state.

3. **Encryption / Decryption**  
   Each byte of plaintext or ciphertext is XORed with the generated keystream.

Since RC4 is symmetric, the same function is used for both encryption and decryption.

## Usage

### Clone the repository

```bash
git clone https://github.com/v1rtu3x/Rc4.git
cd Rc4
```

### Build the library and example

The repository's `Makefile` builds the shared object `rc4.so` and the executable example:

```bash
make
./example
```

The example in `example.c` initializes RC4 with the literal key `Socrates`, encrypts the sample string `I only know I know Nothing.`, initializes a fresh state, and decrypts it again. It demonstrates the symmetric API; matching plaintext is not a security result.

Remove generated build outputs with:

```bash
make clean
```

### Security Notice

RC4 is cryptographically insecure because of its keystream biases and other known weaknesses. This implementation has no authenticated format, nonce handling, key derivation, or misuse resistance. Use it only for learning and experimentation; choose a reviewed modern authenticated-encryption construction for real systems.
