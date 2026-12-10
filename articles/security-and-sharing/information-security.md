---
id: kt:information-security
type: ExternalConcept
title: Information Security
aliases: [InfoSec, INFOSEC, CIA triad, confidentiality integrity availability]
domain: security-and-sharing
summary: >-
  The protection of information and information systems from unauthorized access, use, disclosure, disruption,
  modification or destruction so as to preserve confidentiality, integrity and availability (the CIA triad); it is
  the umbrella discipline under which Salesforce security controls, threats such as social engineering, and
  control catalogues such as NIST SP 800-53 sit.
release: "Winter '27"
status: concept
broader: [kt:risk-management]
related: [kt:nist-sp-800-53, kt:nist-risk-management-framework, kt:principle-of-least-privilege, kt:multi-factor-authentication, kt:social-engineering, kt:email-security]
sources:
  - id: s1
    title: "information security (Glossary)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/information_security
    type: standards-body
    accessed: 2026-12-10
  - id: s2
    title: "confidentiality, integrity, availability (Glossary)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/confidentiality_integrity_availability
    type: standards-body
    accessed: 2026-12-10
  - id: s3
    title: "Implement Security Fundamentals (Security Principles)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/security-principles/implement-security-fundamentals
    type: official-learning
    accessed: 2026-12-10
  - id: s4
    title: "Understand Cybersecurity (Cybersecurity Threats and Threat Actors)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cybersecurity-threats-and-threat-actors/understand-cybersecurity
    type: official-learning
    accessed: 2026-12-10
created: 2026-12-10
---

# Information Security

**Information security** (often shortened to InfoSec) is the discipline of protecting information and the systems that hold it. NIST's glossary gives the definition used across its publications and in US federal law: protecting information and information systems from unauthorized access, use, disclosure, disruption, modification or destruction in order to provide confidentiality, integrity and availability.[^s1] Shorter variants in newer NIST documents, including SP 800-37 Rev. 2 and SP 800-53 Rev. 5, reduce this to the protection of information and systems to provide those same three properties.[^s1] For a Salesforce practitioner, information security is the frame that explains why the platform's sharing model, authentication controls, encryption and monitoring exist at all.

## The CIA triad

The three properties are usually called the **CIA triad**; NIST's glossary records CIA as standing for confidentiality, integrity and availability assurance.[^s2] The long-form statutory definition quoted by NIST spells each one out:[^s1]

- **Confidentiality** preserves authorized restrictions on access and disclosure, including protection of personal privacy and proprietary information.[^s1]
- **Integrity** guards against improper modification or destruction of information, and includes non-repudiation and authenticity.[^s1]
- **Availability** ensures timely and reliable access to and use of information.[^s1]

Trailhead treats the triad as the three pillars that give a holistic security plan its structure, and maps typical controls onto each pillar.[^s3] Confidentiality is served by role-based access, staff training and multi-factor authentication; integrity by protecting data in transit and at rest, keeping backups and redundancy, and using cryptographic checksums or hashes; availability by reliable access to systems, prompt upgrades and disaster recovery planning, including defences against denial-of-service attacks.[^s3]

## Threats, assets and risk

Salesforce's cybersecurity training describes the CIA triad as a foundational concept for keeping important information out of attackers' hands.[^s4] It groups the information attackers want into personally identifiable information, payment information and health information, and pairs them with protections such as encryption, access controls and secure protocols for confidentiality, and hashing and digital signatures for integrity.[^s4] The same module defines the vocabulary that information security programs use: an **asset** worth protecting, a **vulnerability** that could be exploited, a **threat** such as malware or phishing, and **cyber risk**, meaning possible financial loss, disruption or reputational damage.[^s4] It also notes that the attack surface spans hardware, software and people, which is why technical controls alone are not enough.[^s4]

## Principles in practice

Trailhead's security-fundamentals unit draws several working principles out of the triad.[^s3] Access should be limited to those who are authorized, with data categorized by how much damage its exposure would cause, an application of least privilege.[^s3] Credentials should never be stored in code or in Git repositories, and static analysis tools can catch them.[^s3] Many incidents are self-inflicted or caused by insiders, or are triggered by changes, so teams should follow change management and never switch off security controls to get work done.[^s3] Finally, a program's standards should be documented and organized under a control framework such as NIST SP 800-53, so that coverage can be measured.[^s3]

## Relevance to Salesforce orgs

For an org team, the triad becomes a checklist. Confidentiality questions are about who can see what: role-based access and MFA. Integrity questions are about whether data can be altered or lost unnoticed: protection in transit and at rest, backups and hashes. Availability questions are about whether people can keep working: reliable access, timely upgrades and a disaster recovery plan.[^s3][^s4] Because the people who use an org are part of the attack surface, awareness training against social engineering and phishing is as much a part of an org's information security as its configuration.[^s4]

## Connections

Information security is a form of **risk management**: NIST's definitions sit in the same publications, such as SP 800-37 and SP 800-39, that define the federal risk management approach, so `kt:risk-management` is its broader node and `kt:nist-risk-management-framework` is related.[^s1] `kt:nist-sp-800-53` is the control catalogue Trailhead suggests for organizing standards, and it also carries a NIST definition of the term.[^s1][^s3] `kt:principle-of-least-privilege` and `kt:multi-factor-authentication` are the confidentiality controls the Trailhead unit names.[^s3] `kt:social-engineering` and `kt:email-security` are narrower nodes that treat this concept as their parent, covering the human and email parts of the attack surface.[^s4]

## Sources

[^s1]: NIST Computer Security Resource Center, "information security (Glossary)". https://csrc.nist.gov/glossary/term/information_security (accessed 2026-12-10)
[^s2]: NIST Computer Security Resource Center, "confidentiality, integrity, availability (Glossary)". https://csrc.nist.gov/glossary/term/confidentiality_integrity_availability (accessed 2026-12-10)
[^s3]: Trailhead, "Implement Security Fundamentals (Security Principles)". https://trailhead.salesforce.com/content/learn/modules/security-principles/implement-security-fundamentals (accessed 2026-12-10)
[^s4]: Trailhead, "Understand Cybersecurity (Cybersecurity Threats and Threat Actors)". https://trailhead.salesforce.com/content/learn/modules/cybersecurity-threats-and-threat-actors/understand-cybersecurity (accessed 2026-12-10)
