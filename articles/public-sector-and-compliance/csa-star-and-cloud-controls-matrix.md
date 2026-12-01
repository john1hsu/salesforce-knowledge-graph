---
id: kt:csa-star-and-cloud-controls-matrix
type: ExternalConcept
title: CSA STAR and Cloud Controls Matrix
aliases: [CSA STAR, STAR Registry, Cloud Controls Matrix, CSA CCM, CAIQ, Consensus Assessments Initiative Questionnaire]
domain: public-sector-and-compliance
summary: >-
  The Cloud Security Alliance's cloud assurance program: the Cloud Controls Matrix (CCM) is a control framework of
  197 control objectives in 17 domains, and the STAR Registry is the public listing where providers such as
  Salesforce publish CCM-based self-assessments (CAIQ) and third-party audit results.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:shared-responsibility-model, kt:hyperforce, kt:iso-iec-27017, kt:hitrust-csf, kt:oscal]
relations:
  - {predicate: dependsOn, object: kt:iso-iec-27001}
  - {predicate: dependsOn, object: kt:soc-2}
sources:
  - id: s1
    title: "Cloud Controls Matrix (CCM)"
    publisher: Cloud Security Alliance
    url: https://cloudsecurityalliance.org/research/cloud-controls-matrix
    type: standards-body
    accessed: 2026-12-01
  - id: s2
    title: "STAR"
    publisher: Cloud Security Alliance
    url: https://cloudsecurityalliance.org/star
    type: standards-body
    accessed: 2026-12-01
  - id: s3
    title: "STAR Registry Entries for Salesforce.com, Inc."
    publisher: Cloud Security Alliance
    url: https://cloudsecurityalliance.org/star/registry/salesforce-com-inc
    type: standards-body
    accessed: 2026-12-01
  - id: s4
    title: "CSA STAR Registry - Salesforce Services"
    publisher: Salesforce
    url: https://compliance.salesforce.com/en/documents/a006e00000yo4cOAAQ
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "CSA STAR - Salesforce Compliance Site"
    publisher: Salesforce
    url: https://compliance.salesforce.com/en/categories/csa-star
    type: official-docs
    accessed: 2026-12-01
created: 2026-12-01
---

# CSA STAR and Cloud Controls Matrix

The Cloud Security Alliance (CSA) runs two linked assets that show up in almost every cloud vendor security review. The **Cloud Controls Matrix (CCM)** is a cloud-specific control framework, and **STAR** is the assurance program whose public registry records how providers measure up against it.[^s1][^s2] For Salesforce customers, the practical value is that Salesforce publishes CCM-based questionnaires for many of its services, which can answer a large share of a procurement or third-party-risk questionnaire without a bespoke review.[^s4][^s5]

## The Cloud Controls Matrix

CSA describes the CCM as 197 control objectives organized into 17 domains, running alphabetically from Audit & Assurance (A&A) to Universal Endpoint Management (UEM).[^s1] The current release is version 4.1, in which the CCM and its questionnaire are published together as one artifact.[^s1] The CCM is mapped to other frameworks, including ISO, NIST and PCI DSS, and CSA offers a machine-readable bundle in JSON, YAML and OSCAL that carries those mappings.[^s1]

Three companion pieces ship with it. The **Consensus Assessments Initiative Questionnaire (CAIQ)** turns the controls into simple yes/no questions a provider answers about itself.[^s1] The **implementation guidelines** explain how to apply the controls, and the **auditing guidelines** extend CSA's CCAK audit material, including its CCM audit workbook.[^s1] CSA states that internal use needs no license, while customizing the CCM or using it commercially does.[^s1]

## STAR levels

The STAR Registry is CSA's public registry of organizations demonstrating cloud and AI security assurance; at the time of access it showed 4,269 listings from 3,020 organizations.[^s2] Listings come in levels:[^s2]

- **Level 1** is a self-assessment: the provider submits its completed CAIQ to the registry.[^s2]
- **Level 2** adds a third-party audit, via ISO/IEC 27001 certification, SOC 2 attestation or C-STAR, each paired with a CAIQ.[^s2]
- **STAR for AI** mirrors this structure with an AI-specific questionnaire (AI-CAIQ), including ISO/IEC 42001 routes at Level 2.[^s2]

The difference matters: a Level 1 entry is the provider's own statement, while Level 2 rests on an independent auditor's work under another framework.[^s2]

## Salesforce in the registry

Salesforce.com, Inc. has been listed in the STAR Registry since March 2016. Its entry scopes the controls to the core Salesforce Services and lists a CAIQ, an AI CAIQ mapped to CSA's AI controls matrix, and the EU Cloud Code of Conduct and CSA Trusted Cloud Provider trustmarks.[^s3] A separate Slack listing dates from 2018.[^s3] On Salesforce's compliance site, the "Salesforce Services" registry document covers Sales Cloud, Service Cloud, Platform and Industries, both in first-party data centers and on Hyperforce.[^s4]

The compliance site's CSA STAR category lists CAIQ documents per service, among them Salesforce Services on first-party infrastructure, Salesforce Services on Hyperforce, Data Cloud, Slack, Tableau, MuleSoft, Marketing Cloud Engagement and Heroku, each tagged with its infrastructure and an update date.[^s5]

## Gotchas for practitioners

- **Match infrastructure and service.** First-party and Hyperforce orgs have different CAIQ documents; send the one your org actually runs on.[^s4][^s5]
- **Check the update date.** Several per-service CAIQs on the compliance site were last updated in 2022 or 2023, so confirm against current certifications before relying on one.[^s5]
- **A self-assessment is not an audit.** For independent evidence, pair a CAIQ with the provider's ISO/IEC 27001 certificate or SOC 2 report, the routes STAR Level 2 itself relies on.[^s2][^s3]
- **Customer controls remain yours.** A provider's CAIQ answers describe its own controls, not how your org configures access or sharing.[^s1][^s3]

## Connections

The CCM and STAR sit under security compliance frameworks (`kt:security-compliance-frameworks`). STAR Level 2 `dependsOn` ISO/IEC 27001 (`kt:iso-iec-27001`) or SOC 2 (`kt:soc-2`) audits for its independent evidence.[^s2] The CCM's cloud-specific scope overlaps ISO/IEC 27017 (`kt:iso-iec-27017`) and expresses the shared responsibility model (`kt:shared-responsibility-model`) as a control catalog, while its OSCAL bundle links it to `kt:oscal`.[^s1] Like HITRUST CSF (`kt:hitrust-csf`), it is a harmonizing framework mapped to many others.[^s1] Salesforce's registry scope spans first-party data centers and Hyperforce (`kt:hyperforce`).[^s4]

## Sources
[^s1]: Cloud Security Alliance, "Cloud Controls Matrix (CCM)". https://cloudsecurityalliance.org/research/cloud-controls-matrix (accessed 2026-12-01)
[^s2]: Cloud Security Alliance, "STAR". https://cloudsecurityalliance.org/star (accessed 2026-12-01)
[^s3]: Cloud Security Alliance, "STAR Registry Entries for Salesforce.com, Inc.". https://cloudsecurityalliance.org/star/registry/salesforce-com-inc (accessed 2026-12-01)
[^s4]: Salesforce, "CSA STAR Registry - Salesforce Services". https://compliance.salesforce.com/en/documents/a006e00000yo4cOAAQ (accessed 2026-12-01)
[^s5]: Salesforce, "CSA STAR - Salesforce Compliance Site". https://compliance.salesforce.com/en/categories/csa-star (accessed 2026-12-01)
