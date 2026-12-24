---
id: kt:tableau-blueprint
type: Concept
title: Tableau Blueprint
aliases: [Tableau Blueprint methodology, Tableau Blueprint Assessment, Tableau Blueprint Planner]
domain: architecture-practice
summary: >-
  Tableau's free maturity framework and methodology for building a data-driven organization around Tableau
  Server or Tableau Cloud: three pillars (agility, proficiency, community), a repeatable Discover, Govern,
  Deploy, Evolve process, and a governance model for data and content.
release: "Winter '27"
status: concept
broader: [kt:reporting-and-analytics-strategy, kt:data-governance]
related: [kt:tableau-architect-certification, kt:tableau, kt:tableau-catalog, kt:salesforce-center-of-excellence, kt:steering-committee, kt:change-management-and-adoption]
relations:
  - {predicate: contrastsWith, object: kt:well-architected-framework}
  - {predicate: dependsOn, object: kt:tableau}
sources:
  - id: s1
    title: "Tableau Blueprint Overview"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/blueprint/en-us/bp_overview.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "A Repeatable Process for Tableau Blueprint"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/blueprint/en-us/bp_stages.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Using Tableau Blueprint"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/blueprint/en-us/bp_using_tableau_blueprint.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "Get to Know Tableau Blueprint (Tableau Blueprint Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/tableau-blueprint-basics/get-to-know-tableau-blueprint
    type: official-learning
    accessed: 2026-12-24
  - id: s5
    title: "Explore the Core Pillars (Tableau Blueprint Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/tableau-blueprint-basics/explore-core-pillars
    type: official-learning
    accessed: 2026-12-24
  - id: s6
    title: "Governance in Tableau (Tableau Blueprint)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/blueprint/en-us/bp_governance_in_tableau.htm
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Tableau Blueprint

Tableau Blueprint is Tableau's maturity framework for turning a Tableau rollout into a data-driven organization: it describes the capabilities to build, the repeatable processes to run them, and the mindset changes that make analytics stick.[^s1] Its premise is that a Tableau program is an organizational change, not only a software installation, and it gathers practices drawn from thousands of customers.[^s1][^s3] Trailhead presents it as a proven, free methodology whose first step is defining an analytics strategy, followed by naming executive sponsors and forming project teams.[^s4]

## Three pillars

Trailhead groups the methodology into three core pillars, each with three "stops":[^s5]

- **Agility:** deployment (install, configure, right-size and secure), monitoring of hardware and application metrics, and maintenance (change management, load testing, capacity planning, upgrades).[^s5]
- **Proficiency:** a role-based education plan, measurement of utilization, engagement and adoption, and analytics best practices such as templates, color palettes, dashboard standards and calculation guidelines.[^s5]
- **Community:** communications channels (intranet, newsletter, Slack), engagement through internal user groups and events, and a support escalation process that takes pressure off central teams.[^s5]

## The repeatable process

Blueprint runs as four repeating steps.[^s2] **Discover** gathers information from sponsors and stakeholders about enterprise architecture, how business teams use data, and their analytical skills; it uses the free Tableau Blueprint Assessment and the Excel-based Tableau Blueprint Planner.[^s2] **Govern** defines the controls, roles and repeatable processes that get the right data and content to the right audience.[^s2] **Deploy** iterates across workstreams to install and configure software, educate users and run communications.[^s2] **Evolve** monitors platform use, measures engagement and sets a feedback loop on key metrics, including business value, so the cycle starts again.[^s2]

The guidance is written for three levels.[^s3] Organizations assess their current state, define an analytics strategy and governance, and set up executive advocacy and a project team; teams prioritize content, curate trusted data sources and build skills; individuals follow learning paths by education role (such as Designer, Analyst or Developer) and by license type.[^s3] The same guidance is meant to be right-sized for either Tableau Server or Tableau Cloud.[^s3]

## Governance model

Blueprint splits governance into data governance and content governance.[^s6] Data governance covers data source management, data quality, enrichment and preparation, data security, metadata management, and monitoring and management.[^s6] Content governance covers how workbooks and data sources are organized, permissioned, validated, promoted and certified, with sandbox projects holding ad hoc, uncertified content apart from certified production content.[^s6] Delegation to project owners and project leaders lets central teams set standards while business teams manage their own content.[^s6] Trailhead lists the roles involved: business leaders, server administrators, project leaders, data stewards, content authors and community leaders.[^s4]

## When to use it (and its limits)

Use Blueprint when a Tableau estate is growing past a single team and adoption, trust in data or support load is the real risk, not the technology.[^s4][^s5] It is a framework, not a product or a set of enforced controls: governance still has to be configured in the platform through permissions, projects and certification.[^s6] It is specific to Tableau; a Salesforce-wide analytics program still needs its own strategy for CRM reports and other tools.[^s3]

## Connections

Blueprint is a Tableau-specific form of `kt:reporting-and-analytics-strategy` and an applied model of `kt:data-governance`, and it **depends on** `kt:tableau` as the platform it organizes.[^s1][^s6] It is **related** to the `kt:tableau-architect-certification`, whose graph node lists it as a dependency for Tableau deployment and governance work.[^s2] Its sponsor-plus-project-team structure parallels a `kt:salesforce-center-of-excellence` and its `kt:steering-committee`, and its education and community pillars are a form of `kt:change-management-and-adoption`.[^s4][^s5] Its metadata management area relates to `kt:tableau-catalog`.[^s6] It **contrasts with** the `kt:well-architected-framework`, which judges Salesforce solution design rather than analytics adoption maturity.[^s1]

## Sources

[^s1]: Tableau, "Tableau Blueprint Overview". https://help.tableau.com/current/blueprint/en-us/bp_overview.htm (accessed 2026-12-24)
[^s2]: Tableau, "A Repeatable Process for Tableau Blueprint". https://help.tableau.com/current/blueprint/en-us/bp_stages.htm (accessed 2026-12-24)
[^s3]: Tableau, "Using Tableau Blueprint". https://help.tableau.com/current/blueprint/en-us/bp_using_tableau_blueprint.htm (accessed 2026-12-24)
[^s4]: Trailhead, "Get to Know Tableau Blueprint" (Tableau Blueprint Basics). https://trailhead.salesforce.com/content/learn/modules/tableau-blueprint-basics/get-to-know-tableau-blueprint (accessed 2026-12-24)
[^s5]: Trailhead, "Explore the Core Pillars" (Tableau Blueprint Basics). https://trailhead.salesforce.com/content/learn/modules/tableau-blueprint-basics/explore-core-pillars (accessed 2026-12-24)
[^s6]: Tableau, "Governance in Tableau" (Tableau Blueprint). https://help.tableau.com/current/blueprint/en-us/bp_governance_in_tableau.htm (accessed 2026-12-24)
