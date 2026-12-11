---
id: kt:cryptography
type: ExternalConcept
title: Cryptography
aliases: [cryptographic mechanisms, applied cryptography]
domain: security-and-sharing
summary: >-
  The discipline of protecting information with keyed mathematical algorithms (hash functions, symmetric-key and
  asymmetric-key algorithms) to provide confidentiality, integrity, source authentication and non-repudiation. On
  Salesforce it underpins TLS, Shield Platform Encryption and the Apex Crypto class.
release: "Winter '27"
status: concept
broader: [kt:information-security]
related: [kt:transport-layer-security, kt:certificate-and-key-management, kt:fips-140-3, kt:post-quantum-cryptography]
relations:
  - {predicate: consumedBy, object: kt:shield-platform-encryption}
  - {predicate: consumedBy, object: kt:apex-crypto-class}
  - {predicate: consumedBy, object: kt:json-web-signature}
  - {predicate: mitigates, object: kt:man-in-the-middle-attack}
sources:
  - id: s1
    title: "SP 800-175B Rev. 1: Guideline for Using Cryptographic Standards in the Federal Government: Cryptographic Mechanisms"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-175Br1.pdf
    type: standards-body
    accessed: 2026-12-11
  - id: s2
    title: "Glossary: encryption"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/encryption
    type: standards-body
    accessed: 2026-12-11
  - id: s3
    title: "NIST Releases First 3 Finalized Post-Quantum Encryption Standards"
    publisher: NIST
    url: https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
    type: standards-body
    accessed: 2026-12-11
  - id: s4
    title: "Crypto Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_crypto.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s5
    title: "Get Started with Shield Platform Encryption"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/spe_admins/spe_admins_get_started
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Cryptography

Cryptography is the discipline of protecting information with algorithms and secret keys. NIST describes it as the principles, means and methods for providing information security, and lists the services it delivers: confidentiality, identity authentication, data integrity authentication, source authentication, and support for non-repudiation.[^s1] Encryption, its best-known use, is the process of turning plaintext into ciphertext with a cryptographic algorithm for security or privacy.[^s2] In the Salesforce ecosystem practitioners rarely implement algorithms themselves; they choose and configure platform features that apply them, so the useful skill is knowing which mechanism provides which guarantee and where the keys live.

## How it works

NIST groups approved algorithms into three families.[^s1]

- **Hash functions** (SHA-2, SHA-3) turn any input into a fixed-size digest, used for integrity checks and inside other schemes.[^s1]
- **Symmetric-key algorithms** such as AES use one shared secret key to encrypt and decrypt; HMAC uses a shared key to authenticate data.[^s1]
- **Asymmetric-key algorithms** such as RSA and ECDSA use a public/private key pair for digital signatures and key establishment.[^s1]

Each algorithm and key size offers a **security strength** measured in bits; NIST's approved strengths are 112, 128, 192 and 256 bits, and 80-bit strength is no longer acceptable for protecting data.[^s1] Strength alone is not enough. NIST stresses that the protection rests on keeping the key secret, so it treats **key management**, covering the handling of keys across their whole life cycle (generation, storage, rotation, compromise response and transition to newer algorithms), as a core part of any design.[^s1]

## Cryptography on Salesforce

Salesforce exposes these primitives at several layers:

- **In transit**: NIST's guidance covers protecting data in transit as well as at rest; on Salesforce that job falls to TLS.[^s1]
- **At rest**: Shield Platform Encryption offers 256-bit encryption strength and derives data encryption keys from key components with a key derivation function; derived keys are never stored in plaintext on disk.[^s5]
- **In code**: the Apex Crypto class creates digests, message authentication codes and signatures, and encrypts and decrypts data.[^s4]

Shield shows a classic cryptographic trade-off. Probabilistic encryption uses a random initialization vector (IV), so the same plaintext yields different ciphertext each time; deterministic encryption uses a static IV per field so equal values can still be filtered and matched, at some cost to security. Trailhead recommends starting with probabilistic.[^s5] Customers who need control of key material can bring their own keys (BYOK), use Cache-Only Keys, or connect an external key management service, all of which require AES-256 keys.[^s5]

## Limits and gotchas

- The Apex Crypto class supports AES-128, AES-192 and AES-256 in CBC mode, and AES-256 only in GCM mode.[^s4]
- Each Apex encrypt or decrypt call is capped at 1,048,576 bytes of data.[^s4]
- Salesforce warns that CBC with PKCS7 padding is open to padding-oracle attacks; use GCM or encrypt-then-MAC with a separate HMAC key.[^s4]
- `encryptWithManagedIV` lets Salesforce generate the IV, avoiding the common mistake of reusing a hard-coded IV.[^s4]
- Shield tenant secrets, root keys and data encryption keys can be rotated as often as every 24 hours, so rotation is policy, not a technical limit.[^s5]

Apex still offers older digests such as MD5 and SHA-1 for interoperability with external systems; for new designs, prefer the SHA-2 or SHA-3 families that NIST approves.[^s1][^s4]

## Post-quantum transition

Large quantum computers could break today's public-key algorithms. In August 2024 NIST finalized FIPS 203 (ML-KEM, for general encryption via key encapsulation), FIPS 204 (ML-DSA, digital signatures) and FIPS 205 (SLH-DSA, a backup signature scheme on different mathematics), and urged administrators to begin transitioning now.[^s3] For architects this makes **crypto-agility**, the ability to swap algorithms and key lengths without redesign, a practical requirement, which NIST's key-management guidance already anticipates.[^s1][^s3]

## Connections

- **broader → `kt:information-security`**: cryptography is one of the main technical means of achieving confidentiality and integrity goals.[^s1]
- **consumedBy → `kt:shield-platform-encryption`, `kt:apex-crypto-class`, `kt:json-web-signature`**: Shield applies AES-256 at rest, the Crypto class exposes AES, HMAC and RSA/ECDSA signing to Apex, and JWT signing in Apex uses those signature algorithms.[^s4][^s5]
- **mitigates → `kt:man-in-the-middle-attack`**: authenticated key exchange and encryption, as in `kt:transport-layer-security`, stop interception and tampering in transit.[^s1]
- **related → `kt:certificate-and-key-management`, `kt:fips-140-3`**: key and certificate handling and validated cryptographic modules are where the key-management guidance becomes operational.[^s1]
- **related → `kt:post-quantum-cryptography`**: the successor algorithms for key establishment and signatures.[^s3]

## Sources
[^s1]: NIST, "SP 800-175B Rev. 1: Guideline for Using Cryptographic Standards in the Federal Government: Cryptographic Mechanisms". https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-175Br1.pdf (accessed 2026-12-11)
[^s2]: NIST Computer Security Resource Center, "Glossary: encryption". https://csrc.nist.gov/glossary/term/encryption (accessed 2026-12-11)
[^s3]: NIST, "NIST Releases First 3 Finalized Post-Quantum Encryption Standards". https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (accessed 2026-12-11)
[^s4]: Salesforce Developers, "Crypto Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_crypto.htm (accessed 2026-12-11)
[^s5]: Trailhead, "Get Started with Shield Platform Encryption". https://trailhead.salesforce.com/content/learn/modules/spe_admins/spe_admins_get_started (accessed 2026-12-11)
