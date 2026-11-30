---
id: kt:dynamic-data-masking-in-data-360
type: SecurityControl
title: Dynamic Data Masking in Data 360
aliases: [Data 360 dynamic data masking, Data Cloud dynamic data masking, query-time masking in Data 360, Data 360 masking policies]
domain: data-cloud-and-ai
summary: >-
  A Data 360 governance policy type that hides or alters sensitive field values at query time, by redaction,
  nullification or rounding, for users who don't meet the policy's conditions, without changing the stored data.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:data-governance]
related: [kt:unstructured-data-in-data-cloud, kt:data-cloud-segmentation, kt:einstein-trust-layer, kt:data-360-access-policies]
relations:
  - {predicate: dependsOn, object: kt:data-360-tagging-and-classification}
  - {predicate: alternativeTo, object: kt:salesforce-data-mask}
  - {predicate: contrastsWith, object: kt:field-level-security}
  - {predicate: consumedBy, object: kt:agentforce}
sources:
  - id: s1
    title: "Dynamic Data Masking Policies in Data 360"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_dynamic_data_masking_policies.htm&type=5
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Dynamic Masking Types in Data 360"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=data.c360_a_types_of_dynamic_data_masking.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Set Up Your Policy Frameworks (Data 360 Data Governance Strategies)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/set-up-your-policy-frameworks
    type: official-learning
    accessed: 2026-11-29
  - id: s4
    title: "Get to Know Data 360 Governance (Data Cloud Governance: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-governance-quick-look/get-to-know-data-cloud-governance
    type: official-learning
    accessed: 2026-11-29
  - id: s5
    title: "Data Cloud Governance: Protecting Your Data in the Agentic Landscape"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2025/data-cloud-governance-protecting-your-data-agentforce
    type: official-blog
    accessed: 2026-11-29
created: 2026-11-29
---

# Dynamic Data Masking in Data 360

**Dynamic data masking** in Data 360 (formerly Data Cloud) is a governance policy that conceals sensitive values
from users who aren't authorized to see them, while leaving the data usable. It works at query time: the value a
user receives is redacted, nulled or rounded on the way out, and the data stored in Data 360 is not changed.[^s1][^s2]
Salesforce describes it as one of two main policy families in Data 360's policy-based governance. Data access
policies decide whether a user can see an object, field or record at all. Masking policies decide whether a visible
value is shown in clear or obscured.[^s3]

## How it works

Data 360 governance is built on **attribute-based access control (ABAC)**. Policies are evaluated against user
attributes, such as department or role, and against data attributes, meaning the tags and classifications attached
to objects and fields.[^s3] Because a policy targets a tag rather than a named field, a field that later receives the
same tag is covered automatically. Tags can be applied manually or by AI tagging, and tag propagation keeps them
consistent as data moves through its lifecycle.[^s3][^s4]

Salesforce's examples show the intent:

- A service agent sees only the last four digits of a Social Security Number, while authorized HR staff can see all of it.[^s3][^s5]
- Call-center contractors see masked email addresses but can still work cases.[^s3]
- PII is masked automatically for any user who lacks the required security clearance.[^s4]

**Evaluation order.** Access policies are checked first, to decide whether the user can reach the data. Masking
policies are checked second, to decide whether each visible value is returned masked or unmasked.[^s1] Across
policies, a deny always overrides an allow.[^s3]

## Masking types

Help documents three structured-data masking methods:[^s2]

- **Redaction** replaces characters with `X`, either the whole value or part of it, such as the first characters of an email address.[^s2]
- **Nullification** returns null instead of the value; for Boolean fields the masked value defaults to false.[^s2]
- **Rounding** lowers the precision of dates, datetimes and numbers, for example returning only the year as the first of January.[^s2]

Masking also covers **unstructured data**. For PDFs, text and HTML files, automatic content tagging and masking hide
personal, financial and health details in search and query results.[^s1]

## Scope and gotchas

- Masking applies to Data 360 objects and fields regardless of how they are accessed. Salesforce names Agentforce, analytics and segmentation among the surfaces where governed data is enforced.[^s1][^s5]
- Masking is not encryption. Data at rest in Data 360 is encrypted separately, and masking only changes what a query returns.[^s1]
- A masked value is still present in storage. Anyone an access policy or a later masking rule lets through sees the real value, so a broad allow can undo the intent of a mask.[^s1][^s3]
- Policies depend on good tagging. Untagged or mis-tagged fields are not masked, so review AI-suggested tags before relying on them.[^s3][^s4]
- Salesforce's guidance is to keep policies simple, reuse tags and attributes rather than duplicating policies, and test early with real user roles.[^s3]

## When to use it (and when not)

Use dynamic masking when a user group needs the record but not the full value of a sensitive attribute, for example
for an agent, an analyst or an AI agent grounded on Data 360 data.[^s3][^s5] When a group should not see a field or
record at all, use a data access policy instead, since access is the main tool for restricting visibility.[^s3]
Because masking happens only at query time inside Data 360, it doesn't protect CRM data copied into sandboxes;
that is a separate problem with its own tooling.[^s1]

## Connections

Dynamic data masking is **part of** `kt:data-cloud` (Data 360) governance and sits under the wider practice of
`kt:data-governance`.[^s4] It **depends on** `kt:data-360-tagging-and-classification`, because masking conditions read
the tags and classifications on data.[^s3] It **contrasts with** `kt:field-level-security`. FLS hides a CRM field
entirely, while a mask still returns an obscured value.[^s3] It is an **alternative to** `kt:salesforce-data-mask` only in name: that node covers masking
sandbox copies, while this one obscures values at query time without touching storage.[^s1] Masked values are
**consumed by** `kt:agentforce`, and they reach `kt:data-cloud-segmentation` the same way.[^s5] Masking of documents
ties it to `kt:unstructured-data-in-data-cloud`.[^s1] It sits beside `kt:einstein-trust-layer`, whose separate LLM data masking applies to
prompts rather than to Data 360 query results.

## Sources
[^s1]: Salesforce Help, "Dynamic Data Masking Policies in Data 360". https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_dynamic_data_masking_policies.htm&type=5 (accessed 2026-11-29)
[^s2]: Salesforce Help, "Dynamic Masking Types in Data 360". https://help.salesforce.com/s/articleView?id=data.c360_a_types_of_dynamic_data_masking.htm&language=en_US&type=5 (accessed 2026-11-29)
[^s3]: Trailhead, "Set Up Your Policy Frameworks". https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/set-up-your-policy-frameworks (accessed 2026-11-29)
[^s4]: Trailhead, "Get to Know Data 360 Governance". https://trailhead.salesforce.com/content/learn/modules/data-cloud-governance-quick-look/get-to-know-data-cloud-governance (accessed 2026-11-29)
[^s5]: Salesforce Admins, "Data Cloud Governance: Protecting Your Data in the Agentic Landscape". https://admin.salesforce.com/blog/2025/data-cloud-governance-protecting-your-data-agentforce (accessed 2026-11-29)
