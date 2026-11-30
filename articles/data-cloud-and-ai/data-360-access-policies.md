---
id: kt:data-360-access-policies
type: SecurityControl
title: Data 360 Access Policies
aliases: [Data 360 data access policies, Data Cloud access policies, Data Cloud data access policies, Data 360 ABAC policies, Data 360 record-level security policies, Allow All policy]
domain: data-cloud-and-ai
summary: >-
  Data 360 governance policies that allow or deny users and agents access to objects, fields and records, using
  attribute-based access control over user attributes and data tags, with deny always overriding allow.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:data-governance]
related: [kt:dynamic-data-masking-in-data-360, kt:data-spaces, kt:agentforce, kt:data-model-objects, kt:data-lake-objects]
relations:
  - {predicate: dependsOn, object: kt:data-360-tagging-and-classification}
  - {predicate: implements, object: kt:attribute-based-access-control}
  - {predicate: implements, object: kt:principle-of-least-privilege}
  - {predicate: contrastsWith, object: kt:salesforce-sharing-model}
  - {predicate: contrastsWith, object: kt:restriction-rules}
sources:
  - id: s1
    title: "Set Up Your Policy Frameworks (Data 360 Data Governance Strategies)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/set-up-your-policy-frameworks
    type: official-learning
    accessed: 2026-11-30
  - id: s2
    title: "Manage the Allow All Policy (Data 360 Data Governance Strategies)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/manage-the-day-zero-policy
    type: official-learning
    accessed: 2026-11-30
  - id: s3
    title: "Get to Know Data 360 Governance (Data Cloud Governance: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-governance-quick-look/get-to-know-data-cloud-governance
    type: official-learning
    accessed: 2026-11-30
  - id: s4
    title: "Set Object and Record Access Policies for Agentforce Coworker (Beta)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-set-object-record-access-policies.html
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Salesforce Data Cloud Governance is Generally Available"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-data-cloud-governance-ga/
    type: official-blog
    accessed: 2026-11-30
  - id: s6
    title: "Salesforce Data 360 Governance"
    publisher: Salesforce
    url: https://www.salesforce.com/data/governance/
    type: news
    accessed: 2026-11-30
created: 2026-11-30
---

# Data 360 Access Policies

**Data access policies** are the part of Data 360 (formerly Data Cloud) governance that decides whether a user, or
an AI agent acting for one, can reach a piece of data at all. A policy can grant or deny access at the object, field
or record level, and Salesforce describes access policies as the primary tool for restricting visibility in Data 360.[^s1]
Trailhead frames the same three levels as object-level, field-level and row-level security (OLS, FLS and RLS)
delivered through attribute-based access control.[^s3] Salesforce announced Data Cloud governance, including these
fine-grained policies, as generally available in September 2025, and it is administered from the **Data Governance**
tab in the Data 360 app.[^s5][^s4]

## How it works

Policies use **attribute-based access control (ABAC)**. Instead of listing users or naming objects one by one, a
policy compares user attributes, such as department, role or an assigned permission, with data attributes, meaning
the tags and classifications attached to objects and fields.[^s1][^s3] Trailhead's example is a policy on the tag
*Financial Data.Account Info* that denies access to anyone without a Finance Team permission. Any field that later
receives that tag is protected automatically, with no change to the policy.[^s1] Salesforce's pitch is that a policy
is written once and enforced across Data 360 data, and that the policies live in Salesforce's metadata framework.[^s5][^s6]

Three rules govern evaluation:

- **Deny beats allow.** When policies conflict, a deny policy always overrides an allow policy.[^s1]
- **Access and masking are separate.** Access policies decide what a user can reach; dynamic masking policies obscure values at query time for unauthorized users.[^s1]
- **Data spaces still apply.** Granular policies refine access inside each data space rather than replacing data-space assignment.[^s6][^s2]

## The Allow All policy

Every new and existing Data 360 org starts with a preactivated **Allow All** policy, which grants users access to all
objects in the data spaces they are assigned to.[^s2] This is the main gotcha. While Allow All is active, any granular
allow policy you write has no visible effect, because access is already granted; only deny policies change anything.[^s2]
Removing Allow All without replacements can instantly cut off data access for every user.[^s2]

Trailhead recommends a phased switch:[^s2]

1. Audit current access patterns and design ABAC allow policies, leaving Allow All in place.[^s2]
2. Build and test the new allow and deny policies while Allow All is still active, so users are not affected.[^s2]
3. Tell users about the change and schedule a maintenance window.[^s2]
4. Deactivate and delete Allow All, then immediately activate the new granular policies.[^s2]
5. Validate access with real users and troubleshoot gaps.[^s2]

## A worked example: record-level access for an agent

Salesforce's Agentforce Coworker (Beta) setup shows the pattern in practice. An admin opens **Data 360 > Data
Governance > Policies**, creates object-level policies that grant access to two DMOs for users holding the Coworker
permission set group, then adds record-level policies that deny access wherever the record's Individual field does not
match the current user's ID.[^s4] One record policy is needed for each of the two DLOs and each of the two DMOs, and
any new DMO built from those DLOs needs its own policy.[^s4] The Data Governance tab is used under the Data 360
Architect role in that guide.[^s4]

## When to use it (and gotchas)

- Use an access policy when a group must not see an object, field or record at all, for example regional managers who should see only their own store's records.[^s1]
- Use a masking policy instead when the group needs the record but not the full value of a sensitive field.[^s1]
- Policies are only as good as the tags. Untagged data isn't covered by a tag-based rule, so tag first and review AI-suggested tags.[^s1][^s3]
- Keep policies few and simple, reuse tags and attributes rather than duplicating policies, and test with real user roles before deactivating Allow All.[^s1][^s2]
- Policies also bind AI agents. Agentforce agents and employees can act only on data they are permitted to see.[^s3]

## Connections

Access policies are a **part of** `kt:data-cloud` governance and an application of `kt:data-governance`.[^s3] They
**depend on** `kt:data-360-tagging-and-classification`, because conditions read tags.[^s1] They **implement**
`kt:attribute-based-access-control` and, once Allow All is retired, `kt:principle-of-least-privilege`.[^s1][^s2] They pair with
`kt:dynamic-data-masking-in-data-360`, which runs after access is granted.[^s1] They refine access inside
`kt:data-spaces`[^s6] and apply to `kt:data-model-objects` and `kt:data-lake-objects`, as the Coworker example shows.[^s4] They
govern what `kt:agentforce` agents can retrieve.[^s3] They **contrast with** the CRM `kt:salesforce-sharing-model` and
`kt:restriction-rules`: those grant or restrict record access through ownership, roles and criteria on CRM objects,
while Data 360 policies are tag-driven ABAC over Data 360 objects.[^s3][^s1]

## Sources
[^s1]: Trailhead, "Set Up Your Policy Frameworks". https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/set-up-your-policy-frameworks (accessed 2026-11-30)
[^s2]: Trailhead, "Manage the Allow All Policy". https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/manage-the-day-zero-policy (accessed 2026-11-30)
[^s3]: Trailhead, "Get to Know Data 360 Governance". https://trailhead.salesforce.com/content/learn/modules/data-cloud-governance-quick-look/get-to-know-data-cloud-governance (accessed 2026-11-30)
[^s4]: Salesforce Developers, "Set Object and Record Access Policies for Agentforce Coworker (Beta)". https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-set-object-record-access-policies.html (accessed 2026-11-30)
[^s5]: Salesforce, "Salesforce Data Cloud Governance is Generally Available". https://www.salesforce.com/blog/salesforce-data-cloud-governance-ga/ (accessed 2026-11-30)
[^s6]: Salesforce, "Salesforce Data 360 Governance". https://www.salesforce.com/data/governance/ (accessed 2026-11-30)
