---
id: kt:harvest-now-decrypt-later
type: ExternalConcept
title: Harvest Now, Decrypt Later
aliases: [HNDL, store now decrypt later, SNDL, harvest-now-decrypt-later attack]
domain: security-and-sharing
summary: >-
  A threat in which an adversary records encrypted traffic or data today and stores it until a cryptographically
  relevant quantum computer can break the public-key key exchange that protected it. It makes long-lived sensitive
  data a present risk, drives NIST, NCSC and Europol advice to prioritise post-quantum key establishment, and is the
  stated reason Salesforce is rolling post-quantum cryptography across its services.
release: "Winter '27"
status: concept
broader: [kt:cryptography]
related: [kt:post-quantum-cryptography, kt:crypto-agility, kt:transport-layer-security, kt:data-classification, kt:threat-modeling]
relations:
  - {predicate: dependsOn, object: kt:forward-secrecy}
sources:
  - id: s1
    title: "NIST Report Provides Guidelines for Transition to Post-Quantum Cryptography Standards"
    publisher: NIST
    url: https://nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography
    type: standards-body
    accessed: 2026-12-19
  - id: s2
    title: "Timelines for migration to post-quantum cryptography"
    publisher: UK National Cyber Security Centre
    url: https://www.ncsc.gov.uk/guidance/pqc-migration-timelines?googsrc=ai-uk
    type: government
    accessed: 2026-12-19
  - id: s3
    title: "Harvest now, decrypt later"
    publisher: Europol
    url: https://www.europol.europa.eu/cms/sites/default/files/documents/Harvest-now-decrypt-later.pdf
    type: government
    accessed: 2026-12-19
  - id: s4
    title: "On the Practical Feasibility of Harvest-Now, Decrypt-Later Attacks"
    publisher: arXiv (Universidad Carlos III de Madrid)
    url: https://arxiv.org/pdf/2603.01091
    type: academic
    accessed: 2026-12-19
  - id: s5
    title: "Salesforce Post-Quantum Cryptography"
    publisher: Salesforce Compliance Site
    url: https://compliance.salesforce.com/en/documents/a00Kd00000z7HMjIAM
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# Harvest Now, Decrypt Later

**Harvest now, decrypt later** (HNDL) is an attack strategy in which an adversary intercepts and stores encrypted data today, intending to decrypt it once better computing power or cryptanalysis becomes available, above all a cryptographically relevant quantum computer.[^s3] NIST describes it as adversaries collecting sensitive data now to unlock when quantum technology matures, and warns that "today's encrypted data is already at risk."[^s1] The point that makes HNDL unusual is timing: the attacker does not need a quantum computer at the moment of capture, only storage and patience.[^s3]

## What is exposed

The target is public-key key establishment. Shor's algorithm would break RSA and elliptic-curve cryptography, so anyone holding a recorded handshake could later recover the session keys and read the traffic.[^s3] Europol lists captured TLS and SSH sessions (including their handshakes), OpenPGP-encrypted files, email and backups as harvestable material.[^s3] Symmetric ciphers are weakened by Grover's algorithm but not fundamentally broken, which is why Europol suggests AES-256 where possible rather than a wholesale replacement.[^s3]

Forward secrecy changes the blast radius but not the quantum outcome. In TLS 1.2 with RSA key transport, one compromised server key decrypts every past session; ephemeral (EC)DHE in TLS 1.2 and all TLS 1.3 key exchanges limit an attacker to one session per break, but each session remains quantum-vulnerable.[^s3][^s4] A 2026 testbed study of TLS 1.2, TLS 1.3, QUIC and SSH reached the same split: forward-secret protocols resist classical HNDL but not quantum HNDL, and TLS 1.3 0-RTT data lacks forward secrecy.[^s4]

## Who is at risk: the shelf-life test

HNDL matters most for data that must stay secret for a long time. Europol rates the risk high for governments and policymakers and medium to high for companies, pointing at government communications, health records, intellectual property and law-enforcement files.[^s3] The arXiv study formalises this with Mosca's inequality, x + y > z: if a record's required secrecy (x) plus the time to migrate (y) exceeds the time until a quantum computer exists (z), traffic captured today will eventually be exposed.[^s4] It cites retention needs of 25 to 50 years for healthcare records and more than 25 years for classified data, against expert estimates that place Q-Day between 2030 and 2040.[^s4] It also argues the attack is economically realistic, concluding that keeping intercepted traffic is "economically trivial" for a well-funded actor.[^s4]

## Mitigation and deadlines

Only post-quantum cryptography removes the underlying weakness; rekeying, larger parameters or Encrypted Client Hello merely raise the attacker's cost.[^s4] NIST's October 2026 release on NIST IR 8547 tells organisations to move long-lived sensitive data to ML-KEM (FIPS 203) key establishment first, and notes hybrid classical-plus-PQC schemes as a more conservative option that costs more compute.[^s1] It reports federal deadlines of 2030 for key establishment and 2031 for signatures on high-value systems, within an overall 2035 target.[^s1]

The UK NCSC sets three milestones: finish discovery and an initial plan by 2028, migrate the highest-priority systems by 2031, and complete migration by 2035.[^s2] It asks organisations to record the expected lifetime of data in their inventory, to prioritise systems handling sensitive business and personal data, and to test that systems really negotiate PQC instead of silently falling back.[^s2] Europol adds near-term hygiene: move to TLS 1.3 and SSH2, disable legacy protocols, enforce forward secrecy, minimise and delete data that need not be kept, and adopt hybrid key exchange as it becomes available.[^s3]

## On Salesforce

Salesforce's compliance site publishes a Post-Quantum Cryptography document whose summary says Q-Day is probably years away but that Salesforce is acting now to prevent HNDL attacks.[^s5] It lists B2C Commerce, Data 360 and Salesforce Services (Sales, Service, Platform and Industries) in first-party data centres and on Hyperforce as in scope; the detailed document requires a login.[^s5]

For practitioners, the platform side is Salesforce's job, but HNDL exposure also lives in the customer's integrations:

- Middleware and API clients that still negotiate TLS 1.2 or lack hybrid groups will keep producing quantum-vulnerable recordings of Salesforce traffic.[^s3][^s5]
- Data classification should record secrecy lifetime, so that long-lived records (health, financial, regulated) drive which integrations are migrated first.[^s2][^s4]
- Confirming that a connection actually uses PQC, rather than assuming it, is part of the migration evidence.[^s2]

## Connections

- **broader → `kt:cryptography`**: HNDL is an attack on public-key key establishment in today's cryptography.[^s3]
- **related → `kt:post-quantum-cryptography`**: PQC key establishment is the only fundamental defence, and Salesforce frames its PQC programme around HNDL.[^s4][^s5]
- **related → `kt:crypto-agility`**: the ability to swap algorithms quickly shortens the migration time (y) in Mosca's inequality.[^s2][^s4]
- **related → `kt:transport-layer-security`**: recorded TLS handshakes are the main harvested material, and TLS 1.3 with hybrid groups is the first fix.[^s3]
- **related → `kt:data-classification`**: secrecy lifetime decides which data is exposed and what to migrate first.[^s2]
- **dependsOn → `kt:forward-secrecy`**: whether one key break exposes one session or all of them depends on forward secrecy.[^s3][^s4]
- **related → `kt:threat-modeling`**: HNDL is a delayed, capture-first threat that threat models need to include for long-lived data.[^s1][^s3]

## Sources
[^s1]: NIST, "NIST Report Provides Guidelines for Transition to Post-Quantum Cryptography Standards". https://nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography (accessed 2026-12-19)
[^s2]: UK National Cyber Security Centre, "Timelines for migration to post-quantum cryptography". https://www.ncsc.gov.uk/guidance/pqc-migration-timelines?googsrc=ai-uk (accessed 2026-12-19)
[^s3]: Europol, "Harvest now, decrypt later". https://www.europol.europa.eu/cms/sites/default/files/documents/Harvest-now-decrypt-later.pdf (accessed 2026-12-19)
[^s4]: Blanco-Romero et al., "On the Practical Feasibility of Harvest-Now, Decrypt-Later Attacks", arXiv. https://arxiv.org/pdf/2603.01091 (accessed 2026-12-19)
[^s5]: Salesforce Compliance Site, "Salesforce Post-Quantum Cryptography". https://compliance.salesforce.com/en/documents/a00Kd00000z7HMjIAM (accessed 2026-12-19)
