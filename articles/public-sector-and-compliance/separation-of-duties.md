---
id: kt:separation-of-duties
type: SecurityControl
title: Separation of Duties
aliases: [segregation of duties, SoD, "separation of duty", "NIST AC-5", incompatible duties, maker-checker]
domain: public-sector-and-compliance
summary: >-
  The internal-control and access-control principle that no single person holds enough privileges to
  initiate, approve, record and reconcile the same activity alone; it is NIST SP 800-53 control AC-5 and a
  staple of Sarbanes-Oxley audits, and in Salesforce it is designed through job-function permission sets
  rather than all-powerful profiles.
release: "Winter '27"
status: concept
broader: [kt:access-control-models, kt:coso-internal-control-framework]
related: [kt:role-based-access-control, kt:permission-sets, kt:permission-set-groups, kt:sarbanes-oxley-act, kt:governance-risk-and-compliance, kt:security-health-check]
relations:
  - {predicate: partOf, object: kt:nist-sp-800-53}
  - {predicate: contrastsWith, object: kt:principle-of-least-privilege}
sources:
  - id: s1
    title: "Separation of Duty (SOD) - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/separation_of_duty
    type: standards-body
    accessed: 2026-12-01
  - id: s2
    title: "Information Technology (IT) Access Control (AC) Standard, Version 5.5"
    publisher: U.S. Department of Education, Office of the Chief Information Officer
    url: https://www.ed.gov/media/document/2025-access-control-standards-109732.pdf
    type: government
    accessed: 2026-12-01
  - id: s3
    title: "Segregation of Duties"
    publisher: Cornell University Division of Financial Services
    url: https://finance.cornell.edu/node/904268
    type: academic
    accessed: 2026-12-01
  - id: s4
    title: "A Layperson's Guide to Internal Control Over Financial Reporting (ICFR)"
    publisher: Public Company Accounting Oversight Board
    url: https://pcaobus.org/news-events/speeches/speech-detail/a-layperson-s-guide-to-internal-control-over-financial-reporting-(icfr)_112
    type: government
    accessed: 2026-12-01
  - id: s5
    title: "Essential Habits for Salesforce Admins: Get the Scoop on Security (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/essential-habits-for-salesforce-admins/get-the-scoop-on-security
    type: official-learning
    accessed: 2026-12-01
  - id: s6
    title: "The Salesforce Admin's Guide to Profiles and Permissions"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2026/the-salesforce-admins-guide-to-profiles-and-permissions
    type: official-blog
    accessed: 2026-12-01
created: 2026-12-01
---

# Separation of Duties

Separation of duties (SoD, also called segregation of duties) is the rule that sensitive work is split so that one person cannot both commit and conceal an error or fraud. NIST's glossary puts it as the principle that no user should be given enough privileges to misuse the system on their own, and illustrates it with payroll: whoever authorizes a paycheck should not also be the one who prepares it.[^s1] NIST takes that definition from SP 800-192, which in turn credits Sandhu and Samarati's 1994 survey of access-control principles.[^s1]

## How it works

The finance view breaks a transaction into stages. Cornell's internal-control guidance lists recording (initiating, submitting, processing), approving (pre-approval and post-entry review), custody of assets, and reconciling, and says no one person should initiate, authorize, record and reconcile a transaction.[^s3] The point is that a second person sees the work and catches mistakes or misstatements the first person made.[^s3]

The security view describes how a system enforces the split. NIST distinguishes **static** SoD, where conflicting roles are defined so that one user can never hold both, from **dynamic** SoD, enforced at the moment of access; the two-person rule is its example of the dynamic form, and it also mentions history-based variants.[^s1] In the federal catalogue the principle is control AC-5 of NIST SP 800-53. The U.S. Department of Education's access-control standard, built from SP 800-53 Rev. 5 controls, shows what implementing it looks like: document every role, its privileges and the duties it must not perform together with the reason they are incompatible, then define system access authorizations that support the separation.[^s2]

## Typical conflicts to separate

The Education standard's organisation-specific overlays give a practical checklist of pairs that should not sit with one person:[^s2]

- Initiating a transaction and approving that same transaction.[^s2]
- Updating vendor or employee records and approving transactions related to those records.[^s2]
- Processing transactions and authorizing access to the system that processes them.[^s2]
- Development roles and production roles for high-value financial systems.[^s2]

It also asks that at least two people take part in each process or sub-process.[^s2]

## When full separation is impractical

Small teams often cannot staff every role separately. Cornell notes that the right split depends on a unit's size and structure and the risk of the transaction, and that where separation is not workable, compensating controls should be used: more management review, rotation of key duties, and documentation of who initiates, processes, approves and reconciles each activity.[^s3] The Education standard lists similar mitigations, including duty rotation, enforced vacations, closer supervision, management review of reconciliations and more frequent audit-log review.[^s2]

## Why auditors care

Under the Sarbanes-Oxley Act, Section 404(a) requires management to assess internal control over financial reporting each year and Section 404(b) requires the external auditor to attest to that assessment.[^s4] A PCAOB speech on ICFR uses inadequate segregation of duties as its example of a material weakness, describing an employee who earns a commission on a sale, approves the related loan agreement and also reconciles the bank account.[^s4] The same speech places such controls within COSO's control-activities component, one of its five components alongside control environment, risk assessment, information and communication, and monitoring.[^s4]

## Applying it in Salesforce

In Salesforce the principle is applied through how access is designed. Salesforce now recommends a permission-set-led model in which profiles hold baseline settings, ideally starting from the Minimum Access – Salesforce profile, and permission sets add access by job function.[^s6] Permission set groups bundle the sets for a persona and can mute individual permissions, which lets an architect build, for example, separate "submit" and "approve" personas from shared building blocks.[^s6] Trailhead's admin security habits add the hygiene that keeps the design honest: remove high-risk permissions from profiles, grant them back only through permission sets as needed, and use tools such as Security Health Check to review the org.[^s5] Mapping each persona to its incompatible duties, as the AC-5 implementation guidance requires, is the design artefact that tells you which sets must never be combined on one user.[^s2][^s6]

## Connections

Separation of duties is **part of** `kt:nist-sp-800-53` as control AC-5, and it sits under `kt:access-control-models`, whose role-based form expresses it as static and dynamic constraints between roles.[^s1][^s2] It is also an instance of the control activities in the `kt:coso-internal-control-framework`, which is why `kt:sarbanes-oxley-act` audits test it and why it features in `kt:governance-risk-and-compliance` programmes.[^s4] It **contrasts with** `kt:principle-of-least-privilege`: least privilege limits how much one person can do, while SoD limits which combinations of duties one person may hold, so a user can satisfy one and still violate the other.[^s1][^s5] In Salesforce, `kt:role-based-access-control` ideas are realised through `kt:permission-sets` and `kt:permission-set-groups`, and `kt:security-health-check` is one of the review tools Trailhead points admins to.[^s5][^s6]

## Sources
[^s1]: NIST CSRC, "Separation of Duty (SOD) - Glossary". https://csrc.nist.gov/glossary/term/separation_of_duty (accessed 2026-12-01)
[^s2]: U.S. Department of Education, "Information Technology (IT) Access Control (AC) Standard, Version 5.5". https://www.ed.gov/media/document/2025-access-control-standards-109732.pdf (accessed 2026-12-01)
[^s3]: Cornell University Division of Financial Services, "Segregation of Duties". https://finance.cornell.edu/node/904268 (accessed 2026-12-01)
[^s4]: PCAOB, "A Layperson's Guide to Internal Control Over Financial Reporting (ICFR)". https://pcaobus.org/news-events/speeches/speech-detail/a-layperson-s-guide-to-internal-control-over-financial-reporting-(icfr)_112 (accessed 2026-12-01)
[^s5]: Salesforce Trailhead, "Essential Habits for Salesforce Admins: Get the Scoop on Security". https://trailhead.salesforce.com/content/learn/modules/essential-habits-for-salesforce-admins/get-the-scoop-on-security (accessed 2026-12-01)
[^s6]: Salesforce Admins, "The Salesforce Admin's Guide to Profiles and Permissions". https://admin.salesforce.com/blog/2026/the-salesforce-admins-guide-to-profiles-and-permissions (accessed 2026-12-01)
