---
id: kt:business-analyst-certification
type: Certification
title: Business Analyst Certification
aliases: [Salesforce Certified Business Analyst, Salesforce BA certification, BA-201]
domain: architecture-practice
summary: >-
  Salesforce's credential for people who discover business needs, map processes, write requirements and user stories,
  and support user acceptance on Salesforce projects, earned through a 60-question proctored exam with no prerequisite
  certification.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program]
related: [kt:business-analyst, kt:stakeholder-mapping, kt:requirements-gathering, kt:user-stories, kt:business-process-mapping, kt:platform-administrator-certification]
sources:
  - id: s1
    title: "Salesforce Certified Business Analyst Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298939&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Get Started with Salesforce Business Analyst Certification Prep"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/get-started-with-salesforce-business-analyst-certification-prep
    type: official-learning
    accessed: 2026-12-15
  - id: s3
    title: "Certification - Salesforce Certified Business Analyst"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/credentials/businessanalyst
    type: official-learning
    accessed: 2026-12-15
  - id: s4
    title: "Business Analyst Certification Maintenance (Summer '26)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005388341&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Salesforce Certification Maintenance Schedule"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298922&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Stay Updated on Business Analyst Certification for Summer '26"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/business-analyst-certification-maintenance-summer-26/maintain-your-business-analyst-certification-for-summer-26
    type: official-learning
    accessed: 2026-12-15
  - id: s7
    title: "Explore User Acceptance (Cert Prep: Salesforce Business Analyst)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/explore-user-acceptance
    type: official-learning
    accessed: 2026-12-15
created: 2026-12-15
---

# Business Analyst Certification

The **Salesforce Certified Business Analyst** credential validates the analysis side of a Salesforce project: understanding business needs, capturing requirements and working with stakeholders on solutions that improve the business.[^s3] It tests method and judgement more than configuration. Custom code, technical solution design and ongoing tool administration are all outside its stated scope.[^s1]

## Who it is for

The exam guide targets people with two years of business analyst experience, including delivering process improvements, plus two years on the Salesforce Platform.[^s1][^s2] It names a wide set of job roles, among them consultant, business systems analyst, product owner, CRM manager and Salesforce administrator.[^s1] There is no prerequisite certification, so the experience figures describe the intended candidate rather than an entry gate.[^s1]

## Exam format

As published in the exam guide and checked for Winter '27:[^s1]

| Item | Value |
|---|---|
| Questions | 60 multiple-choice, plus up to five unscored |
| Time | 105 minutes |
| Passing score | 72% |
| Registration fee | US$200 plus applicable taxes |
| Retake fee | US$100 plus applicable taxes |
| Delivery | Proctored, at a testing center or online |
| Reference material | None allowed |
| Prerequisite | None[^s1] |

## Exam outline

| Section | Weight | What it asks of you |
|---|---|---|
| Collaboration with Stakeholders | 23% | Pick elicitation techniques, move from current to future state, reconcile competing priorities |
| Customer Discovery | 17% | Scope work from business goals, assess the org, plan activities by lifecycle phase |
| Requirements | 18% | Separate scope, requirements and user stories; validate and prioritize |
| User Stories | 18% | Structure stories and write acceptance criteria ready for development |
| Business Process Mapping | 12% | Break down complex processes and show a future state |
| Development Support and User Acceptance | 12% | Validate delivery and user acceptance testing against requirements[^s1] |

Stakeholder work is the largest section, and requirements and user stories together make up 36% of the exam. Keeping documentation in a version-controlled repository appears in three sections: process mapping, requirements and user stories.[^s1]

## Scope boundaries

The guide separates what a candidate may need help with from what is not expected at all, which is useful when judging scenario answers.[^s1]

- **May need assistance:** negotiating stakeholder conflict, setting business priorities, designing and implementing business solutions, and signing off on user acceptance testing.[^s1]
- **Not expected:** project management, change management, building return-on-investment cases, custom code, technical solution design, and legal or compliance matters.[^s1]

## Preparation

Trailhead's *Cert Prep: Salesforce Business Analyst* module has one unit per exam section, with practice questions, flashcards and links to further study.[^s2] The exam guide recommends it alongside a curated trailmix and hands-on experience.[^s1]

The two official outlines differ slightly. The prep module calls the last section "User Acceptance" and includes making a go/no-go release decision.[^s7] The exam guide calls it "Development Support and User Acceptance" and frames it as validating delivery and testing against requirements.[^s1] Treat the exam guide as the controlling outline and use the module for practice.

## Maintenance and gotchas

- **Yearly badge.** Holders must complete the Business Analyst maintenance badge on Trailhead once a year, or the certification expires.[^s1]
- **Current deadline.** Anyone who earned the credential on or before August 24, 2026 must pass the Summer '26 badge by August 20, 2027.[^s4] Salesforce notes that schedule dates can change.[^s5]
- **Late completion.** A recently expired holder can request reinstatement through a support case, reviewed individually. After more than one missed cycle, the exam must be retaken.[^s5]
- **Maintenance covers newer topics than the exam.** The guide says questions align to Winter '25.[^s1] The Summer '26 badge covers choosing between Flow or Apex and Agentforce, using reasoning traces in acceptance testing, and grounding in Data 360.[^s6]

## When to pursue it

Choose it when your work is discovery, process and requirements, whatever your job title. If you mainly configure and run an org, the Platform Administrator credential is the closer match; Trailhead lists it as a related certification, along with several consultant credentials.[^s3] The exclusions also make this a poor proxy for project management or solution architecture skill.[^s1]

## Connections

- **broader → `kt:salesforce-certification-program`**: it is one credential in Salesforce's catalogue and follows the shared yearly maintenance schedule.[^s5]
- **related → `kt:business-analyst`**: the role this exam validates; the role article covers the day-to-day work, while this one covers the credential.[^s3]
- **related → `kt:stakeholder-mapping`**: identifying key stakeholders and planning discovery around them falls in the heaviest section.[^s1]
- **related → `kt:requirements-gathering`, `kt:user-stories`, `kt:business-process-mapping`**: each matches an outline section, worth 18%, 18% and 12% respectively.[^s1]
- **related → `kt:platform-administrator-certification`**: a related credential aimed at configuring the platform.[^s3]
- **covers → `kt:user-acceptance-testing`**: supporting and validating acceptance testing is part of the final section, so that article links here with `coveredBy`.[^s1][^s7]

## Sources

[^s1]: Salesforce Help, "Salesforce Certified Business Analyst Exam Guide". https://help.salesforce.com/s/articleView?id=005298939&type=1 (accessed 2026-12-15)
[^s2]: Trailhead, "Get Started with Salesforce Business Analyst Certification Prep". https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/get-started-with-salesforce-business-analyst-certification-prep (accessed 2026-12-15)
[^s3]: Trailhead, "Certification - Salesforce Certified Business Analyst". https://trailhead.salesforce.com/en/credentials/businessanalyst (accessed 2026-12-15)
[^s4]: Salesforce Help, "Business Analyst Certification Maintenance (Summer '26)". https://help.salesforce.com/s/articleView?id=005388341&language=en_US&type=1 (accessed 2026-12-15)
[^s5]: Salesforce Help, "Salesforce Certification Maintenance Schedule". https://help.salesforce.com/s/articleView?id=005298922&language=en_US&type=1 (accessed 2026-12-15)
[^s6]: Trailhead, "Stay Updated on Business Analyst Certification for Summer '26". https://trailhead.salesforce.com/content/learn/modules/business-analyst-certification-maintenance-summer-26/maintain-your-business-analyst-certification-for-summer-26 (accessed 2026-12-15)
[^s7]: Trailhead, "Explore User Acceptance (Cert Prep: Salesforce Business Analyst)". https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/explore-user-acceptance (accessed 2026-12-15)
