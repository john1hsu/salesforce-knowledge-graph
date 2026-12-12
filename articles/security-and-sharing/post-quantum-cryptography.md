---
id: kt:post-quantum-cryptography
type: ExternalConcept
title: Post-Quantum Cryptography
aliases: [PQC, quantum-resistant cryptography, quantum-safe cryptography, post-quantum encryption]
domain: security-and-sharing
summary: >-
  Public-key algorithms designed to stay secure against attackers with large quantum computers, standardized by
  NIST as ML-KEM (FIPS 203), ML-DSA (FIPS 204) and SLH-DSA (FIPS 205), with HQC and a FALCON-based signature to
  follow. NIST plans to deprecate quantum-vulnerable RSA and elliptic-curve schemes after 2030 and disallow them
  after 2035, and Salesforce is rolling PQC out across its services to counter harvest-now-decrypt-later attacks.
release: "Winter '27"
status: concept
broader: [kt:cryptography]
related: [kt:transport-layer-security, kt:fips-140-3, kt:certificate-and-key-management, kt:crypto-agility]
relations:
  - {predicate: mitigates, object: kt:harvest-now-decrypt-later}
  - {predicate: consumedBy, object: kt:data-cloud}
  - {predicate: consumedBy, object: kt:b2c-commerce}
  - {predicate: consumedBy, object: kt:hyperforce}
sources:
  - id: s1
    title: "Selected Algorithms (Post-Quantum Cryptography Standardization)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/selected-algorithms
    type: standards-body
    accessed: 2026-12-12
  - id: s2
    title: "NIST IR 8547: Transition to Post-Quantum Cryptography Standards"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf
    type: standards-body
    accessed: 2026-12-12
  - id: s3
    title: "NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption"
    publisher: NIST
    url: https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption
    type: standards-body
    accessed: 2026-12-12
  - id: s4
    title: "RFC 9954: Hybrid Key Exchange in TLS 1.3"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc9954
    type: standards-body
    accessed: 2026-12-12
  - id: s5
    title: "Salesforce Post-Quantum Cryptography"
    publisher: Salesforce Compliance Site
    url: https://compliance.salesforce.com/en/documents/a00Kd00000z7HMjIAM
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# Post-Quantum Cryptography

Post-quantum cryptography (PQC) is the family of public-key algorithms built to resist attack by a large, cryptographically relevant quantum computer. Today's key establishment and signature schemes (RSA, Diffie-Hellman, ECDH, ECDSA and EdDSA) rest on factoring and discrete-logarithm problems that such a machine could solve; NIST therefore calls them quantum-vulnerable and is replacing them with schemes based on other mathematics.[^s2] Symmetric algorithms such as AES and hash functions are much less affected, so the migration is mainly about key exchange and digital signatures.[^s2] For Salesforce practitioners PQC is mostly something the platform adopts underneath them, but it shapes integration endpoints, key-management choices and compliance answers.

## The standards

NIST ran a multi-year public competition and selected algorithms in 2022 and 2025.[^s1]

- **ML-KEM** (from CRYSTALS-Kyber), FIPS 203: the general-purpose key encapsulation mechanism (KEM) for establishing shared keys.[^s1][^s2]
- **ML-DSA** (from CRYSTALS-Dilithium), FIPS 204: the primary lattice-based digital signature scheme.[^s1][^s2]
- **SLH-DSA** (from SPHINCS+), FIPS 205: a hash-based signature scheme that serves as a backup resting on different assumptions.[^s1][^s2]
- **FALCON** (a signature) and **HQC** (a KEM) are selected, with their FIPS standards still under development.[^s1][^s2]

HQC was chosen in March 2025 as a backup to ML-KEM. It uses error-correcting codes instead of structured lattices, so a flaw found in one would not break the other; NIST still recommends ML-KEM for general encryption and expected to finalize HQC in 2027.[^s3]

## Why migrate now

The main urgency comes from **harvest now, decrypt later**: an adversary can record encrypted traffic today and decrypt it once a quantum computer exists, so data that must stay confidential for years is already at risk.[^s2] Signatures are not exposed to that attack, but NIST still treats their transition as urgent because replacing signing infrastructure takes a long time.[^s2]

NIST IR 8547 (October 2026) sets the timeline. NIST will deprecate quantum-vulnerable public-key cryptography after 2030 and disallow it under NIST standards after 2035; this applies to RSA, ECDSA and finite-field and elliptic-curve Diffie-Hellman at 112 bits of classical strength or more, and to EdDSA at 128 bits or more.[^s2] The earlier plan in SP 800-57 had projected disallowing 112-bit public-key schemes on January 1, 2031, and NIST's 112-bit symmetric standards will be disallowed in 2030.[^s2] The report also notes U.S. federal deadlines requiring PQC for key establishment by the end of 2030 and for signatures by the end of 2031.[^s2]

## Hybrid deployment

Most early deployments are **hybrid**: they run a classical and a post-quantum algorithm together so the result stays secure while either one holds. RFC 9954 (July 2026, Informational) defines this for TLS 1.3. Each hybrid is a new named group; the client and server send concatenated key shares, and the concatenated shared secrets replace the usual (EC)DHE secret in the key schedule.[^s4] The rationale is to gain quantum resistance early while keeping classical security, hedging against doubts about new algorithms and meeting rules that still require classical ones.[^s4] NIST describes hybrids as usually temporary and adding complexity, but will accommodate hybrid key establishment in FIPS 140 validation when one component is approved.[^s2]

## On Salesforce

Salesforce publishes a Post-Quantum Cryptography document on its compliance site. Its public summary says Q-Day is probably years away but that Salesforce is acting now against harvest-now-decrypt-later attacks, and it lists B2C Commerce, Data 360 and Salesforce Services, in both first-party and Hyperforce infrastructure, as in scope.[^s5] The full document, with algorithm and timeline detail, requires a login to download.[^s5]

Practical gotchas:

- Integration clients and middleware that call Salesforce must eventually support the hybrid TLS groups Salesforce enables; older TLS stacks will fall back to classical key exchange.[^s4][^s5]
- Post-quantum keys and ciphertexts are larger than elliptic-curve ones, though RFC 9954 notes that ML-KEM values fit within TLS size limits.[^s4]
- Customer-managed artifacts, such as RSA certificates for JWT bearer flows or signing keys in Apex code, sit on the customer side of the migration and fall under the NIST 2030/2035 timeline.[^s2]

## Connections

- **broader → `kt:cryptography`**: PQC is the next generation of the public-key part of cryptography.[^s2]
- **mitigates → `kt:harvest-now-decrypt-later`**: quantum-resistant key establishment is the defence against recorded traffic being decrypted later.[^s2][^s5]
- **consumedBy → `kt:data-cloud`, `kt:b2c-commerce`, `kt:hyperforce`**: Salesforce lists Data 360, B2C Commerce and Hyperforce-hosted services in its PQC programme.[^s5]
- **related → `kt:transport-layer-security`**: hybrid key exchange in TLS 1.3 is the first place most systems adopt PQC.[^s4]
- **related → `kt:fips-140-3`**: validated modules must implement FIPS 203–205, and hybrids are accommodated in validation.[^s2]
- **related → `kt:certificate-and-key-management`, `kt:crypto-agility`**: NIST says the transition needs long-term cryptographic agility, the ability to swap algorithms and keys without redesign.[^s2]

## Sources
[^s1]: NIST Computer Security Resource Center, "Selected Algorithms (Post-Quantum Cryptography Standardization)". https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/selected-algorithms (accessed 2026-12-12)
[^s2]: NIST, "NIST IR 8547: Transition to Post-Quantum Cryptography Standards". https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (accessed 2026-12-12)
[^s3]: NIST, "NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption". https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption (accessed 2026-12-12)
[^s4]: IETF / RFC Editor, "RFC 9954: Hybrid Key Exchange in TLS 1.3". https://www.rfc-editor.org/rfc/rfc9954 (accessed 2026-12-12)
[^s5]: Salesforce Compliance Site, "Salesforce Post-Quantum Cryptography". https://compliance.salesforce.com/en/documents/a00Kd00000z7HMjIAM (accessed 2026-12-12)
