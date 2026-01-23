# Implementing Secure Data Exchange Using Cryptographic Techniques

## Platform
- Kali Purple Linux
- OpenSSL

## Problem Statement
Sensitive data exchanged over untrusted networks is vulnerable to interception,
tampering, and impersonation. This project demonstrates a secure data exchange
mechanism using cryptographic techniques to ensure confidentiality, integrity,
authentication, and non-repudiation.

## Objectives
- Implement symmetric encryption for data confidentiality
- Use asymmetric encryption for secure key exchange
- Apply digital signatures for integrity and non-repudiation
- Implement a Public Key Infrastructure (PKI)
- Establish secure communication using SSL/TLS

## Tools Used
- OpenSSL
- Kali Linux
- GitHub

## Project Structure
- `pki/` : Root CA, server, and client certificates and keys
- `screenshots/` : Evidence of implementation and testing
- `report/` : Final project report

## Implementation Summary
1. Created a Root Certificate Authority (CA)
2. Generated and signed server and client certificates
3. Encrypted data using AES (symmetric encryption)
4. Secured the AES key using RSA (asymmetric encryption)
5. Digitally signed encrypted data and verified integrity
6. Established mutual TLS (mTLS) communication

## Results
- Data confidentiality achieved using AES encryption
- Secure key exchange implemented using RSA
- Integrity and non-repudiation ensured using digital signatures
- Authentication and encrypted communication achieved using TLS

## Conclusion
This project successfully demonstrates secure data exchange using
industry-standard cryptographic techniques and PKI-based trust.
