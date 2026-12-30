---
id: kt:declarative-vs-programmatic-development
type: Concept
title: Declarative vs. Programmatic Development
aliases: [clicks vs. code, clicks not code, low-code vs. pro-code, declarative-first development, point-and-click vs. code]
domain: architecture-practice
summary: >-
  The recurring Salesforce design choice between building with declarative (no-code and low-code) tools such as
  Flow, formulas and Lightning App Builder and building with code such as Apex and Lightning Web Components, now
  decided less by who builds it than by complexity, automation density, volume and maintainability.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs]
related: [kt:build-vs-buy-decisions, kt:record-triggered-flow, kt:trigger-framework-pattern, kt:automation-strategy]
relations:
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Salesforce Platform Development Basics: Develop Without Code"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/platform-development-basics/develop-without-code-01
    type: official-learning
    accessed: 2026-12-30
  - id: s2
    title: "AgentExchange App Strategy: Identify Tools to Build Your App"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/isv_plan/isv_plan_identify_salesforce_technologies
    type: official-learning
    accessed: 2026-12-30
  - id: s3
    title: "When to Use Declarative vs. Programmatic Tools to Create Salesforce Apps (Salesforce App Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.216.0.salesforce1.meta/salesforce1/dev_salesforce1_clicks_vs_code.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Record-Triggered Automation (Platform Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/decision-guides/guide/record-triggered
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "Salesforce Record-Triggered Automation: Apex or Flow?"
    publisher: Salesforce Architecture Blog
    url: https://www.salesforce.com/blog/record-triggered-automation-apex-or-flow
    type: official-blog
    accessed: 2026-12-30
  - id: s6
    title: "Cert Prep: Platform Developer: Review Developer Fundamentals"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/platform-developer-i-certification-prep-fundamentals-and-database-modeling/pd1-1-review-fundamentals
    type: official-learning
    accessed: 2026-12-30
  - id: s7
    title: "Salesforce Well-Architected: Make Solutions Easy"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-well-architected/make-solutions-easy
    type: official-learning
    accessed: 2026-12-30
created: 2026-12-30
---

# Declarative vs. Programmatic Development

Declarative versus programmatic development is the choice, made requirement by requirement, between building a Salesforce solution with configuration tools and building it with code. Trailhead notes that declarative development also goes by the names no-code, point-and-click or front-end development, and that low-code builders such as Lightning App Builder and Flow Builder can be extended or combined with code where it matters.[^s1] On the programmatic side sit Apex, Lightning components and Visualforce, which Trailhead reserves for customizations too complex or specialized for the declarative interface alone.[^s2] Because the platform is metadata-driven, both routes produce metadata that runs on the same multitenant engine, which is why the two can be mixed inside one solution.[^s1]

## The traditional guidance: declarative first

Salesforce's long-standing advice is to check whether declarative tools can meet a requirement before reaching for code. The Salesforce App Developer Guide (in a Winter '19 version that is still published) lists declarative building blocks such as quick actions, page layouts, formula and roll-up summary fields, validation rules, approval processes, and custom objects and fields. It describes them as usually faster and cheaper to build, lighter to maintain and automatically upgraded with each release.[^s3] The same page names three situations where code is often needed: specialized or complex business processes, highly customized user interfaces or click paths, and integration with third-party systems. It also admits there is no hard-and-fast rule.[^s3]

Trailhead's app-strategy module frames the options as a spectrum:[^s2]

- **Try declarative first:** easier to create, maintain and test, and quicker to pick up new platform features.[^s2]
- **Combine programmatic with declarative:** when logic is too complex for configuration alone or a custom user experience is needed; Trailhead calls the mix often the best solution.[^s2]
- **Go fully programmatic:** when a requirement simply cannot be met any other way.[^s2]

Trailhead also points out that the right balance depends on the company's processes and on the experience of its admins and developers. In teams with many developers, admins can own the low-code work while coders handle complex customization.[^s1]

## The current architect view: density, not persona

Salesforce's architects now argue that the old shortcut (admins build flows, developers write Apex) is outdated. The Architecture Blog says the deciding factor for record-triggered work is **automation density**. Density has three parts: how many automations fire on one save, whether records arrive one at a time or in bulk, and how many related objects one save updates.[^s5] Its view is that what is being built matters more than who builds it.[^s5]

The Record-Triggered Automation decision guide turns this into a matrix. Low density, under 15 automations and 0–1 downstream DML operations, points to record-triggered Flow. Medium density, 15–30 automations and 2–4 downstream DML, points to a hybrid of Flow plus invocable Apex. High density, over 30 automations, 5 or more downstream DML and bulk loads of thousands of records, points to an Apex trigger metadata framework.[^s4] The guide calls Flow the platform's premier declarative tool and the right choice for most teams. It reserves Apex for high-density objects, high-performance bulk processing, complex logic and fine-grained transaction control.[^s4]

## Gotchas

- **One entry point per object.** The decision guide advises against mixing Flow and Apex triggers as entry points on the same object. Its hybrid model instead has Flow orchestrate and invocable Apex do the heavy lifting.[^s4]
- **Declarative is not limit-free.** The decision guide rates Flow as not recommended for high-performance bulk processing because of governor-limit risk. It also notes that Flow lacks native maps, sets and savepoint rollback, which Apex provides.[^s4]
- **"Monster" flows are a smell.** The Architecture Blog suggests splitting one oversized flow into subflows or converting it to Apex. For dense objects, it suggests moving non-critical logic to asynchronous paths.[^s5]
- **Design each piece for one purpose.** Salesforce Well-Architected guidance expects each flow to serve a single, specific purpose and Apex to wrap DML, SOQL and callouts in error handling. Both hold no matter which route is chosen.[^s7]

## Why it matters for certification and review

Trailhead's Platform Developer prep content lists identifying use cases and best practices for declarative versus programmatic customization as a learning objective. It ties the objective to the Developer Fundamentals section, which it says makes up 27% of the exam, along with governor limits, formula fields and roll-up summaries.[^s6] At architect level, the same judgement shows up as a design trade-off that has to be justified, not a matter of team habit.[^s4]

## Connections

This choice is a specific case of `kt:solution-design-tradeoffs`. It is the clicks-or-code half of `kt:build-vs-buy-decisions`, which adds the third option of buying an AgentExchange product.[^s2] For record-triggered work it decides between `kt:record-triggered-flow` and Apex built on a `kt:trigger-framework-pattern`, and it is an input to an org's `kt:automation-strategy`.[^s4][^s5] It is **governed by** `kt:governor-limits`, which apply to flows as well as Apex and push dense automation toward code.[^s4] It is **used by** the `kt:salesforce-architect`, who records and defends the choice.[^s5]

## Sources

[^s1]: Trailhead, "Salesforce Platform Development Basics: Develop Without Code". https://trailhead.salesforce.com/content/learn/modules/platform-development-basics/develop-without-code-01 (accessed 2026-12-30)
[^s2]: Trailhead, "AgentExchange App Strategy: Identify Tools to Build Your App". https://trailhead.salesforce.com/content/learn/modules/isv_plan/isv_plan_identify_salesforce_technologies (accessed 2026-12-30)
[^s3]: Salesforce Developers, "When to Use Declarative vs. Programmatic Tools to Create Salesforce Apps". https://developer.salesforce.com/docs/atlas.en-us.216.0.salesforce1.meta/salesforce1/dev_salesforce1_clicks_vs_code.htm (accessed 2026-12-30)
[^s4]: Salesforce Architects, "Record-Triggered Automation (Platform Decision Guides)". https://architect.salesforce.com/docs/architect/decision-guides/guide/record-triggered (accessed 2026-12-30)
[^s5]: Salesforce Architecture Blog, "Salesforce Record-Triggered Automation: Apex or Flow?". https://www.salesforce.com/blog/record-triggered-automation-apex-or-flow (accessed 2026-12-30)
[^s6]: Trailhead, "Cert Prep: Platform Developer: Review Developer Fundamentals". https://trailhead.salesforce.com/content/learn/modules/platform-developer-i-certification-prep-fundamentals-and-database-modeling/pd1-1-review-fundamentals (accessed 2026-12-30)
[^s7]: Trailhead, "Salesforce Well-Architected: Make Solutions Easy". https://trailhead.salesforce.com/content/learn/modules/salesforce-well-architected/make-solutions-easy (accessed 2026-12-30)
