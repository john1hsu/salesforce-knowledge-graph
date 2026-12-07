---
id: kt:security-assessment-plan
type: ExternalConcept
title: Security Assessment Plan (SAP)
aliases: [SAP, security assessment plan, assessment plan, control assessment plan, FedRAMP SAP]
domain: public-sector-and-compliance
summary: >-
  The plan an assessor writes before testing a system's security controls, setting out the assessment's scope,
  methodology, test plan and rules of engagement; in FedRAMP it is prepared by the 3PAO on a FedRAMP template, signed by
  the cloud provider and the 3PAO, built from the approved System Security Plan, and followed during testing whose
  results become the Security Assessment Report.
release: "Winter '27"
status: concept
broader: [kt:nist-risk-management-framework, kt:security-compliance-frameworks]
related: [kt:fedramp, kt:third-party-assessment-organization, kt:oscal, kt:continuous-monitoring, kt:penetration-testing]
relations:
  - {predicate: dependsOn, object: kt:system-security-plan}
  - {predicate: enables, object: kt:security-assessment-report}
sources:
  - id: s1
    title: "assessment plan - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/assessment_plan
    type: standards-body
    accessed: 2026-12-07
  - id: s2
    title: "Security Assessment Plan (SAP) - FedRAMP Legacy Documentation"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/legacy/playbook/csp/authorization/sap/
    type: government
    accessed: 2026-12-07
  - id: s3
    title: "Security Assessment Plan (SAP) - Rev5 CSP Authorization Playbook"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/docs/rev5/playbook/csp/authorization/sap/
    type: government
    accessed: 2026-12-07
  - id: s4
    title: "FedRAMP Security Assessment Plan (SAP) Training (200-B)"
    publisher: FedRAMP PMO (GSA)
    url: https://www.fedramp.gov/assets/resources/training/200-B-FedRAMP-Training-Security-Assessment-Plan-SAP.pdf
    type: government
    accessed: 2026-12-07
  - id: s5
    title: "Assessment Plan Model (OSCAL Assessment Layer)"
    publisher: NIST
    url: https://pages.nist.gov/OSCAL/learn/concepts/layer/assessment/assessment-plan
    type: standards-body
    accessed: 2026-12-07
created: 2026-12-07
---

# Security Assessment Plan (SAP)

A **Security Assessment Plan (SAP)** is the document that says, before any testing starts, how a system's security controls will be assessed. NIST's Risk Management Framework vocabulary calls it an **assessment plan**: the objectives for the control assessments plus a detailed roadmap for carrying them out, a definition drawn from SP 800-37 Rev. 2 and, for security and privacy controls, from SP 800-53 Rev. 5 and SP 800-53A Rev. 5.[^s1] For teams delivering cloud services to government, the SAP matters because it fixes what the independent assessment will cover, so its scope must span the whole authorization boundary.[^s2][^s4]

## The FedRAMP SAP

In FedRAMP, the SAP is developed and delivered by the Third Party Assessment Organization (3PAO) and describes the scope, methodology, test plan and rules of engagement for assessing a cloud service offering (CSO).[^s2] Testing must at minimum align with FedRAMP guidance and requirements, and both the cloud service provider (CSP) and the 3PAO sign the plan to show they acknowledge and agree with it and its rules of engagement.[^s2][^s3] The provider is advised to review the draft with the 3PAO for quality and completeness before the assessment begins.[^s2]

The package consists of the SAP itself plus four appendices:[^s2][^s3]

- Appendix A, the Security Controls Selection Worksheet, which, like the SAP body, must use the FedRAMP template.[^s2]
- Appendix B, the sampling methodology, included when the assessor samples rather than tests everything.[^s2]
- Appendix C, the penetration testing plan and methodology.[^s2]
- Appendix D, documentation for a significant change request, when the assessment covers one.[^s2]

The playbook's review checklist asks whether the scope covers the whole authorization boundary, whether sampling for vulnerability scans follows FedRAMP's scanning sampling requirements, and whether the test schedule matches the schedule the parties agreed.[^s2] The Rev5 version adds a check that the penetration test plan is consistent with FedRAMP's Penetration Test Guidance.[^s3]

## What goes inside

FedRAMP's SAP training course describes the plan as identifying the activities planned for an assessment, the rules and boundaries for assessors, the systems and networks in scope, asset lists, and the methodology and roadmap for tests.[^s4] Its scope section lists locations, IP addresses and ranges, web applications with their logins and roles, databases and assumptions such as credentials and controls deemed not applicable.[^s4] The methodology relies on the examine, interview and test methods, and the test plan names assessment tools by product and version, assigns IDs to manual tests, states the sampling approach, and requires at least three points of contact, one reachable 24x7 through a NOC or SOC.[^s4] The rules of engagement record notifications and disclosures between system owner and assessor, including scan targets and source IP addresses, and list which activities are included or excluded.[^s4]

## Timing and review

The SAP sits between the two other core documents: the 3PAO starts working with the provider once the System Security Plan (SSP) is approved, and the results of testing under the SAP are documented in the Security Assessment Report (SAR).[^s4][^s2] In the course's JAB-era workflow, FedRAMP reviewers checked that the SAP's system overview and inventory match the SSP, that the penetration test plan satisfies the SSP's CA-7(2) and RA-5(9) controls, and that the schedule matches the project schedule.[^s4]

## Machine-readable SAPs

NIST's OSCAL Assessment Plan model was created from the information requirements of a FedRAMP SAP and extended for continuous monitoring.[^s5] It must always be tied to an OSCAL SSP, which it imports rather than duplicating, and it holds terms and conditions such as rules of engagement and methodology, reviewed controls, assessment subjects, assessment assets such as teams and tools, and scheduled tasks.[^s5] Its authors are assessors and continuous assessment planners; its consumers include assessment practitioners and authorizing officials.[^s5]

## Gotchas

FedRAMP labels its legacy playbook as reference-only during the move to its Consolidated Rules for 2026, so confirm current templates before reuse.[^s2] The training course still cites the Rev. 4 test case workbook and SP 800-53A Rev. 4, so treat its procedural detail as historical background.[^s4]

## Connections

The SAP is an artifact of the NIST Risk Management Framework (`kt:nist-risk-management-framework`) and of security compliance frameworks generally (`kt:security-compliance-frameworks`).[^s1] It `dependsOn` the System Security Plan (`kt:system-security-plan`), whose boundary, inventory and controls it must match, and `enables` the Security Assessment Report (`kt:security-assessment-report`), which records the results of the testing it plans.[^s2][^s4] It is a FedRAMP (`kt:fedramp`) deliverable written by a 3PAO (`kt:third-party-assessment-organization`), includes a penetration testing plan (`kt:penetration-testing`), and has an OSCAL (`kt:oscal`) form also used for continuous monitoring (`kt:continuous-monitoring`).[^s2][^s5]

## Sources

[^s1]: NIST CSRC, "assessment plan - Glossary". https://csrc.nist.gov/glossary/term/assessment_plan (accessed 2026-12-07)
[^s2]: FedRAMP, "Security Assessment Plan (SAP) - FedRAMP Legacy Documentation". https://fedramp.gov/legacy/playbook/csp/authorization/sap/ (accessed 2026-12-07)
[^s3]: FedRAMP, "Security Assessment Plan (SAP) - Rev5 CSP Authorization Playbook". https://www.fedramp.gov/docs/rev5/playbook/csp/authorization/sap/ (accessed 2026-12-07)
[^s4]: FedRAMP PMO, "FedRAMP Security Assessment Plan (SAP) Training" (200-B). https://www.fedramp.gov/assets/resources/training/200-B-FedRAMP-Training-Security-Assessment-Plan-SAP.pdf (accessed 2026-12-07)
[^s5]: NIST, "Assessment Plan Model (OSCAL Assessment Layer)". https://pages.nist.gov/OSCAL/learn/concepts/layer/assessment/assessment-plan (accessed 2026-12-07)
