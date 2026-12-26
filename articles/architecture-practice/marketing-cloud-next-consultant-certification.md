---
id: kt:marketing-cloud-next-consultant-certification
type: Certification
title: Marketing Cloud Next Consultant Certification
aliases: [Salesforce Certified Marketing Cloud Next Consultant, Marketing Cloud Next Consultant, MC Next Consultant exam]
domain: architecture-practice
summary: >-
  Salesforce's consultant credential for Marketing Cloud Next: designing data-first marketing solutions on Data 360,
  orchestrating AI-driven campaigns with Agentforce and Flow, and advising on architecture and implementation.
  Separate from the older Marketing Cloud Engagement Consultant exam.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program]
related: [kt:marketing-cloud-next, kt:marketing-cloud-engagement, kt:identity-resolution, kt:data-cloud-segmentation, kt:consent-management-in-data-cloud]
relations:
  - {predicate: contrastsWith, object: kt:marketing-cloud-engagement-consultant-certification}
  - {predicate: dependsOn, object: kt:marketing-cloud-next}
  - {predicate: dependsOn, object: kt:data-cloud}
  - {predicate: dependsOn, object: kt:agentforce}
  - {predicate: dependsOn, object: kt:flow-builder}
sources:
  - id: s1
    title: "Certification - Salesforce Certified Marketing Cloud Next Consultant"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/credentials/marketingcloudnextconsultant
    type: official-learning
    accessed: 2026-12-26
  - id: s2
    title: "Prepare for Your Marketing Cloud Next Consultant Certification"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/trails/prepare-for-your-marketing-cloud-next-consultant-certification
    type: official-learning
    accessed: 2026-12-26
  - id: s3
    title: "Marketing Cloud Next for Marketing Cloud Engagement Foundations: Get to Know Marketing Cloud Next with Marketing Cloud Engagement"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-next-for-marketing-cloud-engagement-foundations/get-to-know-marketing-cloud-next-with-marketing-cloud-engagement
    type: official-learning
    accessed: 2026-12-26
  - id: s4
    title: "Marketing Cloud Next Basics"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-next-basics
    type: official-learning
    accessed: 2026-12-26
  - id: s5
    title: "Marketing Cloud Next Consultant Exam"
    publisher: Vantage Point
    url: https://vantagepoint.io/blog/sf/marketing-cloud-next-consultant-exam
    type: partner
    accessed: 2026-12-26
created: 2026-12-26
---

# Marketing Cloud Next Consultant Certification

The **Salesforce Certified Marketing Cloud Next Consultant** credential is aimed at consultants who design data-first marketing solutions on Data 360, run AI-driven campaigns through Agentforce and Flow, and advise customers on architecture and implementation.[^s1] It belongs to the Salesforce certification program alongside the older Marketing Cloud Engagement Consultant exam, but it tests a different product. Trailhead lists the Agentforce Specialist, Data 360 Consultant, Account Engagement Specialist and Platform Administrator credentials as related certifications.[^s1]

## What the exam is about

Marketing Cloud Next is Salesforce's newer marketing product built on the Salesforce Platform. Trailhead stresses that it does not replace Marketing Cloud Engagement. Instead it adds new capabilities while existing Engagement setups keep running.[^s3] Trailhead describes four layers: Marketing Cloud Engagement as the execution base for journeys, email and channels; a unified data layer with Data 360 built in; next-generation Lightning apps; and Agentforce on top.[^s3] The additions it names include campaign creation and decisioning with Agentforce, cross-cloud orchestration with Flow that reacts to Sales and Service Cloud events, unified customer data, unified reporting and two-way conversational messaging.[^s3] The introductory badge frames the product around actionable data, connected workflows and AI agents.[^s4]

So the credential is less about one marketing tool and more about the platform pieces underneath it: data modeling and identity resolution in Data 360, consent, Flow orchestration, and agents.[^s2]

## How to prepare

The official prep trail runs about 19 hours and is split into seven sections that mirror the exam's themes:[^s2]

| Trail section | Approx. time |
|---|---|
| Explore the Exam Overview (links to the exam guide on Salesforce Help) | 30 min |
| Understand Platform Setup and Governance | 3 h |
| Learn About Consent Management | 2 h 22 min |
| Dive into Data Modeling, Identity Resolution, and Segmentation | 3 h 25 min |
| Configure Campaign Design, Flow Orchestration, and Content | 6 h 35 min |
| Implement Agentforce and AI Innovation | 1 h 30 min |
| Discover Analytics and Performance Insights | 1 h 50 min[^s2] |

Campaign design and Flow orchestration take the largest share of study time, followed by data modeling and segmentation.[^s2] The trail's modules cover setup, email sending, consent fundamentals, Data 360 for Marketing Cloud Next, data activation, content and personalization, campaign optimization with flows, forms and landing pages, and conversational marketing.[^s2] Its listed skills range from data unification and activation and data privacy and governance to agentic AI systems and platform configuration.[^s2]

## Format (unverified against the official guide)

The official exam guide on Salesforce Help did not open during this run, so check it for current details before booking.[^s2] A Salesforce consulting partner summarizing that guide reports the following:[^s5]

- 60 multiple-choice or multiple-select questions plus up to five unscored items, in 105 minutes, with a 72% passing score.[^s5]
- A US$200 registration fee and a US$100 retake fee, plus taxes; no prerequisite credential.[^s5]
- Recommended experience of 6 to 12 months; proctored onsite or online; questions aligned to the Summer '26 release.[^s5]
- Weightings: campaign design, Flow orchestration and content 30%; data modeling, identity resolution and segmentation 25%; setup and governance 13%; consent 13%; Agentforce and AI 11%; analytics 8%.[^s5]

The same source says Salesforce announced the exam in August 2026 and that holders keep it current with one Trailhead maintenance module a year.[^s5]

## Gotchas

- **Two Marketing Cloud consultant exams.** This credential covers Marketing Cloud Next; the Engagement Consultant exam covers Marketing Cloud Engagement tools such as Journey Builder and Contact Builder.[^s1][^s3]
- **Data 360 knowledge matters.** A quarter of the reported weighting sits in data modeling, identity resolution and segmentation, which is Data 360 work rather than classic marketing tooling.[^s2][^s5]

## Connections

The credential sits **broader** under `kt:salesforce-certification-program`.[^s1] It **contrasts with** `kt:marketing-cloud-engagement-consultant-certification`, which tests the older product that Marketing Cloud Next extends rather than replaces.[^s3] It **depends on** knowledge of `kt:marketing-cloud-next` itself and of the platform pieces the product is built from: `kt:data-cloud` (Data 360), `kt:agentforce` and `kt:flow-builder`.[^s1][^s3] It is **related** to `kt:identity-resolution`, `kt:data-cloud-segmentation` and `kt:consent-management-in-data-cloud`, which map to named trail sections, and to `kt:marketing-cloud-engagement`, the execution layer underneath.[^s2][^s3]

## Sources

[^s1]: Trailhead, "Certification - Salesforce Certified Marketing Cloud Next Consultant". https://trailhead.salesforce.com/credentials/marketingcloudnextconsultant (accessed 2026-12-26)
[^s2]: Trailhead, "Prepare for Your Marketing Cloud Next Consultant Certification". https://trailhead.salesforce.com/content/learn/trails/prepare-for-your-marketing-cloud-next-consultant-certification (accessed 2026-12-26)
[^s3]: Trailhead, "Get to Know Marketing Cloud Next with Marketing Cloud Engagement". https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-next-for-marketing-cloud-engagement-foundations/get-to-know-marketing-cloud-next-with-marketing-cloud-engagement (accessed 2026-12-26)
[^s4]: Trailhead, "Marketing Cloud Next Basics". https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-next-basics (accessed 2026-12-26)
[^s5]: Vantage Point, "Marketing Cloud Next Consultant Exam". https://vantagepoint.io/blog/sf/marketing-cloud-next-consultant-exam (accessed 2026-12-26)
