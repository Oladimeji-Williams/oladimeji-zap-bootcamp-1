# Universal Crypto Foundations — Wallets, Signing & Verification

## Overview
This project demonstrates **wallet generation**, **message signing**, and **signature verification** across three major blockchain ecosystems:

- **EVM (Ethereum-compatible chains)**
- **TRON**
- **Solana**

The goal is to prove clear understanding of **cryptographic signing**, not transactions or smart contracts.  
All examples use the **same message** to make differences explicit and explainable.

---

## Message Used
"I understand cryptographic signing"

Using the same message across chains ensures that any differences observed come from the **cryptographic systems**, not the input.

---

## Project Structure

universal-crypto-foundations/
│
├── constants.js
├── evm/
│ ├── generateWallet.js
│ ├── signMessage.js
│ └── verifySignature.js
│
├── tron/
│ ├── generateWallet.js
│ ├── signMessage.js
│ └── verifySignature.js
│
└── solana/
├── generateWallet.js
├── signMessage.js
└── verifySignature.js


Each chain is isolated to clearly show similarities and differences.

---

## Wallet Generation

### EVM
- Uses **secp256k1 (ECDSA)**
- Wallet is derived from a private key
- Address is derived from the public key

Library used: `ethers`

### TRON
- Also uses **secp256k1 (ECDSA)**
- Cryptographically similar to EVM
- Different address format and encoding (Base58)

Library used: `tronweb`

### Solana
- Uses **Ed25519**
- Wallet is a keypair (public key + secret key)
- No address recovery from signatures

Library used: `@solana/web3.js`

---

## Message Signing

### What signing means
Signing proves **ownership of a private key** without revealing it.

Steps (conceptually):
1. Message is converted to bytes
2. Message is hashed (chain-specific rules)
3. Hash is signed using the private key
4. Output is a cryptographic signature

---

### EVM & TRON Signing
- Both use **ECDSA over secp256k1**
- Signatures contain enough information to **recover the public key**

This enables **signature recovery** during verification.

---

### Solana Signing
- Uses **Ed25519**
- Signature does **not** support public key recovery
- Verification requires the public key explicitly

---

## Signature Verification

### EVM Verification
- Recovers the signer’s address from the signature and message
- Verification succeeds if recovered address matches the signer

Key point:
> EVM chains support public key recovery from signatures.

### TRON Verification
- Similar cryptography to EVM
- Verification checks signature validity against a provided address

Key point:
> Same curve as EVM, different tooling and address format.

### Solana Verification
- Verifies signature using:
  - message bytes
  - signature
  - public key

Key point:
> Ed25519 does not support signature recovery.

---

## Key Differences Summary

| Feature              | EVM           | TRON          | Solana        |
|---------------------|---------------|---------------|---------------|
| Curve               | secp256k1     | secp256k1     | Ed25519       |
| Signature Recovery  | Yes           | Yes           | No            |
| Address Format      | Hex           | Base58        | Base58        |
| Verification Needs  | Signature     | Signature + Address | Signature + Public Key |

---

## How to Run

Install dependencies:
```bash
npm install

node evm/signMessage.js
node tron/verifySignature.js
node solana/signMessage.js
