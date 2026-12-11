---
id: kt:superbadges
type: Feature
title: Superbadges
aliases: [Trailhead superbadges, superbadge, superbadge units, super sets]
domain: clouds-and-products
summary: >-
  Trailhead's hands-on, scenario-based skills assessments: unlike step-by-step modules, each superbadge presents a
  business use case and checks the learner's own configuration or code in a dedicated org, now in a short 1–3 hour
  format with recommended (not required) prerequisite learning.
release: "Winter '27"
status: current
broader: [kt:trailhead]
related: [kt:trailhead-playground, kt:developer-edition, kt:approval-processes, kt:trailblazer-community]
relations:
  - {predicate: partOf, object: kt:trailhead}
  - {predicate: enables, object: kt:salesforce-certification-program}
  - {predicate: dependsOn, object: kt:developer-edition}
sources:
  - id: s1
    title: "The Next Evolution of Superbadges on Trailhead"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-superbadges-on-trailhead/
    type: official-blog
    accessed: 2026-12-11
  - id: s2
    title: "How to Stand Out in the AI Era with Superbadges"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/advance-career-superbadges-super-sets/
    type: official-blog
    accessed: 2026-12-11
  - id: s3
    title: "Get Ready for the Superbadge: Approval Process Management"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/superbadges/superbadge_ap_management_sbu/superbadge-approval-process-management-get-ready
    type: official-learning
    accessed: 2026-12-11
  - id: s4
    title: "Superbadges and the Salesforce Credentialing Program"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/superbadge-cred-security-quick-look/superbadges-and-the-salesforce-credentialing-program
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Superbadges

A superbadge is a type of Trailhead content that assesses whether a learner can apply Salesforce skills, rather than teaching them. Trailhead describes it as different from its other learning: a hands-on technical skills assessment built around a realistic business scenario.[^s3] Salesforce frames superbadges as product-based challenges in which learners solve real business problems by doing the work themselves.[^s2]

## How it works

Each superbadge opens with a "Get Ready" unit that sets out the assessment objectives, recommended learning, prework and notes, the use case, and the challenges to complete. In the Approval Process Management superbadge, for example, the objectives are to create an approval process and then modify it, and the Get Ready challenge is worth 100 points.[^s3] Unlike module challenges, superbadge challenges are not step-by-step; they describe requirements and leave the design to the learner, so they often take longer than ordinary units.[^s3]

Work is checked in an org connected to Trailhead. Some superbadges need a special Developer Edition org that comes pre-configured with sample data and is signed up through a link on the Get Ready page, rather than a standard Trailhead Playground. If that org is not used for 30 days, Trailhead may ask the learner to reconnect it.[^s3] Each superbadge also has a Trailhead Challenge Help article for troubleshooting the checks.[^s3]

## The 2025 redesign

Salesforce reworked superbadges in 2025. The former superbadge units, short scenario assessments, were rebranded as superbadges that take about one to three hours. All long-format superbadges (six hours or more) were retired, along with super sets (bundles of related superbadges) and multiple-choice capstones; the term "super sets" is no longer used.[^s1] Superbadges and super sets earned before the change stay on the learner's Trailblazer profile, and the points earned are kept.[^s1]

Prerequisites no longer gate access. Each superbadge now lists recommended learning that the learner can skip, and quizzes were removed.[^s1][^s2] Salesforce says a learner with the recommended experience should finish a superbadge in about one to three hours.[^s2] Newer superbadges cover AI topics, such as Agentforce for Service and Prompt Builder Templates.[^s1]

## Credential status and collaboration rules

The policy on credential status and collaboration has changed, and older Trailhead pages still show the earlier rules. The Credentialing Program module described superbadges as credentials that test skills at the product specialist level. It banned collaborating on solutions, and violations could lead to revoked certifications and superbadges.[^s4] The 2025 announcement says superbadges are no longer considered credentials. It also says the security policy now allows collaboration, though Trailblazers are advised not to post videos or full solutions.[^s1] Salesforce's 2026 career guidance recommends finishing superbadges independently when they are meant to show employers what you can do.[^s2]

## Limits and gotchas

- Retired long-format superbadges cannot be started. Guides that point learners to them are out of date.[^s1]
- A special superbadge org that goes unused for 30 days may need to be reconnected to Trailhead before challenges can be checked.[^s3]
- Superbadges test general platform features as written in the scenario. For example, the Approval Process Management superbadge uses classic approval processes and suggests also looking at flow-based approvals.[^s3]
- Recommended learning is optional, but skipping it makes the open-ended challenges harder.[^s1][^s3]

## When to use it

Superbadges suit learners who have finished modules and want to practice applying a feature end to end, which is useful before a certification exam or a job interview.[^s2] Because they no longer count as formal credentials, the **Salesforce Certification Program** (`kt:salesforce-certification-program`) remains the way to prove skills formally.[^s1]

## Connections

Superbadges are part of **Trailhead** (`kt:trailhead`), alongside modules, projects and trails.[^s2] Their challenges run in a **Trailhead Playground** (`kt:trailhead-playground`) or a specially configured **Developer Edition** (`kt:developer-edition`) org.[^s3] Many map to specific features, such as **approval processes** (`kt:approval-processes`).[^s3] They help learners prepare for the **Salesforce Certification Program**, and the rules on discussing solutions in the **Trailblazer Community** (`kt:trailblazer-community`) have loosened since 2025.[^s1][^s4]

## Sources
[^s1]: Salesforce, "The Next Evolution of Superbadges on Trailhead". https://www.salesforce.com/blog/salesforce-superbadges-on-trailhead/ (accessed 2026-12-11)
[^s2]: Salesforce, "How to Stand Out in the AI Era with Superbadges". https://www.salesforce.com/blog/advance-career-superbadges-super-sets/ (accessed 2026-12-11)
[^s3]: Trailhead, "Get Ready for the Superbadge: Approval Process Management". https://trailhead.salesforce.com/content/learn/superbadges/superbadge_ap_management_sbu/superbadge-approval-process-management-get-ready (accessed 2026-12-11)
[^s4]: Trailhead, "Superbadges and the Salesforce Credentialing Program". https://trailhead.salesforce.com/content/learn/modules/superbadge-cred-security-quick-look/superbadges-and-the-salesforce-credentialing-program (accessed 2026-12-11)
