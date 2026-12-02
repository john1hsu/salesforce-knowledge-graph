---
id: kt:apex-crypto-class
type: Feature
title: Crypto Class
aliases: [Apex Crypto class, System.Crypto, Apex cryptography methods]
domain: development
summary: >-
  The Apex System.Crypto class: built-in methods for hashing, HMACs, digital signatures, AES encryption and
  decryption, key and random-number generation, and JWE handling, used to protect data in transit and sign requests
  to external services.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-callouts, kt:json-web-token, kt:custom-metadata-types, kt:json-web-encryption]
relations:
  - {predicate: dependsOn, object: kt:certificate-and-key-management}
  - {predicate: contrastsWith, object: kt:shield-platform-encryption}
  - {predicate: consumedBy, object: kt:apex-callouts}
sources:
  - id: s1
    title: "Apex Reference Guide: Crypto Class"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_crypto.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Apex Developer Guide: Securing Your Data"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_crypto.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Encryption and Signature Techniques in Apex"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2021/12/encryption-and-signature-techniques-in-apex.html
    type: official-blog
    accessed: 2026-12-02
created: 2026-12-02
---

# Crypto Class

`Crypto` is a class in the Apex `System` namespace that exposes standard cryptographic algorithms to Apex code.[^s1] The Apex Developer Guide describes it as the way to create digests, message authentication codes (MACs) and signatures, and to encrypt and decrypt data, whether to protect content inside Salesforce or to integrate with external services such as Amazon Web Services.[^s2] It is aimed at data in transit and at application-level protocols; Salesforce points to Shield Platform Encryption for encryption at rest.[^s2][^s3]

## How it works

The methods fall into a few families, each delivering a different security property.[^s1][^s3]

- **Hashing**: `generateDigest` produces a one-way digest; the blog lists MD5, SHA1, SHA256 and SHA512 and recommends SHA512.[^s3]
- **MACs**: `generateMac` and `verifyHMac` use a shared secret, giving integrity plus authenticity; HMACSHA512 is the recommended variant.[^s1][^s3]
- **Signatures**: `sign`, `signWithCertificate`, `signXML` and `verify` cover RSA, RSA-SHA256/384/512 and ECDSA variants, including P1363-format ECDSA for JWT clients.[^s1]
- **Symmetric encryption**: `encrypt`, `decrypt` and their `WithManagedIV` versions support AES128, AES192 and AES256 in CBC mode, plus AES256-GCM.[^s1]
- **Keys and randomness**: `generateAesKey`, `generateKeyPair`, `getPrivateKey`, `getPublicKey`, `getRandomInteger` and `getRandomLong`.[^s1]
- **JWE**: overloads of `encrypt`, `decrypt` and `parseJwe` handle JSON Web Encryption tokens using ECDH-ES key agreement with AES key wrap.[^s1]

Inputs and outputs are `Blob` values, so code usually pairs `Crypto` with `EncodingUtil` for Base64 and URL encoding; the AWS example in the developer guide signs a timestamp with `generateMac`, Base64-encodes the MAC and URL-encodes it into a callout parameter.[^s2] Signing methods that take a certificate name read the key pair from a certificate stored in the org, while `sign` takes a raw private key that must be in PKCS #8 format.[^s1][^s3]

## Limits and gotchas

- CBC mode uses PKCS7 padding and needs a 16-byte IV that must never be reused; the managed-IV methods generate a random IV and prepend it to the ciphertext.[^s1][^s3]
- A receiving system must strip that 16-byte prefix (for GCM, a length byte and a 12-byte IV) before decrypting.[^s1][^s3]
- Encrypt and decrypt inputs are capped at 1,048,576 bytes (1 MB); decryption allows a little more for the IV header and padding.[^s1]
- Additional authenticated data is accepted only with the AES-GCM variants, and only 256-bit GCM is supported.[^s1]
- CBC is exposed to padding-oracle attacks; the reference recommends GCM or Encrypt-then-MAC, verifying the HMAC before decrypting.[^s1]
- Decrypting with a key of the wrong size raises a `SecurityException`, as the developer guide's unit test demonstrates.[^s2]
- HMAC keys must be under 4 KB, and the blog advises separate keys for encryption and for the MAC.[^s3]

## When to use it (and when not)

Use `Crypto` when the application itself must prove or protect something: signing requests to an external API, verifying webhook HMACs, exchanging encrypted payloads with a partner, or comparing secrets with `areEqualConstantTime` to avoid timing attacks.[^s3] Pick the strongest algorithm both sides support; signatures give non-repudiation but are slower than HMACs.[^s3]

It is not a substitute for platform encryption of stored fields. The developer guide notes that its samples would need stronger key security in production and refers readers to Shield Platform Encryption for that.[^s2] Keys you manage yourself should live in protected custom metadata or protected custom settings, or in a certificate used through `signWithCertificate`, never in plain code.[^s3]

## Connections

**Apex** is the parent: `Crypto` is one of its built-in system classes.[^s1] It is `consumedBy` **Apex callouts**, which use it to sign or encrypt outgoing requests, as in the AWS HMAC example.[^s2] It `dependsOn` **Certificate and Key Management** for certificate-based signing and verification.[^s1] It `contrastsWith` **Shield Platform Encryption**, which encrypts data at rest rather than giving code its own primitives.[^s2][^s3] Its signature and JWE methods relate it to **JSON Web Token** and **JSON Web Encryption** handling.[^s1] **Custom metadata types** in protected form are a recommended home for keys in managed packages.[^s3]

## Sources
[^s1]: Salesforce Developers, "Apex Reference Guide: Crypto Class". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_crypto.htm (accessed 2026-12-02)
[^s2]: Salesforce Developers, "Apex Developer Guide: Securing Your Data" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_crypto.htm (accessed 2026-12-02)
[^s3]: Alba Rivas, "Encryption and Signature Techniques in Apex", Salesforce Developers Blog, December 2021. https://developer.salesforce.com/blogs/2021/12/encryption-and-signature-techniques-in-apex.html (accessed 2026-12-02)
