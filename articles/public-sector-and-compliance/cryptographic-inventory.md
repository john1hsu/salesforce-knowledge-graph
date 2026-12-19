---
id: kt:cryptographic-inventory
type: ExternalConcept
title: Cryptographic Inventory
aliases: [cryptography inventory, inventory of cryptographic systems, cryptographic discovery and inventory, PQC inventory, quantum-vulnerable systems inventory]
domain: public-sector-and-compliance
summary: >-
  A maintained record of where an organization uses cryptography (which algorithms, key lengths, services, software,
  hosting and data lifetimes), built to find the systems a cryptographically relevant quantum computer could break.
  US law and OMB memos require federal agencies to keep one as the first step of the post-quantum migration.
release: "Winter '27"
status: concept
broader: [kt:post-quantum-cryptography]
related: [kt:fisma, kt:fips-199, kt:continuous-monitoring, kt:transport-layer-security, kt:login-history]
relations:
  - {predicate: enables, object: kt:crypto-agility}
  - {predicate: mitigates, object: kt:harvest-now-decrypt-later}
sources:
  - id: s1
    title: "M-23-02, Migrating to Post-Quantum Cryptography"
    publisher: Office of Management and Budget (The White House)
    url: https://www.whitehouse.gov/wp-content/uploads/2022/11/M-23-02-M-Memo-on-Migrating-to-Post-Quantum-Cryptography.pdf
    type: government
    accessed: 2026-12-19
  - id: s2
    title: "6 U.S. Code § 1526 - Inventory of cryptographic systems; migration to post-quantum cryptography"
    publisher: Cornell Law School Legal Information Institute
    url: https://www.law.cornell.edu/uscode/text/6/1526
    type: academic
    accessed: 2026-12-19
  - id: s3
    title: "Strategy for Migrating to Automated Post-Quantum Cryptography Discovery and Inventory Tools"
    publisher: Cybersecurity and Infrastructure Security Agency (CISA)
    url: https://cisa.gov/sites/default/files/2024-09/Strategy-for-Migrating-to-Automated-PQC-Discovery-and-Inventory-Tools.pdf
    type: government
    accessed: 2026-12-19
  - id: s4
    title: "M-26-15, Execution of the Migration to Post-Quantum Cryptography"
    publisher: Office of Management and Budget (The White House)
    url: https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf
    type: government
    accessed: 2026-12-19
  - id: s5
    title: "Quantum-Readiness: Migration to Post-Quantum Cryptography"
    publisher: Cybersecurity and Infrastructure Security Agency (CISA)
    url: https://cisa.gov/resources-tools/resources/quantum-readiness-migration-post-quantum-cryptography
    type: government
    accessed: 2026-12-19
  - id: s6
    title: "Salesforce Recommends Transitioning from RSA Key Exchanges to TLS 1.3"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/rsa-key-exchange/
    type: official-blog
    accessed: 2026-12-19
created: 2026-12-19
---

# Cryptographic Inventory

A cryptographic inventory is a list of the places where an organization actually uses cryptography: which systems perform key exchange, encrypt connections or create digital signatures, with which algorithms and key lengths, in which software, and protecting data that must stay secret for how long. CISA defines the unit being counted, a cryptographic system, as an active implementation that provides one of those services.[^s3] The inventory exists because a future cryptographically relevant quantum computer (CRQC) could break today's public-key algorithms, and an organization cannot replace algorithms it has not found.[^s1] CISA, NSA and NIST put preparing a useful inventory alongside a quantum-readiness roadmap and talks with technology vendors as the early steps of migration.[^s5]

## The federal mandate

For US federal civilian agencies the inventory is a legal duty. The Quantum Computing Cybersecurity Preparedness Act of December 2022 told OMB to require each agency to keep a current inventory of IT that is vulnerable to decryption by quantum computers, and to report it to the OMB Director, the CISA Director and the National Cyber Director.[^s2] National security systems are outside the statute.[^s2] OMB memo M-23-02, issued in November 2022, set the first schedule: agencies were to submit an inventory to ONCD and CISA by May 4, 2023 and every year after that until 2035, and to name an inventory and migration lead within 30 days.[^s1] Each annual inventory is followed within 30 days by a funding assessment for the migration.[^s1]

M-23-02 focuses the inventory on high-impact systems, High Value Assets and any system an agency judges especially exposed to CRQC attacks, including systems whose data is expected to remain mission-sensitive in 2035.[^s1] That date reflects the risk that data captured today can be broken once a CRQC exists.[^s3] The memo's appendix lists the quantum-vulnerable algorithms to look for, including RSA, Diffie-Hellman, ECDH, ECDSA and DSA.[^s1]

In June 2026, OMB memo M-26-15 moved agencies from inventory to execution. It treats the inventory as the foundation of each agency's migration plan, puts inventory of HVAs and high-impact systems in the first phase (2026–2027), and asks for a dynamic, continuously updated inventory that feeds a Cryptographic Bill of Materials (CBOM).[^s4] Plans were due 120 days after the memo and must describe the methods and automated tools used for the inventory.[^s4]

## What an inventory records

M-23-02 lists the data agencies report for each system:[^s1]

- The system's FISMA identifier, its FIPS 199 impact level, and its HVA identifier if it has one.[^s1]
- Each quantum-vulnerable cryptographic system in active use, with its algorithm, the service it provides and its key or module length.[^s1]
- Whether the software is commercial, government or custom, the vendor, and the operating system and version.[^s1]
- Where it is hosted (on premises, commercial cloud, government cloud or hybrid) and the data's lifecycle, or "time to live".[^s1]

## Discovery: automated and manual

CISA's 2024 strategy splits the work. Automated cryptography discovery and inventory (ACDI) tools scan networks, file systems, databases and software packages to find encryption of data in transit and at rest, and can supply the algorithm, software and operating system fields.[^s3] The rest, such as impact level, HVA status and data lifetime, has to be entered by people.[^s3] CISA warns that cryptography embedded in custom or government-built software may not be discoverable with current tools, so agencies may have to ask vendors which algorithms and key lengths their products use.[^s3] That is why vendor engagement and supply-chain questions are part of the CISA, NSA and NIST guidance.[^s5]

## Salesforce context

For a Salesforce customer, the platform's own cryptography is Salesforce's to migrate, but the customer's side of each connection belongs in the inventory. Salesforce recommends moving from RSA key exchange to TLS 1.3, noting that NIST favours TLS 1.3 partly because it can support post-quantum cryptography.[^s6] The same post shows how to build a Login History list view of TLS 1.2 logins whose cipher suite lacks ECDHE, which surfaces the clients and integrations still using RSA key exchange.[^s6] It warns that turning off RSA key exchange can break the connections behind those logins, so they should be tested in a sandbox first.[^s6] Those integrations, middleware and client libraries are the entries an inventory needs to capture.

## Connections

A cryptographic inventory is the first concrete step of **post-quantum cryptography** migration, which is why it sits under that node.[^s1][^s4] It **enables crypto agility**: M-26-15 pairs the continuously updated inventory with a requirement that systems be cryptographically agile.[^s4] It **mitigates harvest-now-decrypt-later** risk by flagging long-lived sensitive data first.[^s1][^s3] It reuses **FISMA** system identifiers and **FIPS 199** impact levels as its keys, and M-26-15's call for a continuously updated record links it to **continuous monitoring**.[^s1][^s4] On the Salesforce side, **Login History** and **Transport Layer Security** settings are where customers find the RSA-based connections to record.[^s6]

## Sources

[^s1]: Office of Management and Budget, "M-23-02, Migrating to Post-Quantum Cryptography" (November 18, 2022). https://www.whitehouse.gov/wp-content/uploads/2022/11/M-23-02-M-Memo-on-Migrating-to-Post-Quantum-Cryptography.pdf (accessed 2026-12-19)
[^s2]: Cornell LII, "6 U.S. Code § 1526 - Inventory of cryptographic systems; migration to post-quantum cryptography". https://www.law.cornell.edu/uscode/text/6/1526 (accessed 2026-12-19)
[^s3]: CISA, "Strategy for Migrating to Automated Post-Quantum Cryptography Discovery and Inventory Tools" (August 2024). https://cisa.gov/sites/default/files/2024-09/Strategy-for-Migrating-to-Automated-PQC-Discovery-and-Inventory-Tools.pdf (accessed 2026-12-19)
[^s4]: Office of Management and Budget, "M-26-15, Execution of the Migration to Post-Quantum Cryptography" (June 24, 2026). https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf (accessed 2026-12-19)
[^s5]: CISA, "Quantum-Readiness: Migration to Post-Quantum Cryptography". https://cisa.gov/resources-tools/resources/quantum-readiness-migration-post-quantum-cryptography (accessed 2026-12-19)
[^s6]: Salesforce, "Salesforce Recommends Transitioning from RSA Key Exchanges to TLS 1.3". https://www.salesforce.com/blog/rsa-key-exchange/ (accessed 2026-12-19)
