# Secure-Coding-Midterm

Hashes a message with SHA-256, encrypts it with AES, decrypts it, and verifies integrity by comparing hashes.

## Confidentiality, Integrity, and Availability

**Confidentiality**: AES encryption keeps the message secret. Only someone with the correct password can decrypt it.

**Integrity**: SHA-256 hash comparison verifies the message wasn't changed during encryption/decryption.

**Availability**: The program runs and handles wrong passwords without crashing.

## Entropy and Key Generation

**Entropy**: Random salt is generated each time so the same password produces different encryption keys.

**Key Generation**: PBKDF2 combines the password and salt through 100,000 SHA-256 iterations to create a strong encryption key that's hard to crack.