---
id: kt:engagement-studio
type: Feature
title: Engagement Studio
aliases: [Pardot Engagement Studio, Account Engagement Engagement Studio, engagement program, engagement programs]
domain: clouds-and-products
summary: >-
  The lead-nurturing builder in Marketing Cloud Account Engagement (formerly Pardot), where prospects from a
  recipient list move through a branching program of action, trigger, rule and end steps with configurable waits.
release: "Winter '27"
status: current
broader: [kt:marketing-cloud-account-engagement]
related: [kt:campaigns-and-campaign-members, kt:einstein-engagement-frequency, kt:flow-builder]
relations:
  - {predicate: partOf, object: kt:marketing-cloud-account-engagement}
  - {predicate: contrastsWith, object: kt:journey-builder}
  - {predicate: integratesWith, object: kt:invocable-actions-api}
  - {predicate: coveredBy, object: kt:marketing-cloud-account-engagement-specialist-certification}
sources:
  - id: s1
    title: "Engagement Studio Implementation Guide (Winter '27)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/pardot_engagement_studio_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Engagement Studio Overview"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=mktg.pardot_engagement_studio_overview.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "How Wait Periods Work in Engagement Programs"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=pardot_how_does_time_work_in_engagement_studio.htm&language=en_US&type=0
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Learn About Actions, Triggers and Rules (Engagement Studio)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/pardot-engagement-studio-lightning/learn-about-actions-triggers-and-rules-lightning
    type: official-learning
    accessed: 2026-12-17
  - id: s5
    title: "External Actions (Account Engagement API)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/marketing/pardot/guide/external-actions-guide.html
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Discover Salesforce Marketing Solutions (Salesforce Marketing Cloud Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-marketing-cloud-quick-look/discover-salesforce-marketing-solutions
    type: official-learning
    accessed: 2026-12-17
  - id: s7
    title: "Salesforce Certified Marketing Cloud Account Engagement Specialist Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298953&amp=&language=en_US&amp=&type=1
    type: official-learning
    accessed: 2026-12-17
created: 2026-12-17
---

# Engagement Studio

Engagement Studio is the lead-nurturing tool in Marketing Cloud Account Engagement, and it is available in every edition of that product.[^s2] Marketers use it to build an **engagement program**: a branching sequence of steps that sends emails, updates prospects and reacts to what they do. Each program draws on at least one recipient list, and a prospect added to a list later starts from the beginning without disturbing anyone already in the program.[^s2]

## How it works

A program is assembled from four kinds of step:[^s4]

- **Actions** do something to the prospect, such as sending an email, adjusting a score, changing a field, applying a tag, or assigning a user or queue.[^s1]
- **Triggers** listen for prospect activity within a chosen window, such as an email open, link click, form submission or file download, and split into yes and no paths.[^s1][^s4]
- **Rules** check data already in the system when the prospect reaches the step, such as grade, score, list membership or Salesforce campaign status. One rule step evaluates up to five conditions.[^s1][^s4]
- **End** steps stop a branch. Several paths can share one end step, or each path can have its own.[^s4]

The difference between triggers and rules matters most in design. A trigger counts only activity that happened after the prospect entered the program, while a rule evaluates current data and does not wait for an event.[^s4]

### Waits and scheduling

Action and rule steps can run immediately or after a wait. Triggers can wait a fixed time, or wait "up to a maximum", in which case a prospect who responds moves on at once. Email actions can also be tied to a date; a prospect who arrives after that date skips the email.[^s3]

Programs can restrict email to business hours. Wait days still count outside those hours, so a wait that ends on a Saturday can release its email when business hours resume on Monday.[^s1]

### Extending a program

**External actions** let a program step call a Salesforce invocable action, whether standard, installed from a package, or custom-built with Apex, Flow or External Services. Delayed responses are not retried automatically, so Salesforce advises building retry logic and targeting a two-second response.[^s5] External actions, Salesforce task creation and adding prospects to Salesforce campaigns all need a verified Salesforce connector.[^s1]

## Limits and gotchas

The Winter '27 implementation guide gives these program limits by edition:[^s1]

| Edition | Programs[^s1] | Repeating programs[^s1] |
|---|---|---|
| Growth | 20 | 10 |
| Plus | 100 | 10 |
| Advanced | 200 | 10 |
| Premium | 200 | 15 |

Elsewhere the same guide says up to 10 repeating programs can be scheduled or active at once, so confirm the Premium figure for your account before relying on it.[^s1]

- **Size:** Salesforce recommends no more than about 300 steps per program for best performance.[^s1]
- **Editing:** a running program must be paused before it is edited, and changes affect only prospects who reach those steps later. One user can edit at a time, and the lock is released after 15 minutes of inactivity.[^s2]
- **Pausing:** waits freeze and resume with their remaining time. If the program is paused on an email's scheduled date, waiting prospects never receive that email.[^s3]
- **Landing pages:** when a form sits on a landing page, use a landing page trigger, because form activity there does not satisfy a form trigger.[^s4]
- **Duplicates:** a program cannot hold two prospects with the same email address, which prevents repeat sends to one inbox.[^s1]
- **Opt-outs:** an opted-out prospect keeps moving through the program but does not get its marketing emails.[^s1]
- **Operational email:** this action bypasses opted-in status, and sending or resuming it requires administrator permission.[^s1]
- **Repeating programs:** once a program has started repeating, it cannot be switched back to a one-time program.[^s1]

## When to use it (and when not)

Use Engagement Studio when the next step should depend on how a prospect responds over time. Begin with an action such as an email, then add triggers, since a trigger placed first has no in-program activity to evaluate. A program made only of email actions also works for a simple email series.[^s1]

Account Engagement also has completion actions and automation rules, which are listed separately from its visual automation tool.[^s6] If you work in a sibling product, the equivalent tool differs: Marketing Cloud Engagement uses Journey Builder, and Marketing Cloud Next uses Flow Builder.[^s6]

Before launch, use the Test tab to preview steps and assets. Afterwards, check the reports regularly for bottlenecks; their metrics leave out prospects still waiting on a step.[^s1]

## Connections

Engagement Studio is **part of** Marketing Cloud Account Engagement.[^s2] It **contrasts with** Journey Builder, which works with subscribers and data extensions where Engagement Studio works with prospects and lists, and it is related to **Flow Builder**, which fills the same role in Marketing Cloud Next.[^s6] It **integrates with** invocable actions through external actions, and its steps can read and set Salesforce **campaign** status.[^s1][^s5] It is **covered by** the Marketing Cloud Account Engagement Specialist exam, whose guide weights Engagement Studio at 17%.[^s7]

## Sources
[^s1]: Salesforce, "Engagement Studio Implementation Guide (Winter '27)". https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/pardot_engagement_studio_implementation_guide.pdf (accessed 2026-12-17)
[^s2]: Salesforce Help, "Engagement Studio Overview". https://help.salesforce.com/s/articleView?language=en_US&id=mktg.pardot_engagement_studio_overview.htm&amp=&type=5 (accessed 2026-12-17)
[^s3]: Salesforce Help, "How Wait Periods Work in Engagement Programs". https://help.salesforce.com/s/articleView?id=pardot_how_does_time_work_in_engagement_studio.htm&language=en_US&type=0 (accessed 2026-12-17)
[^s4]: Trailhead, "Learn About Actions, Triggers and Rules". https://trailhead.salesforce.com/content/learn/modules/pardot-engagement-studio-lightning/learn-about-actions-triggers-and-rules-lightning (accessed 2026-12-17)
[^s5]: Salesforce Developers, "External Actions". https://developer.salesforce.com/docs/marketing/pardot/guide/external-actions-guide.html (accessed 2026-12-17)
[^s6]: Trailhead, "Discover Salesforce Marketing Solutions". https://trailhead.salesforce.com/content/learn/modules/salesforce-marketing-cloud-quick-look/discover-salesforce-marketing-solutions (accessed 2026-12-17)
[^s7]: Salesforce Help, "Salesforce Certified Marketing Cloud Account Engagement Specialist Exam Guide". https://help.salesforce.com/s/articleView?id=005298953&amp=&language=en_US&amp=&type=1 (accessed 2026-12-17)
