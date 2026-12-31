---
id: kt:privacy-enhancing-technologies
type: ExternalConcept
title: Privacy-Enhancing Technologies
aliases: [PETs, privacy enhancing technologies, privacy-preserving technologies]
domain: data-cloud-and-ai
summary: >-
  A family of techniques (such as differential privacy, synthetic data, homomorphic encryption, secure multi-party
  computation, private set intersection and federated learning) that let organizations use, analyze or share
  personal data while minimizing what is exposed; on Salesforce they appear most visibly in Data 360 Clean Rooms,
  which relies on private joins and aggregation thresholds.
release: "Winter '27"
status: concept
broader: [kt:data-governance]
related: [kt:data-clean-room, kt:salesforce-data-mask, kt:general-data-protection-regulation, kt:aws-clean-rooms, kt:k-anonymity]
relations:
  - {predicate: hasPart, object: kt:differential-privacy}
  - {predicate: consumedBy, object: kt:data-360-clean-rooms}
  - {predicate: contrastsWith, object: kt:shield-platform-encryption}
sources:
  - id: s1
    title: "How can PETs help with data protection compliance?"
    publisher: Information Commissioner's Office (UK)
    url: https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/privacy-enhancing-technologies/how-can-pets-help-with-data-protection-compliance
    type: government
    accessed: 2026-12-29
  - id: s2
    title: "NIST SP 800-226, Guidelines for Evaluating Differential Privacy Guarantees"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/pubs/sp/800/226/final
    type: standards-body
    accessed: 2026-12-29
  - id: s3
    title: "Data 360 Clean Rooms – Secure Data Collaboration"
    publisher: Salesforce
    url: https://www.salesforce.com/data/clean-rooms/
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "The New Era of Data Collaboration: Introducing Salesforce Data 360 Clean Rooms"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/introducing-data360-clean-rooms/?bc=OTH
    type: official-blog
    accessed: 2026-12-29
  - id: s5
    title: "Understanding Clean Rooms: Security, Roles, and Use Cases (Data 360 Clean Rooms: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-360-clean-rooms-quick-look/get-started-with-data-360-clean-rooms
    type: official-learning
    accessed: 2026-12-29
  - id: s6
    title: "Get to Know Salesforce Data Mask"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-data-mask/get-to-know-salesforce-data-mask
    type: official-learning
    accessed: 2026-12-29
created: 2026-12-29
---

# Privacy-Enhancing Technologies

Privacy-enhancing technologies (PETs) are techniques that build data protection principles into how data is
processed: they minimize how much personal information is used, maximize its security, or give people more control
over it.[^s1] Data protection law does not itself define the term; the UK Information Commissioner's Office (ICO)
borrows ENISA's description of PETs as software and hardware solutions, and ties them to data protection by design
and by default.[^s1] For a Salesforce architect, PETs matter mainly when data has to be combined with a partner's
data or analyzed without exposing individual records, which is the job Salesforce gives to Data 360 Clean Rooms.[^s3]

## The main families

The ICO groups PETs by the protection they give:[^s1]

- **Reducing identifiability** (supports data minimization): differential privacy and synthetic data.[^s1]
- **Hiding or shielding data** (supports security): homomorphic encryption, zero-knowledge proofs and trusted execution environments.[^s1]
- **Splitting data** across parties (supports both): secure multi-party computation, including private set intersection, and federated learning.[^s1]

It also separates **input privacy**, which protects data while it is being computed on, from **output privacy**,
which limits what the result reveals about any one person.[^s1] Differential privacy is the best-defined output
technique: NIST's SP 800-226 (final, March 2025) treats it as a mathematical framework that quantifies the privacy
loss to individuals whose data appears in a dataset, and it sets out a "differential privacy pyramid" of factors
and a list of privacy hazards to check when judging a vendor's guarantee.[^s2]

## How PETs show up on Salesforce

Salesforce describes Data 360 Clean Rooms as using PETs such as private joins and aggregation thresholds.[^s3] In a
private join, matching runs on encrypted keys that neither party can see, and collaboration is limited by
policy-based controls and tailored query constraints.[^s4] Trailhead adds the practical guardrails: only
preapproved SQL queries can run, results are summarized rather than returned row by row, and a result must cover a
minimum number of people, with a count of at least 100 matched individuals given as an example.[^s5] Clean room
activity is written to the Clean Room Audit Log data model object, so the controls can be shown to work.[^s5] When
a partner's data lives in AWS, the Bring Your Own Clean Room option integrates natively with AWS Clean Rooms, which
brings that service's own privacy controls into the collaboration.[^s4][^s3]

Outside clean rooms, Salesforce Data Mask applies the minimization idea to non-production copies: it obfuscates
sensitive values in full or partial sandboxes with random characters, library values or deletion, using
nondeterministic obfuscation to resist reverse engineering, and masked data can't be unmasked.[^s6] That is
masking of a copy rather than a cryptographic PET, but it serves the same goal of using less identifiable data.[^s6][^s1]

## Limits and gotchas

- PETs are not a silver bullet: processing must still be lawful, fair and transparent, and the ICO warns against assuming every PET anonymizes data.[^s1]
- Some PETs are not mature in scalability, standards or robustness to attack, and many need significant expertise to configure correctly.[^s1]
- Implementation errors undo the protection, for example poor key management in encryption-based techniques.[^s1]
- A differential privacy claim is only as strong as its parameters and deployment, which is why NIST frames evaluation around specific hazards.[^s2]
- A minimum-count threshold is a different control from differential privacy: it withholds small results, while differential privacy quantifies privacy loss.[^s5][^s2]

## When to use them

Reach for PETs when the business case needs insight from data that cannot be pooled in the clear, such as audience
overlap or campaign measurement with a media partner; in Salesforce that usually means a Data 360 clean room
rather than copying a partner's file into the org.[^s4][^s3] Where data is only stored and served inside your own
org, simpler minimization steps, such as masking sandbox copies, often meet the need without a full PET.[^s6][^s1]

## Connections

PETs sit **broader** under `kt:data-governance`, because they implement minimization and security decisions in
code.[^s1] `kt:differential-privacy` is **part of** the family as its main output-privacy technique.[^s2] They are
**consumed by** `kt:data-360-clean-rooms`, which names private joins and aggregation thresholds as its PETs,[^s3] and
are **related** to the general `kt:data-clean-room` pattern and to `kt:aws-clean-rooms`, reached through Bring Your
Own Clean Room.[^s4] `kt:salesforce-data-mask` is a related minimization tool for sandboxes.[^s6] They **contrast
with** `kt:shield-platform-encryption`: encryption at rest protects stored data, while PETs such as homomorphic
encryption are meant to protect data while it is being processed.[^s1] Regulations such as
`kt:general-data-protection-regulation` frame why they matter, since PETs support data protection by design but do
not replace a lawful basis.[^s1]

## Sources
[^s1]: Information Commissioner's Office, "How can PETs help with data protection compliance?". https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/privacy-enhancing-technologies/how-can-pets-help-with-data-protection-compliance (accessed 2026-12-29)
[^s2]: NIST, "SP 800-226, Guidelines for Evaluating Differential Privacy Guarantees". https://csrc.nist.gov/pubs/sp/800/226/final (accessed 2026-12-29)
[^s3]: Salesforce, "Data 360 Clean Rooms – Secure Data Collaboration". https://www.salesforce.com/data/clean-rooms/ (accessed 2026-12-29)
[^s4]: Salesforce, "The New Era of Data Collaboration: Introducing Salesforce Data 360 Clean Rooms". https://www.salesforce.com/blog/introducing-data360-clean-rooms/?bc=OTH (accessed 2026-12-29)
[^s5]: Trailhead, "Understanding Clean Rooms: Security, Roles, and Use Cases". https://trailhead.salesforce.com/content/learn/modules/data-360-clean-rooms-quick-look/get-started-with-data-360-clean-rooms (accessed 2026-12-29)
[^s6]: Trailhead, "Get to Know Salesforce Data Mask". https://trailhead.salesforce.com/content/learn/modules/salesforce-data-mask/get-to-know-salesforce-data-mask (accessed 2026-12-29)
