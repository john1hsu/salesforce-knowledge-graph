---
id: kt:crypto-agility
type: ExternalConcept
title: Crypto Agility
aliases: [cryptographic agility, crypto-agility, algorithm agility]
domain: security-and-sharing
summary: >-
  The set of capabilities that let an organization replace and adapt cryptographic algorithms in its protocols,
  applications, software, hardware and infrastructure without breaking security or operations. NIST treats it as
  the prerequisite for migrating to post-quantum cryptography and for every algorithm transition after it.
release: "Winter '27"
status: concept
broader: [kt:cryptography]
related: [kt:post-quantum-cryptography, kt:transport-layer-security, kt:certificate-and-key-management, kt:fips-140-3, kt:zero-trust-architecture]
relations:
  - {predicate: mitigates, object: kt:harvest-now-decrypt-later}
  - {predicate: dependsOn, object: kt:cryptographic-inventory}
sources:
  - id: s1
    title: "CSWP 39 upd1: Considerations for Achieving Crypto Agility: Strategies and Practices"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final
    type: standards-body
    accessed: 2026-12-19
  - id: s2
    title: "NIST CSWP 39: Considerations for Achieving Crypto Agility (December 2025 edition, PDF)"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.39.pdf
    type: standards-body
    accessed: 2026-12-19
  - id: s3
    title: "NIST Publishes CSWP 39: Considerations for Achieving Crypto Agility"
    publisher: NIST
    url: https://nist.gov/news-events/news/2025/12/nist-publishes-cswp-39-considerations-achieving-crypto-agility
    type: standards-body
    accessed: 2026-12-19
  - id: s4
    title: "CISA, NSA and NIST Publish New Resource for Migrating to Post-Quantum Cryptography"
    publisher: CISA
    url: https://cisa.gov/news-events/news/cisa-nsa-and-nist-publish-new-resource-migrating-post-quantum-cryptography
    type: government
    accessed: 2026-12-19
  - id: s5
    title: "Salesforce Recommends Transitioning from RSA Key Exchanges to TLS 1.3"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/rsa-key-exchange/
    type: official-blog
    accessed: 2026-12-19
  - id: s6
    title: "Salesforce Post-Quantum Cryptography (Salesforce Compliance Site)"
    publisher: Salesforce
    url: https://compliance.salesforce.com/en/documents/a00Kd00000z7HMjIAM
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# Crypto Agility

Crypto agility (also called cryptographic agility) is the ability to swap one cryptographic algorithm for another, and to adapt how algorithms are used, across protocols, applications, software, hardware, firmware and infrastructure while keeping systems secure and running. NIST defines it as "the capabilities needed to replace and adapt cryptographic algorithms."[^s1] NIST first published its guidance as Cybersecurity White Paper (CSWP) 39 on December 19, 2025, and released an updated final version, CSWP 39upd1, on June 29, 2026.[^s1][^s3]

## Why it matters

Algorithm transitions are slow and painful when systems are built around one fixed algorithm. NIST's paper uses history to make the point. DES was followed by Triple DES and then AES in 2001, yet Triple DES was only disallowed in 2024, so that move took 23 years.[^s2] SHA-1 was shown to be weaker than intended in 2005, and NIST now wants a complete move away from it by the end of 2030.[^s2] The minimum RSA key size rose from 1024 to 2048 bits, which forced device replacements where key sizes were hard-coded.[^s2]

Post-quantum cryptography (PQC) is the largest transition so far, because every public-key algorithm must be replaced, and the new signatures and keys are much larger (an ML-DSA signature is 2,420 bytes).[^s2] NIST stresses that PQC will not be the last such change, so agility is a lasting design goal, not a one-off project.[^s2] CISA, NSA and NIST have jointly urged organizations to start planning the PQC migration early by building a quantum-readiness roadmap, preparing a cryptographic inventory and engaging their technology vendors.[^s4]

## How it is achieved

NIST describes several building blocks:[^s2]

- **Abstraction through APIs.** Cryptographic libraries and APIs separate application code from algorithm implementations, so an algorithm can change with few code edits.[^s2]
- **Negotiable protocols.** Agility is easier when protocols carry algorithm or cipher-suite identifiers, as TLS 1.3 does; negotiation must be integrity-protected to stop downgrade attacks.[^s2]
- **Policy by configuration.** Administrators should be able to disallow an algorithm with a setting, using mandatory-to-implement and disallowed-algorithm lists.[^s2]
- **Inventory and discovery.** Organizations need to know where each algorithm and key length is used, ideally through automated discovery tools.[^s2][^s4]
- **Hybrid schemes.** Pairing a traditional algorithm with a PQC one (for example ECDH with ML-KEM) keeps security if either holds, at the cost of complexity and a possible second transition later.[^s2]

The paper frames the work as a repeating cycle of governance, inventory, tooling, risk-based prioritization and implementation, with compensating controls such as zero trust for assets that cannot migrate.[^s2]

## Trade-offs and gotchas

Agility is not free. Every extra algorithm option enlarges the attack surface and the test matrix, and cipher-suite identifiers can multiply combinations quickly.[^s2] Fixed-function hardware often cannot be upgraded without replacing chips, and larger PQC artifacts strain protocols and bandwidth.[^s2] Operators are often reluctant to remove disallowed algorithms from servers for fear of breaking clients, and long-lived certificate authority certificates slow transitions.[^s2]

## Crypto agility on Salesforce

For Salesforce customers, the platform side is handled by Salesforce, but integrations must keep pace. Salesforce has recommended moving away from RSA key exchange toward ECDHE cipher suites and TLS 1.3, advising customers to check Login History for older TLS 1.2 connections and to test changes in a sandbox first.[^s5] The same post notes that NIST favours TLS 1.3 partly because it can support post-quantum cryptography.[^s5] Salesforce publishes a post-quantum cryptography document on its compliance site covering Commerce Cloud, Data 360 and core Salesforce services, framed around preventing "Harvest Now, Decrypt Later" attacks.[^s6] Middleware, client libraries and on-premises systems that call Salesforce APIs are where hard-coded algorithms usually hide, so they belong in the cryptographic inventory.[^s4][^s5]

## Connections

- **broader → `kt:cryptography`**: crypto agility is a design property of cryptographic systems, not a separate discipline.[^s1]
- **related → `kt:post-quantum-cryptography`**: the PQC migration is the transition that makes agility urgent.[^s2][^s4]
- **related → `kt:transport-layer-security`**: TLS cipher-suite negotiation is NIST's main example of protocol-level agility.[^s2][^s5]
- **related → `kt:certificate-and-key-management`, `kt:fips-140-3`**: key lifetimes, certificate chains and validated modules constrain how fast algorithms can change.[^s2]
- **related → `kt:zero-trust-architecture`**: a compensating control for assets that cannot be migrated.[^s2]
- **mitigates → `kt:harvest-now-decrypt-later`**: agile systems can adopt quantum-resistant key exchange before recorded traffic becomes decryptable.[^s6]
- **dependsOn → `kt:cryptographic-inventory`**: you cannot replace algorithms you have not found.[^s4]

## Sources

[^s1]: NIST CSRC, "CSWP 39 upd1: Considerations for Achieving Crypto Agility: Strategies and Practices". https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final (accessed 2026-12-19)
[^s2]: NIST, "NIST CSWP 39: Considerations for Achieving Crypto Agility" (December 2025 edition, since superseded by upd1). https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.39.pdf (accessed 2026-12-19)
[^s3]: NIST, "NIST Publishes CSWP 39: Considerations for Achieving Crypto Agility". https://nist.gov/news-events/news/2025/12/nist-publishes-cswp-39-considerations-achieving-crypto-agility (accessed 2026-12-19)
[^s4]: CISA, "CISA, NSA and NIST Publish New Resource for Migrating to Post-Quantum Cryptography". https://cisa.gov/news-events/news/cisa-nsa-and-nist-publish-new-resource-migrating-post-quantum-cryptography (accessed 2026-12-19)
[^s5]: Salesforce, "Salesforce Recommends Transitioning from RSA Key Exchanges to TLS 1.3". https://www.salesforce.com/blog/rsa-key-exchange/ (accessed 2026-12-19)
[^s6]: Salesforce Compliance Site, "Salesforce Post-Quantum Cryptography". https://compliance.salesforce.com/en/documents/a00Kd00000z7HMjIAM (accessed 2026-12-19)
