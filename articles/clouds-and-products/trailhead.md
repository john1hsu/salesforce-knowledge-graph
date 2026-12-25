---
id: kt:trailhead
type: Product
title: Trailhead
aliases: [Salesforce Trailhead, Trailhead learning platform, Trailhead GO]
domain: clouds-and-products
summary: >-
  Salesforce's free online learning platform, organized into modules, projects, superbadges, trails and trailmixes
  that award badges, points and Trailblazer ranks, with hands-on challenges graded in a Trailhead Playground org.
release: "Winter '27"
status: current
broader: [kt:salesforce-ecosystem]
related: [kt:salesforce-certification-program, kt:developer-edition, kt:trailblazer-community, kt:change-management-and-adoption]
relations:
  - {predicate: hasPart, object: kt:trailhead-playground}
  - {predicate: hasPart, object: kt:superbadges}
  - {predicate: enables, object: kt:salesforce-certification-program}
  - {predicate: integratesWith, object: kt:agentexchange}
sources:
  - id: s1
    title: "Navigate Trailhead (Trailhead Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/trailhead_basics/get-started-with-trailhead
    type: official-learning
    accessed: 2026-12-07
  - id: s2
    title: "Learn About Trailblazer Ranks (Improve Salesforce Skills with Trailblazer Learning Ranks)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/trailhead-road-to-ranger/learn-about-trailblazer-ranks
    type: official-learning
    accessed: 2026-12-07
  - id: s3
    title: "Create a Trailhead Playground (Set Up Your Training Playground for Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/trailhead_playground_management/create-a-trailhead-playground
    type: official-learning
    accessed: 2026-12-07
  - id: s4
    title: "What is Trailhead? All About Salesforce's Free Online Learning Platform"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/what-is-trailhead/
    type: official-blog
    accessed: 2026-12-07
  - id: s5
    title: "Get Started Using Trailhead in Your Company (Unlock the Benefits of Learning with Trailhead Resources)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/trailhead-for-companies/get-started-using-trailhead-in-your-company
    type: official-learning
    accessed: 2026-12-07
  - id: s6
    title: "Explore Available Developer Environments (Get Started with Developer Environments for Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/environments-for-developers/explore-available-developer-environments
    type: official-learning
    accessed: 2026-12-07
created: 2026-12-07
exam_checked: 2026-12-25
---

# Trailhead

**Trailhead** is Salesforce's free online learning platform. Anyone can sign up without owning a Salesforce CRM account, and the content is also available on mobile through the Trailhead GO app for iOS and Android.[^s4] It is the main self-service route into the ecosystem for admins, developers, architects and business users, and it is where much of the preparation and maintenance work for Salesforce credentials happens.[^s2][^s4]

## How the content is organized

Trailhead's learning content comes in a few building blocks that nest into larger paths.[^s1][^s5]

- **Modules** are short sets of units on one topic; each unit ends with a quiz or a hands-on challenge.[^s1][^s4]
- **Projects** are step-by-step, hands-on exercises carried out in a Trailhead Playground org.[^s1][^s4]
- **Superbadges** ask the learner to apply several skills to a realistic business scenario rather than follow guided steps.[^s1][^s5]
- **Trails** are guided paths curated by Salesforce that combine modules and projects for a role or goal.[^s1][^s5]
- **Trailmixes** are custom playlists of badges, trails and superbadges that any user or company can build and share.[^s1][^s5]

Salesforce also groups content into Trailblazer Quests and a separate AI track of Agentblazer Statuses, where each status must be finished before the next unlocks.[^s4]

## Badges, points and ranks

Completing a module or project awards a badge plus points, and both count toward a **Trailblazer rank**.[^s2] A new account starts as a Scout with no badges or points, and the first badge makes the learner a Hiker.[^s2] The company-onboarding unit lists the intermediate ranks Explorer, Adventurer, Mountaineer and Expeditioner, with thresholds rising from 5 badges and 3,000 points up to 50 badges and 35,000 points.[^s5] Ranger requires 100 badges and 50,000 points and was the top rank for the platform's first eight years.[^s2] In 2022 Salesforce added multi-star Ranger tiers, each needing another 100 badges and 50,000 points, capped by All Star Ranger at 600 or more badges and 300,000 or more points.[^s2][^s5]

## Hands-on orgs: the Trailhead Playground

Hands-on challenges are checked against a real org. The default is a **Trailhead Playground**, a Developer Edition-style org preloaded with Trailhead-specific data and a package used to verify challenge work.[^s3][^s6] A learner creates one from the org picker on a challenge by choosing Create Playground, naming it and confirming; an existing Developer Edition org can be connected instead.[^s3] Playgrounds do not expire while they continue to be used, but they carry some limits, and certain feature-specific badges require a dedicated trial org, such as an Agentforce-enabled org.[^s3] Like Developer Edition orgs, playgrounds cannot create sandboxes, because sandboxes can only be spun off from a production org.[^s6]

## Trailhead for companies

Organizations use Trailhead to onboard and upskill employees: the free Trail Tracker app from AgentExchange tracks employee progress in the company's own org, can assign badges and trailmixes, adds an overview dashboard and exposes completion data through an sObject API.[^s5] For expert-led classes, Salesforce points learners to **Trailhead Academy**, while certification pages are reached from the Trailhead credentials site.[^s2][^s5]

## Gotchas

- Badge counts and ranks measure breadth of completed content, not proficiency; superbadges and certifications are the stronger signals of applied skill.[^s1][^s5]
- Use a playground in the same language as the challenge, and keep track of which playground was used, since challenges are verified against the selected org.[^s3]
- A playground is a learning org, not a delivery environment; for team development use sandboxes or scratch orgs, which have different refresh, storage and expiry rules.[^s6]

## Connections

Trailhead sits within the wider **Salesforce ecosystem** (`kt:salesforce-ecosystem`) as its learning layer.[^s4] It enables the **Salesforce Certification Program** (`kt:salesforce-certification-program`) by building the skills its exams test and linking learners to certification pages and Trailhead Academy's expert-led classes.[^s2][^s5] Its **Trailhead Playground** (`kt:trailhead-playground`) is a specialized **Developer Edition** (`kt:developer-edition`) org.[^s3][^s6] **Superbadges** (`kt:superbadges`) are one of its three core content formats.[^s5] Trail Tracker links it to **AgentExchange** (`kt:agentexchange`), and assigning trailmixes is a common tactic in **change management and adoption** (`kt:change-management-and-adoption`) programs.[^s5] Peer help and study groups live in the **Trailblazer Community** (`kt:trailblazer-community`).[^s1][^s4]

## Sources

[^s1]: Trailhead, "Navigate Trailhead (Trailhead Basics)". https://trailhead.salesforce.com/content/learn/modules/trailhead_basics/get-started-with-trailhead (accessed 2026-12-07)
[^s2]: Trailhead, "Learn About Trailblazer Ranks". https://trailhead.salesforce.com/content/learn/modules/trailhead-road-to-ranger/learn-about-trailblazer-ranks (accessed 2026-12-07)
[^s3]: Trailhead, "Create a Trailhead Playground". https://trailhead.salesforce.com/content/learn/modules/trailhead_playground_management/create-a-trailhead-playground (accessed 2026-12-07)
[^s4]: Salesforce, "What is Trailhead? All About Salesforce's Free Online Learning Platform". https://www.salesforce.com/blog/what-is-trailhead/ (accessed 2026-12-07)
[^s5]: Trailhead, "Get Started Using Trailhead in Your Company". https://trailhead.salesforce.com/content/learn/modules/trailhead-for-companies/get-started-using-trailhead-in-your-company (accessed 2026-12-07)
[^s6]: Trailhead, "Explore Available Developer Environments". https://trailhead.salesforce.com/content/learn/modules/environments-for-developers/explore-available-developer-environments (accessed 2026-12-07)
