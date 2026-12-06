---
id: kt:data-360-profile-explorer
type: Tool
title: Profile Explorer (Data 360)
aliases: [Data 360 Profile Explorer, Data Cloud Profile Explorer, Salesforce CDP Profile Explorer, Profile Explorer tab]
domain: data-cloud-and-ai
summary: >-
  The Data 360 (formerly Data Cloud) viewer for looking up a single unified individual and seeing its consolidated
  profile, with related records, engagements and calculated-insight measures shown through configurable Lightning apps.
release: "Winter '27"
status: current
broader: [kt:data-cloud]
related: [kt:calculated-insights, kt:data-model-objects, kt:customer-360, kt:service-cloud]
relations:
  - {predicate: dependsOn, object: kt:identity-resolution}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
  - {predicate: contrastsWith, object: kt:data-360-data-explorer}
sources:
  - id: s1
    title: "Data 360 Unified Profile Lightning Apps"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_data_cloud_lightning_apps.htm&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "Understand Unified Profiles and Their Impacts on Data Strategy"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-and-identity-in-salesforce-cdp/get-to-know-unified-profiles
    type: official-learning
    accessed: 2026-12-06
  - id: s3
    title: "Create Effective Identity Resolution Rulesets for Data 360"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-and-identity-in-salesforce-cdp/configure-identity-resolution-rules
    type: official-learning
    accessed: 2026-12-06
  - id: s4
    title: "Identity Resolution Calculated Insight: Outlier Unified Profiles"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.c360_a_resolution_troubleshooting_ci_outlier_unified_profiles.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s5
    title: "Enhance Customer Service with Data Cloud Insights"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service-and-data-cloud-quick-look/enhance-service-with-data-cloud-insights
    type: official-learning
    accessed: 2026-12-06
  - id: s6
    title: "Exercise 5: Create Unified Profile"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/workshops/agentforce-workshop/data-cloud/5-create-unified-profile
    type: official-learning
    accessed: 2026-12-06
created: 2026-12-06
---

# Profile Explorer (Data 360)

**Profile Explorer** is the place in Data 360 (Data Cloud was renamed Data 360 in October 2025) where a user looks
up one customer and sees the **unified profile** that identity resolution built for them.[^s2][^s5] Where most Data
360 screens work on whole objects or audiences, Profile Explorer is person-centred: it opens a unified individual
record page and assembles related data around it.[^s1] Trailhead notes that the profile you see there keeps
changing as new source profiles are matched or existing ones are updated.[^s2]

## What a unified profile is

Profile Explorer only has something to show after an identity resolution ruleset has run. A unified profile is not
just the Unified Individual record: Trailhead describes it as the Unified Individual data model object together
with the unified link object that ties it back to every contributing source record.[^s2] Because the source data is
retained rather than overwritten, the profile keeps its lineage, and the result is mutable as rules or data
change.[^s2] Profiles are first created within 24 hours of publishing a ruleset, and later rule changes are processed
daily.[^s3]

## How the profile page is built

The unified individual record page in Profile Explorer is assembled from three standard **Data 360 Unified Profile
Lightning apps**, each configured in Lightning App Builder:[^s1]

- **Data 360 Profile Related Records** lists records related to the unified profile.[^s1]
- **Data 360 Profile Engagements** shows the person's engagement activity.[^s1]
- **Data 360 Profile Insights** surfaces a single measure taken from a calculated insight you choose.[^s1]

Trailhead's service scenario shows what this adds up to: web engagement, transaction history and product data
brought together as one 360-degree customer view in Profile Explorer, alongside derived metrics such as CSAT and
customer effort scores.[^s5]

## Using it in practice

The most common practitioner use is **quality control of identity resolution**. Trailhead's best practice is to
review unified profiles in Profile Explorer regularly to judge whether a ruleset needs tuning, since adding match
rules raises the consolidation rate and removing them lowers it.[^s3] Salesforce's outlier-profile calculated
insight follows the same loop: it counts matched contact points per unified individual, and an unusually high
count (for example, hundreds of source records sharing one email address) points to a data quality problem. You
then take the Unified Individual ID that the insight returns and look that profile up in Profile Explorer.[^s4]
Suggested fixes are to remove repeated source values and re-ingest, or filter them with a formula field in the data
stream.[^s4]

## Limits and gotchas

- Profile Explorer is downstream of identity resolution: with no published ruleset, there is no unified profile to open.[^s2][^s3]
- It is a lookup-one-person tool. To browse or filter many records of a DMO, DLO or unified object, use Data Explorer.[^s6]
- The Profile Insights app displays one measure from the calculated insight you pick, so plan which metric matters most.[^s1]
- Unified profiles are mutable and follow the current ruleset, so don't treat what you see as a fixed record.[^s2][^s3]

## When to use it (and when not)

Use Profile Explorer to sanity-check matching, to investigate a suspicious profile, or to demo the "single view of
the customer" that Data 360 promises.[^s3][^s4][^s5] Use Data Explorer when you need column and filter views over a
whole object: Salesforce's workshop, for instance, uses Data Explorer with a last-name filter to show two source
Individual records and then one merged Unified Individual after resolution.[^s6]

## Connections

Profile Explorer is a **part of** `kt:data-cloud` and **depends on** `kt:identity-resolution`, which produces the
unified profiles it displays.[^s2][^s3] Its page is **configured via** `kt:lightning-app-builder` using the Unified
Profile Lightning apps, one of which reads `kt:calculated-insights`.[^s1] The records it shows are
`kt:data-model-objects` such as Unified Individual and its link object.[^s2] It **contrasts with**
`kt:data-360-data-explorer`, the object-level browser.[^s6] It is the admin-facing expression of the
`kt:customer-360` idea and supports `kt:service-cloud` scenarios built on a unified customer view.[^s5]

## Sources
[^s1]: Salesforce Help, "Data 360 Unified Profile Lightning Apps". https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_data_cloud_lightning_apps.htm&type=5 (accessed 2026-12-06)
[^s2]: Trailhead, "Understand Unified Profiles and Their Impacts on Data Strategy". https://trailhead.salesforce.com/content/learn/modules/data-and-identity-in-salesforce-cdp/get-to-know-unified-profiles (accessed 2026-12-06)
[^s3]: Trailhead, "Create Effective Identity Resolution Rulesets for Data 360". https://trailhead.salesforce.com/content/learn/modules/data-and-identity-in-salesforce-cdp/configure-identity-resolution-rules (accessed 2026-12-06)
[^s4]: Salesforce Help, "Identity Resolution Calculated Insight: Outlier Unified Profiles". https://help.salesforce.com/s/articleView?id=sf.c360_a_resolution_troubleshooting_ci_outlier_unified_profiles.htm&language=en_US&type=5 (accessed 2026-12-06)
[^s5]: Trailhead, "Enhance Customer Service with Data Cloud Insights". https://trailhead.salesforce.com/content/learn/modules/service-and-data-cloud-quick-look/enhance-service-with-data-cloud-insights (accessed 2026-12-06)
[^s6]: Salesforce Developers, "Exercise 5: Create Unified Profile". https://developer.salesforce.com/workshops/agentforce-workshop/data-cloud/5-create-unified-profile (accessed 2026-12-06)
