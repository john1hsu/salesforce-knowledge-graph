---
id: kt:fedramp-significant-change-request
type: ExternalConcept
title: FedRAMP Significant Change Request (SCR)
aliases: [Significant Change Request, SCR, FedRAMP significant change, Significant Change Notification, SCN, FedRAMP SCN]
domain: public-sector-and-compliance
summary: >-
  FedRAMP's process for handling changes that could substantively affect an authorized cloud service's security
  posture: the Rev5 Significant Change Request route needs agency review, a security impact analysis and a 3PAO
  assessment, and FedRAMP is moving it to Significant Change Notifications under the Consolidated Rules for 2026.
release: "Winter '27"
status: concept
broader: [kt:continuous-monitoring, kt:fedramp]
related: [kt:fedramp-20x, kt:authority-to-operate, kt:government-cloud-plus, kt:plan-of-action-and-milestones]
relations:
  - {predicate: dependsOn, object: kt:third-party-assessment-organization}
  - {predicate: dependsOn, object: kt:security-assessment-plan}
  - {predicate: hasPart, object: kt:security-assessment-report}
sources:
  - id: s1
    title: "Significant Changes (Rev5 Continuous Monitoring playbook, legacy documentation)"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/legacy/playbook/csp/continuous-monitoring/significant-changes/
    type: government
    accessed: 2026-12-09
  - id: s2
    title: "RFC-0007: Significant Change Notification Standard"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/rfcs/0007/
    type: government
    accessed: 2026-12-09
  - id: s3
    title: "FedRAMP 20x Significant Change Notification standard (Release 25.06A)"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/20x/standards/scn
    type: government
    accessed: 2026-12-09
  - id: s4
    title: "Significant Change Notification — FedRAMP Consolidated Rules for 2026"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/2026/reference/significant-change-notification/
    type: government
    accessed: 2026-12-09
  - id: s5
    title: "What's Changing — FedRAMP Consolidated Rules for 2026"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/2026/providers/updating/changes/
    type: government
    accessed: 2026-12-09
created: 2026-12-09
---

# FedRAMP Significant Change Request (SCR)

A **Significant Change Request (SCR)** is the package a FedRAMP-authorized cloud service provider prepares when it wants to make a change that could materially alter the security of its authorized system. FedRAMP borrows its definition of a significant change from NIST SP 800-37 Rev. 2: a change likely to substantively affect a system's security or privacy posture.[^s1] Because an authorization describes a specific system boundary, set of components and control implementations, a change of that size has to be analysed and assessed before agencies can keep relying on the existing authorization. FedRAMP is replacing the request-and-approve model with **Significant Change Notifications (SCNs)**, so practitioners now meet both terms.[^s2][^s4]

## Categories of change

The Rev5 continuous monitoring playbook sorts changes into three kinds.[^s1]

- **Routine recurring** changes, such as adding capacity, updating firewall rules or routine patching, need no agency review.[^s1]
- **Adaptive** changes adjust existing components, for example an OS update with breaking changes or swapping a cryptographic module for an equivalent one.[^s1]
- **Transformative** changes add, replace or remove major parts, such as replacing a critical third-party service, moving to containers or a large datacenter migration.[^s1]

Under the legacy process, both adaptive and transformative changes require review and approval by the agency authorizing official (AO).[^s1] The SCN standards add a fourth category, an **impact categorization change** that would raise or lower the offering's impact level; that kind is not handled as a routine notification and still needs the legacy SCR route or reauthorization with advance agency approval.[^s2][^s3]

## How the Rev5 SCR process works

The provider and AO first meet to review a **security impact analysis**, the analysis called for by NIST control CM-4.[^s1] For adaptive or transformative changes the provider then documents an SCR. FedRAMP supplies no template, but lists required contents such as the impact analysis and the name of the provider's approver.[^s1] The provider's third-party assessment organization (3PAO) writes a Security Assessment Plan, and the SCR and plan go to the AO for approval.[^s1] After the change is implemented, the 3PAO tests it and issues a Security Assessment Report, the AO decides whether the residual risk is acceptable, and the provider updates its POA&M; other documents must be updated no later than the next annual assessment.[^s1] For small adaptive changes, an assessor attestation letter can stand in for the plan and report if the AO's point of contact agrees.[^s1]

## From requests to notifications

FedRAMP's RFC-0007, published for comment in April 2025, proposed a Significant Change Notification standard that would replace all earlier guidance on SCRs and apply to both Rev5 and 20x authorizations.[^s2] The idea is that providers make most significant changes without waiting for government approval, and instead tell FedRAMP and every agency customer, with enough detail for agencies to manage their own risk.[^s3] The initial 20x SCN standard (Release 25.06A) set timelines in business days: adaptive changes are reported within 10 business days of completion, while transformative changes need initial plans at least 30 business days ahead, final plans at least 10 business days ahead, and notices within 5 business days of completion and of verification.[^s3] It also asks providers to let agency customers opt out of transformative changes wherever feasible.[^s3]

Each notification must carry a defined set of fields, including the service's FedRAMP ID, the 3PAO where applicable, the change type and why it was so classified, a customer impact summary, the verification plan, a copy of the impact analysis, and the approver's name and title.[^s3] The Consolidated Rules for 2026 publish SCN as a ruleset that providers may adopt from July 4, 2026 and that becomes required for Rev5 certifications from January 1, 2027.[^s4] The same rules rename continuous monitoring as "Ongoing Certification" and stop accepting new Rev5 certifications after June 11, 2027.[^s5]

## Why it matters for Salesforce practitioners

The SCR or SCN obligation sits with the cloud service provider for its authorized offering, not with an agency customer configuring its own org. Agency teams running workloads on a FedRAMP-authorized offering, such as Salesforce's government clouds, receive these notices and should feed them into their own risk records and ATO decisions.[^s3][^s4] Gotchas: the legacy and SCN models disagree on whether adaptive changes need prior approval, so check which ruleset the offering has adopted; and an impact-level change is never just a notification.[^s1][^s3]

## Connections

The significant change process is a part of continuous monitoring (`kt:continuous-monitoring`) within FedRAMP (`kt:fedramp`), and each change is judged against the existing Authority to Operate (`kt:authority-to-operate`).[^s1] It `dependsOn` the third-party assessment organization (`kt:third-party-assessment-organization`) and its Security Assessment Plan (`kt:security-assessment-plan`), and `hasPart` the post-change Security Assessment Report (`kt:security-assessment-report`), with new risks tracked in the Plan of Action and Milestones (`kt:plan-of-action-and-milestones`).[^s1] The notification model arrived with FedRAMP 20x (`kt:fedramp-20x`).[^s3] Government Cloud Plus (`kt:government-cloud-plus`) is an example of a Salesforce offering whose agency customers receive such notices.

## Sources

[^s1]: FedRAMP, "Significant Changes (legacy playbook)". https://fedramp.gov/legacy/playbook/csp/continuous-monitoring/significant-changes/ (accessed 2026-12-09)
[^s2]: FedRAMP, "RFC-0007: Significant Change Notification Standard". https://www.fedramp.gov/rfcs/0007/ (accessed 2026-12-09)
[^s3]: FedRAMP, "FedRAMP 20x Significant Change Notification standard (Release 25.06A)". https://www.fedramp.gov/20x/standards/scn (accessed 2026-12-09)
[^s4]: FedRAMP, "Significant Change Notification — Consolidated Rules for 2026". https://fedramp.gov/2026/reference/significant-change-notification/ (accessed 2026-12-09)
[^s5]: FedRAMP, "What's Changing — Consolidated Rules for 2026". https://fedramp.gov/2026/providers/updating/changes/ (accessed 2026-12-09)
