---
id: kt:object-limits-and-allocations
type: Limit
title: Object Limits and Allocations
aliases: [Object Limits page, per-object limits, custom object limit, relationships per object limit, roll-up summary field limit, Custom Relationship Fields limit]
domain: data-model
summary: >-
  The per-object and per-org schema caps that bound a Salesforce data model, such as custom objects per edition,
  custom fields, relationship fields and roll-up summary fields per object, together with the Object Limits page in
  Object Manager that shows how much of each allocation an object has used.
release: "Winter '27"
status: current
broader: [kt:governor-limits, kt:object-manager]
related: [kt:custom-objects, kt:custom-fields, kt:roll-up-summary-field, kt:lookup-vs-master-detail, kt:deleted-fields-and-field-undelete, kt:custom-index-limits]
relations:
  - {predicate: contrastsWith, object: kt:data-and-file-storage-allocations}
  - {predicate: dependsOn, object: kt:salesforce-editions}
  - {predicate: consumedBy, object: kt:second-generation-managed-packages}
sources:
  - id: s1
    title: "Increase Maximum Number of Custom Fields per Entity"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005223994&language=en_US&type=1
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Increase the maximum relationships (master-detail plus lookup) allowed per object"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000386135&language=en_US&type=1
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Increase the Maximum Limit of Roll-Up Summary Fields on Salesforce Objects"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000386702&language=en_US&type=1
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Increase the Custom Object Limit"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000386653&language=en_US&type=1
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Understanding Your Custom Objects and Settings"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005135161&language=en_US&type=1
    type: official-docs
    accessed: 2026-11-30
  - id: s6
    title: "Find Object Management Settings"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.extend_click_find_objectmgmt_parent.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-11-30
  - id: s7
    title: "Salesforce Enterprise Edition Allocations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.overview_limits_enterprise.htm&type=5
    type: official-docs
    accessed: 2026-11-30
created: 2026-11-30
---

# Object Limits and Allocations

Every Salesforce object carries a set of schema allocations: how many custom fields it may hold, how many lookup and
master-detail fields can point out of it, how many roll-up summary fields it can compute, and so on. Above those sits
an org-wide allocation of custom objects that depends on the edition. Unlike transaction governor limits, these caps
are not hit at runtime by a busy trigger; they are hit at design time, when an admin tries to add one more field or
relationship and Setup refuses.[^s1][^s2][^s4]

## Where to see them

In Lightning Experience, open Setup, go to **Object Manager**, pick the object and choose **Object Limits**; in
Salesforce Classic the same table appears as the **Limits** section of the object's setup page.[^s1][^s2] Salesforce
describes the Standard Object Limits page as usage details for an object's customizations, such as custom fields
added and sharing rules applied.[^s6] Each row compares current usage with the allocation, so the page is the first
stop for capacity planning: for example, the **Custom Fields** row shows field headroom and the **Custom Relationship
Fields** row shows how many lookup and master-detail fields remain.[^s1][^s2] The edition allocation pages list the
wider set of per-object caps, including validation rules, sharing rules, lookup filters and field history tracking,
for each edition.[^s7]

## Key allocations

- **Custom objects per org.** Defaults run from 5 in Contact Manager and 50 in Group and Professional to 200 in Enterprise, 400 in Developer and 2,000 in Unlimited and Performance; Essentials gets none.[^s4]
- **Custom object hard cap.** No org can exceed 3,000 custom objects in total, whether created or installed, and Salesforce says that ceiling cannot be raised.[^s4]
- **Custom fields per object.** Edition allocations range from 5 (Personal) to 500 (Enterprise, Developer) and 800 (Unlimited, Performance); hard limits of 900 apply to core objects such as Account, Case and Opportunity.[^s1]
- **Relationship fields.** Lookup plus master-detail fields default to 40 per object with a hard maximum of 50, and an object may have at most two master-detail relationships.[^s2]
- **Roll-up summary fields.** The default is 25 per object; Support can raise it to a fixed maximum of 40 in Group, Professional, Enterprise, Unlimited/Performance and Developer editions.[^s3]

## What counts, and what doesn't

Managed packages change the arithmetic. Custom objects from a publicly listed AppExchange managed package do not
count against the edition's object allocation, so an Enterprise org can build 200 objects and still install 50 more
from public packages, up to the 3,000 hard cap.[^s4] Fields from AppExchange-certified packages likewise can exceed
the edition's field allocation up to the object's hard limit.[^s1] The exemption is narrow: objects from unpublished
managed packages and from unmanaged or unlocked packages do count.[^s5] Historical Trending objects, which Salesforce
generates with an `__hd` suffix (for example for Opportunity), are neither custom objects nor custom settings and do
not consume the object allocation.[^s5]

## Raising a limit

Increases come through three different doors depending on the allocation.[^s1][^s2][^s3][^s4]

- **Edition-bound limits.** Custom object and custom field allocations are tied to the edition; Support cannot raise them, so the routes are an edition upgrade or removing unused objects and fields.[^s1][^s4]
- **Relationship fields.** A case with the Feature Activations & Limits team can lift lookup capacity toward the hard maximum of 50 in production or sandbox orgs, but not in Developer Edition orgs.[^s2]
- **Roll-up summaries.** A System Administrator files a limit-increase request with Support; past 40 there is no further relief.[^s3]

Salesforce attaches the same caveat to relationship and roll-up increases: more of them can degrade performance, and
for roll-ups it suggests reports as an alternative before asking for more.[^s2][^s3] Reviews can take several
days, so request headroom before a release that needs it rather than during deployment.[^s2]

## Gotchas and design guidance

Treat each object's allocation as a budget shared by every team and package that touches it. Because hard limits
cannot be raised, an object nearing 40 roll-ups or 50 relationships is a signal to redesign, for instance by moving
summaries to reports or splitting attributes into a child object, rather than to file another case.[^s2][^s3]
When an object is already at its edition's field allocation, deleting unused fields is the only way to make room
short of an upgrade.[^s1] Check the Object Limits page as part of design review and before installing packages, since installed
components share the same objects as your own customizations.[^s1][^s5]

## Connections

These allocations are a design-time sibling of `kt:governor-limits` and are read from `kt:object-manager`.[^s1]
They constrain `kt:custom-objects` and `kt:custom-fields`, cap `kt:roll-up-summary-field` usage, and bound
the relationship choices discussed in `kt:lookup-vs-master-detail`.[^s2][^s3][^s4] Their size depends on the
org's edition (`kt:salesforce-editions`), and packaged components such as
`kt:second-generation-managed-packages` draw on them under the exemption rules above.[^s4][^s5] They contrast with
`kt:data-and-file-storage-allocations`, which meter records and files rather than schema, and sit beside
`kt:custom-index-limits`, another per-object cap that is raised through Support.[^s2]

## Sources

[^s1]: Salesforce Help, "Increase Maximum Number of Custom Fields per Entity". https://help.salesforce.com/s/articleView?id=005223994&language=en_US&type=1 (accessed 2026-11-30)
[^s2]: Salesforce Help, "Increase the maximum relationships (master-detail plus lookup) allowed per object". https://help.salesforce.com/s/articleView?id=000386135&language=en_US&type=1 (accessed 2026-11-30)
[^s3]: Salesforce Help, "Increase the Maximum Limit of Roll-Up Summary Fields on Salesforce Objects". https://help.salesforce.com/s/articleView?id=000386702&language=en_US&type=1 (accessed 2026-11-30)
[^s4]: Salesforce Help, "Increase the Custom Object Limit". https://help.salesforce.com/s/articleView?id=000386653&language=en_US&type=1 (accessed 2026-11-30)
[^s5]: Salesforce Help, "Understanding Your Custom Objects and Settings". https://help.salesforce.com/s/articleView?id=005135161&language=en_US&type=1 (accessed 2026-11-30)
[^s6]: Salesforce Help, "Find Object Management Settings". https://help.salesforce.com/s/articleView?id=sf.extend_click_find_objectmgmt_parent.htm&language=en_US&type=5 (accessed 2026-11-30)
[^s7]: Salesforce Help, "Salesforce Enterprise Edition Allocations". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.overview_limits_enterprise.htm&type=5 (accessed 2026-11-30)
