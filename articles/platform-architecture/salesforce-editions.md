---
id: kt:salesforce-editions
type: Concept
title: Salesforce Editions
aliases: [Salesforce edition tiers, Group Edition, Professional Edition, Enterprise Edition, Unlimited Edition, Performance Edition, Starter Edition]
domain: platform-architecture
summary: >-
  The tiered packages (such as Starter, Professional, Enterprise and Unlimited) in which Salesforce sells an org's
  capabilities; each org runs on exactly one edition, which sets which features, APIs, customizations and limits
  are available before any add-ons are bought.
release: "Winter '27"
status: current
broader: [kt:salesforce-licensing, kt:salesforce-platform]
related: [kt:developer-edition, kt:licensing-strategy, kt:user-licenses, kt:agentexchange, kt:appexchange-security-review, kt:record-types]
relations:
  - {predicate: governedBy, object: kt:object-limits-and-allocations}
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: hasPart, object: kt:user-licenses}
  - {predicate: contrastsWith, object: kt:permission-set-licenses}
sources:
  - id: s1
    title: "Choosing the Right Salesforce Edition for Your App"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/isv_plan/isv_plan_editions
    type: official-learning
    accessed: 2026-12-09
  - id: s2
    title: "Architectural Considerations for Group and Professional Editions (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/dev-packages-for-pe-ge.html
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "Understanding Salesforce Licenses and Their Types"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-licensing/understand-how-licenses-work
    type: official-learning
    accessed: 2026-12-09
  - id: s4
    title: "Understanding Salesforce Upgrades and Add-ons"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-licensing/keep-up-with-upgrades-and-addons
    type: official-learning
    accessed: 2026-12-09
created: 2026-12-09
---

# Salesforce Editions

A Salesforce **edition** is the tier in which a customer buys an org's core capabilities. Editions are stacked: Trailhead describes each one as building on the tier below it, so a higher edition adds features, customization depth and headroom rather than a different product.[^s1] The ISVforce Guide names five tiers of the platform: Group (GE), Professional (PE), Enterprise (EE), Unlimited (UE) and Performance (PXE), and notes that Group and Performance are no longer sold.[^s2] Trailhead's current partner guidance focuses on four editions a partner must plan for: Starter, Professional, Enterprise and Unlimited.[^s1]

For architects, the edition is the first constraint on any design. Before asking whether a requirement can be met with Flow, Apex, an API integration or a role hierarchy, you need to know whether the customer's edition includes that capability at all.[^s1]

## How editions relate to licenses

Customers do not buy individual platform, user or permission set licenses; they buy editions and add-ons, which Salesforce calls product licenses and which bundle those underlying licenses.[^s3] Every org has exactly one edition, and an org can't give users access through several edition licenses at once, though it may carry any number of add-ons.[^s3] Trailhead's example is an Enterprise Edition of Service Cloud with 100 Full CRM user licenses, extended by a Service Cloud Einstein add-on.[^s3]

Moving to a higher tier is an **edition upgrade**, for example Enterprise to Unlimited, whereas an add-on supplements the org without changing its edition.[^s4] Either purchase provisions new platform, user or permission set licenses, and an admin still has to assign them, along with profiles or permission sets, before users get the new features.[^s4]

## The two clusters

The ISVforce Guide groups the editions into two clusters with similar functionality inside each: GE/PE at the lower end, and EE/UE/PXE at the upper end.[^s2] The split matters beyond features. EE, UE and PXE support Salesforce Platform licenses alongside CRM licenses, while Platform licenses can't be provisioned in GE or PE orgs.[^s2] GE and PE also lack some of what can be built in a Developer Edition org, so an app that works in development may not run unchanged in a lower-tier customer org.[^s2]

## What differs between editions

Trailhead's ISV planning unit gives concrete examples of how the tiers diverge:[^s1]

- **Users:** Starter targets businesses with five or fewer users and caps user licenses at five, while Professional and above allow unlimited user licenses.[^s1]
- **Data model:** Starter has no record types, which Professional, Enterprise, Unlimited and Developer editions include.[^s1]
- **Validation rules:** active rules per object are 20 in Starter and Professional, and 200 in Enterprise, Unlimited and Performance.[^s1]
- **Feature set:** Starter lacks assets, campaigns, products, custom profiles and custom report types, which Professional has; role hierarchy is unavailable in both Starter and Professional.[^s1]
- **Programmability:** Starter and Professional orgs have no access to Apex or the APIs, with exceptions for approved AgentExchange apps.[^s1]

The API exceptions are narrow. For Starter and Professional, Trailhead lists SOAP web services and the Metadata API as available only with a token, Apex REST and Apex web services only with connected-app consumer allowlisting, and Bulk API, Streaming API and platform events as unavailable.[^s1] Unlimited Edition adds Premier Support and larger storage limits on top of Enterprise.[^s1]

## Gotchas for ISVs and architects

Limits vary by edition, but an AgentExchange app that passes security review doesn't count its applications, objects and tabs against the customer org's limits, which is why a packaged app can add custom objects even to Starter or Professional orgs.[^s1] Partners embedding Salesforce through an OEM agreement can only provision Enterprise Edition orgs for net-new customers.[^s1] Because GE/PE orgs can't hold Platform licenses and lack Apex and most APIs, the ISVforce Guide treats designing for those editions as a separate architectural exercise.[^s2]

## When to use this concept

Check the edition at the start of discovery and record it in the solution design: it decides whether you can rely on Apex, integrations, sharing via role hierarchy and advanced automation, or must stay within declarative features. When a requirement exceeds the edition, the choice is between an edition upgrade and a targeted add-on.[^s4]

## Connections

Editions sit under **Salesforce Licensing**, the model in which editions and add-ons are product licenses that bundle settings licenses,[^s3] and under the **Salesforce Platform** whose tiers they define.[^s2] An edition `hasPart` **user licenses**, which it bundles, and contrasts with **permission set licenses**, which usually arrive as add-ons layered on the edition.[^s3] It is `governedBy` **object limits and allocations** and **API request limits**, which vary by tier.[^s1] **Developer Edition** is a free org that sits outside the sold tiers, and the commercial choice between editions belongs to **licensing strategy**.[^s3] **AgentExchange** apps and the **AgentExchange security review** change how edition limits apply to packaged components.[^s1] **Record types** are one example of a feature gated by edition.[^s1]

## Sources

[^s1]: Trailhead, "Choosing the Right Salesforce Edition for Your App". https://trailhead.salesforce.com/content/learn/modules/isv_plan/isv_plan_editions (accessed 2026-12-09)
[^s2]: Salesforce Developers, "Architectural Considerations for Group and Professional Editions" (ISVforce Guide). https://developer.salesforce.com/docs/platform/isvforce/guide/dev-packages-for-pe-ge.html (accessed 2026-12-09)
[^s3]: Trailhead, "Understanding Salesforce Licenses and Their Types". https://trailhead.salesforce.com/content/learn/modules/salesforce-licensing/understand-how-licenses-work (accessed 2026-12-09)
[^s4]: Trailhead, "Understanding Salesforce Upgrades and Add-ons". https://trailhead.salesforce.com/content/learn/modules/salesforce-licensing/keep-up-with-upgrades-and-addons (accessed 2026-12-09)
