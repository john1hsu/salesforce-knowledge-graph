---
id: kt:nonprofit-success-pack-consultant-certification
type: Certification
title: Nonprofit Success Pack Consultant Certification
aliases: [Salesforce Certified Nonprofit Success Pack Consultant, NPSP Consultant, NPSP Consultant certification, NP-Con-101, Nonprofit Cloud Consultant (NPSP)]
domain: architecture-practice
summary: >-
  Salesforce's consultant credential (exam NP-Con-101) for implementing nonprofit managed-package solutions such as
  the Nonprofit Success Pack; it requires the Administrator certification, its exam closed on August 31, 2026, and it
  retires on February 1, 2027, with the newer Nonprofit Cloud consultant credential named as the path forward.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program]
related: [kt:nonprofit-success-pack, kt:agentforce-nonprofit, kt:duplicate-management]
relations:
  - {predicate: dependsOn, object: kt:platform-administrator-certification}
  - {predicate: contrastsWith, object: kt:agentforce-nonprofit-consultant-certification}
sources:
  - id: s1
    title: "Salesforce Certified Nonprofit Success Pack Consultant Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298973&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-27
  - id: s2
    title: "2027 Certification Retirements FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005360289&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-27
  - id: s3
    title: "Meet Nonprofit Success Pack (Nonprofit Success Pack Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/nonprofit-success-pack-basics/meet-nonprofit-success-pack
    type: official-learning
    accessed: 2026-12-27
  - id: s4
    title: "NPSP Data Model: Accounts, Contacts, Opportunities"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/content/learn/modules/nonprofit-success-pack-administration-basics/understand-the-npsp-data-model
    type: official-learning
    accessed: 2026-12-27
  - id: s5
    title: "Salesforce Certification Lifecycle"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-certification-lifecycle/
    type: official-blog
    accessed: 2026-12-27
created: 2026-12-27
---

# Nonprofit Success Pack Consultant Certification

The **Salesforce Certified Nonprofit Success Pack Consultant** credential (exam code NP-Con-101) is aimed at consultants with nonprofit-sector experience who implement Salesforce's nonprofit managed packages, the Nonprofit Success Pack (NPSP) among them, in a customer-facing role.[^s1] The exam covers the managed-package solutions only, not Salesforce's newer integrated platform solution for nonprofits.[^s1] NPSP itself is a free, open-source managed package that adds household accounts, relationships and affiliations, donation record types, recurring donations, gift allocations and soft credits on top of standard Salesforce objects.[^s3][^s4]

## Retirement status

The credential is one of 24 Salesforce certifications that retire on February 1, 2027.[^s2] Registration closed on July 24, 2026 and the last day to sit the exam was August 31, 2026; failed candidates could not book a retake after the registration deadline.[^s2] Holders keep it on their Trailblazer profile, marked as retired from the retirement date; Salesforce states a retired certification remains valid and needs no further maintenance, but printed or downloadable certificates stop after that date.[^s2][^s5] Salesforce adds that retired credentials no longer appear on its public certification verification page.[^s5] For a path forward, the FAQ points NPSP consultants to the newer Nonprofit Cloud Consultant (NPC) certification, exam NP-Con-102.[^s2]

The product context explains the retirement: Trailhead notes that since December 2025 NPSP is no longer offered as a preconfigured package in production orgs, and that Nonprofit Cloud has been renamed Agentforce Nonprofit.[^s3] NPSP can still be installed, so many existing nonprofit orgs continue to run it.[^s3]

## Who it was for

The guide expected two to five years of senior nonprofit-sector experience and listed roles such as project manager, business analyst, solution architect, senior administrator, developer, technical architect and data migration specialist.[^s1] Candidates were not expected to write code from scratch, lead pricing discussions or build code-based integrations.[^s1]

## Exam format

As published in the exam guide, checked during Winter '27:[^s1]

| Item | Value |
|---|---|
| Questions | About 60 multiple-choice or multiple-select, plus up to five unscored |
| Time | 105 minutes |
| Passing score | 67% |
| Registration fee | US$200 plus applicable taxes |
| Retake fee | US$100 plus applicable taxes |
| Delivery | Proctored, at a testing center or online |
| Reference material | None allowed |
| Prerequisite | Salesforce Administrator certification |
| Release alignment | Summer '22[^s1] |

## Exam outline

| Section | Weight | What it asked of you |
|---|---|---|
| Domain Expertise | 20% | Fundraising, marketing, program and volunteer solutions, and nonprofit resources |
| Nonprofit Cloud Product Configuration | 22% | NPSP settings, fundraising setup, installation, error triage, release impact, security model |
| Implementation Strategies and Best Practices | 18% | Running the engagement, turning requirements into design, change management, testing and deployment |
| Solution Design | 20% | Choosing declarative, custom code or third-party options and weighing trade-offs |
| Integration and Data Management | 15% | Data tools, migration and integration strategy, duplicate management |
| Analytics | 5% | Choosing an analytics solution[^s1] |

Configuration carried the most weight, but solution design and domain expertise together made up 40%, so the exam tested consulting judgment as much as NPSP settings.[^s1]

## Gotchas for architects and hiring managers

- **Valid but frozen.** After February 1, 2027 the credential still counts, but it no longer tracks product changes through maintenance.[^s2]
- **Dated content.** Questions aligned to Summer '22, so the credential predates the NPSP availability change and the Agentforce Nonprofit rename.[^s1][^s3]
- **Different data models.** An NPSP holder knows the household-account model built by the managed package, which is not the same as the integrated Agentforce Nonprofit platform solution the exam excluded.[^s1][^s4]
- **Maintenance was indirect.** The guide tied yearly upkeep to the Administrator maintenance module rather than an NPSP-specific one.[^s1]

## Connections

- **broader → `kt:salesforce-certification-program`**: one of the program's credentials, retiring in its 2027 wave.[^s2]
- **dependsOn → `kt:platform-administrator-certification`**: the required prerequisite, whose maintenance also kept this credential current.[^s1]
- **related → `kt:nonprofit-success-pack`**: the managed package the exam is built around.[^s1][^s3]
- **related → `kt:agentforce-nonprofit`**: the renamed Nonprofit Cloud that replaces NPSP for new production orgs.[^s3]
- **related → `kt:duplicate-management`**: an explicit objective in the integration and data management section.[^s1]
- **contrastsWith → `kt:agentforce-nonprofit-consultant-certification`**: the NP-Con-102 credential for the platform solution, which the FAQ names as the path forward.[^s2]

## Sources

[^s1]: Salesforce Help, "Salesforce Certified Nonprofit Success Pack Consultant Exam Guide". https://help.salesforce.com/s/articleView?id=005298973&language=en_US&type=1 (accessed 2026-12-27)
[^s2]: Salesforce Help, "2027 Certification Retirements FAQ". https://help.salesforce.com/s/articleView?id=005360289&language=en_US&type=1 (accessed 2026-12-27)
[^s3]: Trailhead, "Meet Nonprofit Success Pack (Nonprofit Success Pack Basics)". https://trailhead.salesforce.com/content/learn/modules/nonprofit-success-pack-basics/meet-nonprofit-success-pack (accessed 2026-12-27)
[^s4]: Trailhead, "NPSP Data Model: Accounts, Contacts, Opportunities". https://trailhead.salesforce.com/en/content/learn/modules/nonprofit-success-pack-administration-basics/understand-the-npsp-data-model (accessed 2026-12-27)
[^s5]: Salesforce, "Salesforce Certification Lifecycle". https://www.salesforce.com/blog/salesforce-certification-lifecycle/ (accessed 2026-12-27)
