---
id: kt:marketing-cloud-account-engagement-consultant-certification
type: Certification
title: Marketing Cloud Account Engagement Consultant Certification
aliases: [Salesforce Certified Marketing Cloud Account Engagement Consultant, Account Engagement Consultant, MCAE Consultant, Pardot Consultant certification, Salesforce Certified Pardot Consultant]
domain: architecture-practice
summary: >-
  Salesforce's consultant credential for designing and implementing Marketing Cloud Account Engagement (formerly
  Pardot) solutions; it requires the Account Engagement Specialist certification, its exam closed on August 31, 2026,
  and the credential retires on February 1, 2027, with its skills slated for an Agentforce Marketing certification.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program]
related: [kt:marketing-cloud-account-engagement, kt:engagement-studio, kt:prospect-scoring-and-grading, kt:b2b-marketing-analytics]
relations:
  - {predicate: dependsOn, object: kt:marketing-cloud-account-engagement-specialist-certification}
  - {predicate: contrastsWith, object: kt:marketing-cloud-engagement-consultant-certification}
  - {predicate: contrastsWith, object: kt:marketing-cloud-next-consultant-certification}
sources:
  - id: s1
    title: "Salesforce Certified Marketing Cloud Account Engagement Consultant Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298951&type=1&language=en_US
    type: official-learning
    accessed: 2026-12-27
  - id: s2
    title: "2027 Certification Retirements FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005360289&type=1&language=en_US
    type: official-learning
    accessed: 2026-12-27
  - id: s3
    title: "Certification - Salesforce Certified Marketing Cloud Account Engagement Specialist"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/credentials/pardotspecialist
    type: official-learning
    accessed: 2026-12-27
  - id: s4
    title: "Market to Your Customers with Account Engagement"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=mktg.bundle_pardot_parent.htm&type=5&language=en_US
    type: official-docs
    accessed: 2026-12-27
created: 2026-12-27
---

# Marketing Cloud Account Engagement Consultant Certification

The **Salesforce Certified Marketing Cloud Account Engagement Consultant** credential shows that a consultant can design and implement Account Engagement solutions that meet a customer's business requirements.[^s3] Account Engagement, formerly Pardot, is Salesforce's B2B marketing automation and sales-alignment suite, sold with Sales Cloud, Service Cloud or CRM licenses in Professional, Enterprise, Performance and Unlimited editions.[^s4] Where the Specialist exam tests running campaigns, this one tests the consultant's judgment: assessing a customer's landscape, configuring the account and choosing the right automation.[^s1]

## Retirement status

The credential is one of 24 certifications Salesforce retires on February 1, 2027.[^s2] Registration closed on July 24, 2026 and the last day to sit the exam was August 31, 2026, so the exam can no longer be taken.[^s1] Existing holders keep it on their Trailblazer profile, marked as retired from the retirement date; Salesforce says a retired certification is still valid, maintenance is no longer required, and printed or downloadable certificates stop after that date.[^s2] For a path forward, Salesforce says it is folding these skills into an upcoming Agentforce Marketing certification announced for late 2026.[^s2] The prerequisite Specialist credential is not on the retirement list.[^s2]

## Who it was for

The exam guide aims at candidates with roughly 12 months or more of hands-on experience implementing and administering the Account Engagement Lightning App and the Salesforce Platform, plus facilitation and consultative skills.[^s1] Candidates were expected to map marketing-to-sales goals onto Account Engagement features, plan data and content migration, design lead qualification and nurturing, organize divisions with Business Units, manage record sync and user governance, and set up B2B Marketing Analytics reporting.[^s1] The guide excluded recommendations on Salesforce workflow, Process Builder or triggers, and troubleshooting a customer's DNS, web host or CMS.[^s1]

## Exam format

As published in the exam guide, checked during Winter '27:[^s1]

| Item | Value |
|---|---|
| Questions | 60 multiple-choice or multiple-select, plus up to five unscored |
| Time | 105 minutes |
| Passing score | 68% |
| Registration fee | US$200 plus applicable taxes |
| Retake fee | US$100 plus applicable taxes |
| Delivery | Proctored, at a testing center or online |
| Reference material | None allowed |
| Prerequisite | Marketing Cloud Account Engagement Specialist certification |
| Release alignment | Summer '23[^s1] |

## Exam outline

| Section | Weight | What it asked of you |
|---|---|---|
| Evaluation | 17% | Assess the customer's Salesforce and Account Engagement landscape and recommend a path |
| Account Configuration | 20% | Explain setup implications, protect data integrity in migration, design access strategy |
| Automating Business Processes | 17% | Pick automation rules, segmentation rules, dynamic lists or completion actions; design nurturing |
| Email Marketing | 10% | Apply email standards and best practices |
| Lead Management | 14% | Lead generation, qualification thresholds and routing of qualified leads |
| Personalizing the Prospect Experience | 8% | Personalization and consent management strategy |
| Reporting, Metrics and Analytics | 11% | Reporting setup and choosing a reporting method |
| Sales Emails and Alerts | 3% | Configure them for sales users and explain their value[^s1] |

Account configuration carried the most weight, which reflects the consultant's focus on setup, migration and governance rather than day-to-day campaign work.[^s1]

## Gotchas for architects and hiring managers

- **Valid but frozen.** After February 1, 2027 the credential still counts as valid, but it shows as retired and no longer tracks new features through maintenance badges.[^s2]
- **Dated content.** The exam aligned to Summer '23, so it predates newer Account Engagement features such as Agentforce actions and the Data 360 connection that now appear in the product documentation.[^s1][^s4]
- **Prerequisite chain.** Earning it required the Specialist credential first, and the guide tied yearly maintenance to the Specialist maintenance badge.[^s1]
- **Similar names.** Marketing Cloud Engagement Consultant and Marketing Cloud Next Consultant are separate credentials for other products; this exam's outline covers only Account Engagement.[^s1]

## Connections

- **broader → `kt:salesforce-certification-program`**: one of the program's credentials, and part of its 2027 retirement wave.[^s2]
- **dependsOn → `kt:marketing-cloud-account-engagement-specialist-certification`**: the required prerequisite, which stays active.[^s1][^s2]
- **related → `kt:marketing-cloud-account-engagement`**: the product the exam covers end to end.[^s4]
- **related → `kt:engagement-studio`** and **`kt:prospect-scoring-and-grading`**: the nurturing and qualification tools behind the automation and lead management sections.[^s1][^s4]
- **related → `kt:b2b-marketing-analytics`**: candidates had to set up and read its reports and dashboards.[^s1]
- **contrastsWith → `kt:marketing-cloud-engagement-consultant-certification`** and **`kt:marketing-cloud-next-consultant-certification`**: consultant credentials for other marketing products, easy to confuse with this one, whereas this outline stays within Account Engagement.[^s1]

## Sources

[^s1]: Salesforce Help, "Salesforce Certified Marketing Cloud Account Engagement Consultant Exam Guide". https://help.salesforce.com/s/articleView?id=005298951&type=1&language=en_US (accessed 2026-12-27)
[^s2]: Salesforce Help, "2027 Certification Retirements FAQ". https://help.salesforce.com/s/articleView?id=005360289&type=1&language=en_US (accessed 2026-12-27)
[^s3]: Trailhead, "Certification - Salesforce Certified Marketing Cloud Account Engagement Specialist". https://trailhead.salesforce.com/credentials/pardotspecialist (accessed 2026-12-27)
[^s4]: Salesforce Help, "Market to Your Customers with Account Engagement". https://help.salesforce.com/s/articleView?id=mktg.bundle_pardot_parent.htm&type=5&language=en_US (accessed 2026-12-27)
