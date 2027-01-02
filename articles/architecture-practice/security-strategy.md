---
id: kt:security-strategy
type: Concept
title: Security Strategy
aliases: [Salesforce security strategy, security architecture strategy, security design strategy, org security strategy]
domain: architecture-practice
summary: >-
  The architect's plan for how a Salesforce solution keeps people, data and systems safe: who may log in and how,
  how sessions are protected, which objects, fields and records each persona can reach, what is encrypted, and how
  activity is audited and monitored, all sized to what the customer (not Salesforce) is responsible for.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs]
related: [kt:salesforce-sharing-model, kt:field-level-security, kt:permission-sets, kt:shield-platform-encryption, kt:security-governance]
relations:
  - {predicate: dependsOn, object: kt:principle-of-least-privilege}
  - {predicate: partOf, object: kt:well-architected-framework}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Overview of Data Security (Data Security)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_overview
    type: official-learning
    accessed: 2027-01-02
  - id: s2
    title: "Make Solutions Trusted (Salesforce Well-Architected)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-well-architected/make-solutions-secure
    type: official-learning
    accessed: 2027-01-02
  - id: s3
    title: "Security as a Shared Responsibility Between Provider and Customer"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/shared-responsibility-model/?bc=OTH
    type: official-blog
    accessed: 2027-01-02
  - id: s4
    title: "Salesforce Data Security Model — Explained Visually"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/developer-relations/2017/04/salesforce-data-security-model-explained-visually
    type: official-blog
    accessed: 2027-01-02
  - id: s5
    title: "Salesforce Security Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.securityImplGuide.meta/securityImplGuide/admin_delegate.htm
    type: official-docs
    accessed: 2027-01-02
created: 2027-01-02
---

# Security Strategy

A **security strategy** is the part of a Salesforce solution design that decides how the org protects its users, data and connected systems. It is written once for the whole solution, so that each project does not invent its own access model. Salesforce describes security as a shared job: the platform secures the infrastructure and its always-on controls, while the customer configures and owns its data, settings and access rights.[^s3][^s5] The strategy is the customer's plan for its half.

## What the strategy covers

Salesforce Well-Architected says a secure solution rests on three dimensions: organizational security, session security and data security.[^s2] A practical strategy takes a position on each.

- **Organizational security.** Who may log in, from where and at what hours, with which password policy.[^s1] Well-Architected adds API access control, so users cannot authenticate through an unapproved connected app.[^s2]
- **Personas and the security matrix.** Every user and integration is mapped to one or more personas, and access is granted per persona rather than per person.[^s2]
- **Session security.** Elevated session standards for sensitive work, and a PIN or passcode unlock on mobile apps after inactivity.[^s2]
- **Data security.** Access is set at four levels: organization, objects, fields and records.[^s1] Apex that runs SOQL, SOSL or DML should use `with sharing` so code respects the same record access.[^s2]
- **Encryption.** The use cases for encrypting data in transit, and at rest where needed, should be clear and written down.[^s2]
- **Audit and monitoring.** Plan regular reviews of audit history and reports.[^s2] Sources include Login History, field history tracking, Setup Audit Trail and Event Monitoring.[^s1] Real-Time Event Monitoring can also drive transaction security policies that react to events as they happen.[^s5]

## Designing data access

The usual order is to lock data down first and then open it up. Org-wide defaults set the baseline record access, and role hierarchies and sharing rules only ever add access on top of that.[^s1][^s4] For objects and fields, Salesforce's developer guidance recommends profiles set to minimum access, with permission sets and permission set groups doing the granting.[^s4] Field-level security, not page layouts, is what hides a field: a field hidden by FLS cannot be reached through the API either.[^s4] Record access then comes from the role hierarchy (upward), sharing rules (lateral, by owner or criteria), manual sharing and Apex managed sharing.[^s4]

## Using the shared responsibility model

Salesforce groups controls into three tiers, which give the strategy a useful checklist.[^s3]

- **Foundationals:** built-in controls that Salesforce runs and that are always on.[^s3]
- **Configurables:** settings the customer must turn on and tune, such as MFA, SSO, least-privilege permission sets, login IP ranges on profiles and Security Health Check.[^s3]
- **Enhanceables:** paid add-ons such as Shield, Security Center, Privacy Center, Data Mask & Seed and Backup & Recover.[^s3]

The strategy should state which configurables are mandatory, who checks them and how often. It should also say which enhanceables, if any, the risk and compliance needs justify. Salesforce strongly urges the principle of least privilege, including keeping the number of admin users small.[^s3]

## Gotchas

- **Removing a field from a layout is not security.** Use field-level security, because layouts do not block API access.[^s4]
- **Sharing cannot take access away.** Because sharing rules only widen access, a baseline set too open cannot be fixed later with more rules.[^s1][^s4]
- **Someone must own the audit.** Trailhead says someone in the org should review audit data regularly to catch abuse.[^s1]
- **Keep a data dictionary.** Well-Architected asks for field descriptions and classifications, which encryption and access decisions rely on.[^s2]

## Connections

The strategy sits under `kt:solution-design-tradeoffs`, because each control trades ease of use against protection.[^s2] It is a design outcome of the Trusted pillar of `kt:well-architected-framework`.[^s2] It depends on `kt:principle-of-least-privilege` and is delivered through `kt:permission-sets`, `kt:field-level-security` and the record-level `kt:salesforce-sharing-model`.[^s1][^s3][^s4] It decides when to add `kt:shield-platform-encryption`.[^s2][^s3] It is kept current by `kt:security-governance`, and it is owned by the `kt:salesforce-architect`.[^s1][^s3]

## Sources

[^s1]: Trailhead, "Overview of Data Security", Data Security module. https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_overview (accessed 2027-01-02)
[^s2]: Trailhead, "Make Solutions Trusted", Salesforce Well-Architected module. https://trailhead.salesforce.com/content/learn/modules/salesforce-well-architected/make-solutions-secure (accessed 2027-01-02)
[^s3]: Salesforce, "Security as a Shared Responsibility Between Provider and Customer" (Laura Pelkey, 2026). https://www.salesforce.com/blog/shared-responsibility-model/?bc=OTH (accessed 2027-01-02)
[^s4]: Salesforce Developers Blog, "Salesforce Data Security Model — Explained Visually" (Raja Rao DV, 2017). https://developer.salesforce.com/blogs/developer-relations/2017/04/salesforce-data-security-model-explained-visually (accessed 2027-01-02)
[^s5]: Salesforce Developers, "Salesforce Security Guide". https://developer.salesforce.com/docs/atlas.en-us.securityImplGuide.meta/securityImplGuide/admin_delegate.htm (accessed 2027-01-02)
