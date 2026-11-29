---
id: kt:current-state-assessment
type: Concept
title: Current-State Assessment
aliases: [current state assessment, as-is analysis, as-is assessment, current-state analysis, org discovery, current-state discovery]
domain: architecture-practice
summary: >-
  The discovery work at the start of a Salesforce initiative that documents how the business and the org actually
  operate today (processes, people, metadata, automation, integrations and debt) so that future-state design,
  gap analysis and scoping start from evidence rather than assumptions.
release: "Winter '27"
status: concept
broader: [kt:requirements-gathering, kt:salesforce-governance]
related: [kt:fit-gap-analysis, kt:org-health-assessment, kt:business-process-mapping, kt:stakeholder-mapping, kt:capability-maps, kt:architecture-roadmaps]
relations:
  - {predicate: usedBy, object: kt:business-analyst}
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: enables, object: kt:fit-gap-analysis}
  - {predicate: mitigates, object: kt:technical-debt-in-salesforce}
  - {predicate: dependsOn, object: kt:salesforce-optimizer}
  - {predicate: dependsOn, object: kt:dependency-api}
sources:
  - id: s1
    title: "Learn the Customs of Your Customer (Business Analyst Best Practices)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/business-analyst-best-practices/learn-the-customs-of-your-customer
    type: official-learning
    accessed: 2026-11-29
  - id: s2
    title: "Understand the Value of Business Analysis (Business Process Mapping)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/business-process-mapping/understand-the-value-of-business-analysis
    type: official-learning
    accessed: 2026-11-29
  - id: s3
    title: "Take Stock of Your Org's Customizations (Package Development Readiness)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/package-development-readiness/take-stock-of-your-orgs-customizations
    type: official-learning
    accessed: 2026-11-29
  - id: s4
    title: "A Practitioner's Guide to AI-Assisted Org Discovery: Map the Org Before You Build"
    publisher: Salesforce Architect Blog
    url: https://www.salesforce.com/blog/ai-assisted-salesforce-org-discovery-map-before-you-build/
    type: official-blog
    accessed: 2026-11-29
  - id: s5
    title: "Current State vs. Future State in Business Analysis: Why You Need Both"
    publisher: Scrum.org
    url: https://www.scrum.org/resources/blog/current-state-vs-future-state-business-analysis-why-you-need-both
    type: community
    accessed: 2026-11-29
created: 2026-11-29
---

# Current-State Assessment

A current-state (or "as-is") assessment is the discovery step that records how work and technology really function today before anyone designs the future state. Trailhead's business analyst guidance calls understanding what stakeholders do now, and why they need something better, one of the hardest parts of a project, and advises surfacing the current state early in the timeline.[^s1] On the technical side, Trailhead frames a current-state assessment of an org as learning what was built, why, and to what standards before changing it, so that problems such as technical debt and the teams that need to be engaged are visible up front.[^s3]

In a Salesforce program the assessment has two halves that are best done together: the **business** view (processes, roles, handoffs, workarounds) and the **org** view (metadata, automation, code, integrations). Salesforce's architect evangelists note that in mature, thinly documented orgs the metadata often contradicts the project documentation, which is why a repeatable discovery practice is needed before future-state design.[^s4]

## How it works

**Business current state.** The usual technique is a business process map covering every step and decision from start to finish; Trailhead recommends Universal Process Notation with drill-down levels so diagrams stay small enough for remote workshops.[^s1] A rough draft built from existing documentation and training material is an acceptable start, but the people who run the process daily must correct it and fill in the small details.[^s1] The general BA literature makes the same point: the real process often differs from the official one, hidden in spreadsheets, email side channels, skipped steps and knowledge held by one person.[^s5] Trailhead adds that mapping before any system change exposes quick wins and gives clearer requirements, which feed the data model, performance needs and success metrics.[^s2]

**Org current state.** Trailhead suggests starting with the Salesforce Optimizer report, then reviewing flows, objects and fields for naming, inactive versions, duplicated standard behavior and missing descriptions.[^s3] Code review checks patterns such as one trigger per object with logic in handler classes, test classes that rely on `seeAllData=true`, and old API versions; the Dependency API can trace links between components and flag unused metadata.[^s3] The Salesforce Architect Blog organizes org discovery into four domains: custom objects (footprint, utilization and dependency radius), automation dependencies, integration touchpoints, and antipatterns.[^s4]

Typical outputs include:

- Current-state process maps that later become one half of a before-and-after set of diagrams.[^s1]
- An inventory of integration entry points (named credentials, connected and external client apps, Platform Events, Apex REST endpoints, CDC and others) mapped to the logic they hit.[^s4]
- A list of automation overlaps and execution-order risks, documented and prioritized into a technical debt backlog.[^s4]
- Agreed standards and a short list of the projects to tackle first.[^s3]

## Gotchas

- Attention traps: the most responsive stakeholders may not hold the most important knowledge, so chase the quieter experts.[^s1]
- Metadata shows what exists but not why it exists, and volume can hide the real signal; cleanup without root cause lets antipatterns come back.[^s4]
- Over-analysis is a real risk: keep detail proportional to the problem and record only what explains a pain point, constraint or decision.[^s5]
- Separate problems caused by people and process from those caused by outdated tools, and fix the former before adopting new technology.[^s3]

## When to use it

Every project needs some business analysis, however small, and Trailhead pushes back on the "we haven't got time" objection because skipped analysis returns as rework.[^s2] The assessment is most valuable before a redesign, consolidation, packaging effort or major automation change in an org with years of history.[^s3][^s4] Its counterpart is the future-state definition: comparing the two exposes gaps in process, systems, data and ownership, and those gaps then drive decisions and requirements.[^s5]

## Connections

The assessment is an early part of `kt:requirements-gathering` and feeds `kt:salesforce-governance` with standards to adopt.[^s3] It is **used by** the `kt:business-analyst`, who maps processes with stakeholders, and the `kt:salesforce-architect`, who discovers the org's technical shape.[^s1][^s4] It **enables** `kt:fit-gap-analysis`, because gaps only appear when the as-is baseline is compared with the target state.[^s5] The same gap list is the raw material that `kt:capability-maps` and `kt:architecture-roadmaps` organize and sequence. Its technical half overlaps with an `kt:org-health-assessment` and relies on `kt:salesforce-optimizer` and the `kt:dependency-api`; the debt it surfaces is what it helps **mitigate** in `kt:technical-debt-in-salesforce`.[^s3][^s4] `kt:business-process-mapping` is its main business technique, and `kt:stakeholder-mapping` decides whose knowledge to collect.[^s1][^s2]

## Sources
[^s1]: Trailhead, "Learn the Customs of Your Customer" (Business Analyst Best Practices). https://trailhead.salesforce.com/content/learn/modules/business-analyst-best-practices/learn-the-customs-of-your-customer (accessed 2026-11-29)
[^s2]: Trailhead, "Understand the Value of Business Analysis" (Business Process Mapping). https://trailhead.salesforce.com/content/learn/modules/business-process-mapping/understand-the-value-of-business-analysis (accessed 2026-11-29)
[^s3]: Trailhead, "Take Stock of Your Org's Customizations" (Package Development Readiness). https://trailhead.salesforce.com/content/learn/modules/package-development-readiness/take-stock-of-your-orgs-customizations (accessed 2026-11-29)
[^s4]: D. Nava and S. Ratliff, "A Practitioner's Guide to AI-Assisted Org Discovery: Map the Org Before You Build", Salesforce Architect Blog, 2026. https://www.salesforce.com/blog/ai-assisted-salesforce-org-discovery-map-before-you-build/ (accessed 2026-11-29)
[^s5]: R. Pieper, "Current State vs. Future State in Business Analysis: Why You Need Both", Scrum.org, 2026. https://www.scrum.org/resources/blog/current-state-vs-future-state-business-analysis-why-you-need-both (accessed 2026-11-29)
