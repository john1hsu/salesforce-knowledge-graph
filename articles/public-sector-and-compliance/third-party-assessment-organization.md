---
id: kt:third-party-assessment-organization
type: ExternalConcept
title: Third Party Assessment Organization (3PAO)
aliases: [3PAO, FedRAMP 3PAO, third-party assessment organization, FedRAMP assessor, independent assessor]
domain: public-sector-and-compliance
summary: >-
  An independent, A2LA-accredited and FedRAMP-recognized assessment firm that tests a cloud service offering's security
  controls, writes the readiness and security assessment reports, and gives the authorizing official the independent
  recommendation that a FedRAMP authorization depends on; its staff must meet A2LA R311 personnel qualifications.
release: "Winter '27"
status: concept
broader: [kt:fedramp, kt:security-compliance-frameworks]
related: [kt:security-assessment-report, kt:system-security-plan, kt:nist-sp-800-53, kt:continuous-monitoring, kt:government-cloud-plus]
relations:
  - {predicate: enables, object: kt:authority-to-operate}
  - {predicate: dependsOn, object: kt:iso-iec-17020}
sources:
  - id: s1
    title: "How does a company become a FedRAMP recognized third party assessment organization (3PAO)? How is the independence and quality of a 3PAO validated?"
    publisher: FedRAMP Help Center (GSA)
    url: https://help.fedramp.gov/hc/en-us/articles/27704465482139-How-does-a-company-become-a-FedRAMP-recognized-third-party-assessment-organization-3PAO-How-is-the-independence-and-quality-of-a-3PAO-validated
    type: government
    accessed: 2026-12-06
  - id: s2
    title: "FedRAMP Third-Party Assessment Organizations (3PAO)"
    publisher: A2LA (American Association for Laboratory Accreditation)
    url: https://a2la.org/programs/fedramp/
    type: standards-body
    accessed: 2026-12-06
  - id: s3
    title: "assessor - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/assessor
    type: standards-body
    accessed: 2026-12-06
  - id: s4
    title: "3PAO Assessment Teams Must Be Qualified"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/archive/2023-07-20-3pao-assessment-teams-must-be-qualified
    type: government
    accessed: 2026-12-06
  - id: s5
    title: "FedRAMP RFC-0002 Proposed Revisions to FedRAMP 3PAO Requirements"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/rfcs/0002/
    type: government
    accessed: 2026-12-06
  - id: s6
    title: "What is FedRAMP? The Complete Guide"
    publisher: Salesforce
    url: https://www.salesforce.com/government/cloud/what-is-fedramp/
    type: official-blog
    accessed: 2026-12-06
created: 2026-12-06
---

# Third Party Assessment Organization (3PAO)

A **Third Party Assessment Organization (3PAO)** is an independent firm that FedRAMP recognizes to assess the security of cloud service offerings (CSOs) seeking or holding a FedRAMP authorization. The 3PAO tests whether the provider's controls are implemented and working, and its findings and recommendation are what an authorizing official relies on: FedRAMP states that a cloud system's authorization depends on the 3PAO's independent assessment.[^s4] In NIST's general vocabulary the role is an "assessor", and one NIST definition (SP 800-79-2) notes explicitly that the assessor is a third party working under the direction of the authorizing official.[^s3] For Salesforce practitioners in government, 3PAOs are the independent testers in the FedRAMP process that cloud providers, Salesforce included, describe for their government offerings.[^s6]

## How a firm becomes a 3PAO

Recognition runs through the American Association for Laboratory Accreditation (A2LA). A2LA performs an initial assessment of the candidate firm and sends a recommendation to FedRAMP, which approves recognition; to keep it, the 3PAO needs a favorable annual review and a full on-site reassessment every two years.[^s1] A2LA assesses conformance with ISO/IEC 17020, the conformity-assessment standard for inspection bodies, plus FedRAMP-specific knowledge requirements.[^s1][^s2] A2LA's program page lists the governing documents as ISO/IEC 17020 (2012 and 2026 editions), ILAC P15 and A2LA's R311 "Specific Requirements: FedRAMP", and says a firm must spend at least a year in A2LA's Cybersecurity Inspection Body Program before FedRAMP recognition is considered.[^s2] Technical proficiency is tested through BCR Cyber: assessment teams get four hours to review an abbreviated SSP and assess 20 controls by examining, testing and interviewing in a simulated cloud environment.[^s2] Recognized 3PAOs are listed on the FedRAMP Marketplace.[^s2]

## Who may do the work

FedRAMP requires that the people on an assessment, not just the firm, be qualified. Personnel must meet the R311 qualifications for three roles, senior assessor, junior assessor and penetration tester, each with experience, training, certification and proficiency requirements, and a team mixing qualified and unqualified staff is not allowed.[^s4] Since October 1, 2023, FedRAMP and A2LA have reviewed initial-authorization, annual-assessment and Readiness Assessment Report submissions for qualified staffing; deliverables produced by unqualified personnel are invalid and must be redone, and FedRAMP can remove a 3PAO's recognition for non-compliance.[^s4]

FedRAMP's RFC-0002 proposed revising these rules with A2LA, citing persistent deliverable quality problems and repeated package resubmissions.[^s5] Its proposals include a penetration-tester proficiency activity covering five SP 800-53A controls, at least five years of assessment experience and two tiered certifications for senior assessors, two years of experience for penetration testers, dropping certification requirements for junior assessors, and cutting annual training from 32 to 24 hours per person.[^s5] Treat these as proposals unless a current R311 confirms them.[^s5]

## What a 3PAO does in an authorization

Salesforce's FedRAMP guide places the 3PAO at two points: an optional early readiness assessment, where hiring one helps a provider find gaps before formal review, and the independent audit, where it tests the live environment, verifies that controls work, and reports the vulnerabilities that remain.[^s6] The package then goes to the authorizing body, which decides whether to grant an Authority to Operate; Salesforce notes the whole process typically takes six months to over a year.[^s6] Results are recorded in the Security Assessment Report, and 3PAOs also support continuous monitoring through annual assessments after authorization.[^s4][^s6]

## Gotchas

- Independence is the point: a 3PAO's value to an agency comes from being separate from the provider and accredited by a third body, not from its own marketing.[^s1][^s3]
- Check the FedRAMP Marketplace for current recognition status; recognition can be withdrawn for non-compliance.[^s2][^s4]
- Several FedRAMP pages about 3PAO rules are archived or proposals, so confirm the current R311 before quoting a requirement.[^s4][^s5]

## Connections

The 3PAO is a role within FedRAMP (`kt:fedramp`) and the wider family of security compliance frameworks (`kt:security-compliance-frameworks`).[^s1] Its accreditation `dependsOn` ISO/IEC 17020 (`kt:iso-iec-17020`), and its independent assessment `enables` an Authority to Operate (`kt:authority-to-operate`).[^s2][^s4] It writes the Security Assessment Report (`kt:security-assessment-report`) after testing controls described in the System Security Plan (`kt:system-security-plan`), drawn from SP 800-53 (`kt:nist-sp-800-53`) and assessed with SP 800-53A procedures.[^s2][^s5] Its annual assessments feed continuous monitoring (`kt:continuous-monitoring`), and it is part of the FedRAMP process that Salesforce describes for government offerings such as Government Cloud Plus (`kt:government-cloud-plus`).[^s4][^s6]

## Sources

[^s1]: FedRAMP Help Center, "How does a company become a FedRAMP recognized third party assessment organization (3PAO)? How is the independence and quality of a 3PAO validated?". https://help.fedramp.gov/hc/en-us/articles/27704465482139-How-does-a-company-become-a-FedRAMP-recognized-third-party-assessment-organization-3PAO-How-is-the-independence-and-quality-of-a-3PAO-validated (accessed 2026-12-06)
[^s2]: A2LA, "FedRAMP Third-Party Assessment Organizations (3PAO)". https://a2la.org/programs/fedramp/ (accessed 2026-12-06)
[^s3]: NIST CSRC, "assessor - Glossary". https://csrc.nist.gov/glossary/term/assessor (accessed 2026-12-06)
[^s4]: FedRAMP, "3PAO Assessment Teams Must Be Qualified" (2023, archived). https://www.fedramp.gov/archive/2023-07-20-3pao-assessment-teams-must-be-qualified (accessed 2026-12-06)
[^s5]: FedRAMP, "RFC-0002 Proposed Revisions to FedRAMP 3PAO Requirements". https://www.fedramp.gov/rfcs/0002/ (accessed 2026-12-06)
[^s6]: Salesforce, "What is FedRAMP? The Complete Guide". https://www.salesforce.com/government/cloud/what-is-fedramp/ (accessed 2026-12-06)
