---
id: kt:einstein-lead-scoring
type: Feature
title: Einstein Lead Scoring
aliases: [Lead Scoring (Sales Cloud Einstein), Einstein Lead Score, Lead Score field]
domain: data-cloud-and-ai
summary: >-
  A predictive Sales Cloud Einstein feature that scores each lead from 1 to 99 on how closely it matches the org's
  own lead conversion patterns, so reps can work the most promising leads first.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:einstein-opportunity-scoring, kt:lead-conversion, kt:einstein-behavior-scoring, kt:sales-engagement]
relations:
  - {predicate: alternativeTo, object: kt:einstein-prediction-builder}
  - {predicate: consumedBy, object: kt:crm-analytics}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
sources:
  - id: s1
    title: "Set Up Sales Cloud Einstein (Sales Cloud Einstein Implementation Guide)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/sales_einstein_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Target the Best Leads"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/ai_sales/units/ai_sales_leads
    type: official-learning
    accessed: 2026-12-11
  - id: s3
    title: "Einstein Behavior and Lead Scoring Overview"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lead-scoring-and-grading-in-account-engagement/einstein-scoring-in-account-engagement
    type: official-learning
    accessed: 2026-12-11
  - id: s4
    title: "Explore Einstein Features for Account Engagement"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/account-engagement-for-targeted-audiences/explore-einstein-features-for-account-engagement
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Einstein Lead Scoring

Einstein Lead Scoring is the Sales Cloud Einstein feature that ranks leads by their likelihood to convert. Instead of a hand-built points scheme, it learns from the org's own history of which leads became customers and gives every lead a score from 1 to 99 reflecting how well it fits those conversion patterns.[^s1] Trailhead puts it simply: the higher the score, the hotter the lead, and the feature also surfaces which details about each lead move its score the most.[^s2] Account Engagement material describes it as analyzing all historical field data on the Lead object, producing a numeric score that is unique to lead records.[^s3]

## How it works

Admins enable the feature in Setup and make three choices: the conversion milestone that counts as success, which leads to score, and which lead fields the model should consider.[^s1] Leads can be split into segments, for example by region or product line, so that each segment gets its own model. Each segment, including the default all-leads segment, must meet the data minimums on its own.[^s1]

When an org lacks enough conversion history, Einstein starts with a global model built from anonymized data across many Salesforce customers. Once enough of the org's own lead data exists, it builds an org-specific model and keeps whichever model performs better.[^s1] Einstein reanalyzes leads roughly every 10 days, so scores reflect recent conversion behavior rather than a fixed rule set.[^s1]

By default the model considers lead fields broadly, but encrypted lead fields are never used in the analysis. When an admin uses segments or custom field settings, any new lead field must be added by hand to each segment's included fields.[^s1]

## Where reps see the score

Scores appear on lead list views and on lead detail pages, where an Einstein component shows the score together with its top contributing factors. Trailhead suggests reps sort a list view by score and start at the top.[^s2] In Lightning Experience the component is placed on the lead record page with Lightning App Builder; in Salesforce Classic the Lead Score field goes on the page layout, and the guide notes it can't share a layout with the score-distribution report components.[^s1] Trailhead also points to dashboards that chart conversion rate by score, which help managers check whether high scores really convert.[^s2]

## Requirements, limits and gotchas

These figures come from Salesforce's Spring '23 implementation guide, the most detailed requirements document opened this run; confirm them in current Help before relying on them.[^s1]

- Data: at least 1,000 leads created in the last 200 days, with at least 120 of those converted to an account and contact.[^s1]
- Segments: every segment, including the default, has to meet the data minimums separately, so narrow segments can starve a model.[^s1]
- Licensing: Sales Cloud Einstein is an extra-cost add-on for Enterprise, Performance and Unlimited Editions, and only for standard Salesforce licenses.[^s1]
- Setup needs Customize Application and Modify All Data permissions.[^s1]
- Platform encryption isn't supported with Sales Cloud Einstein, and neither is Government Cloud or Government Cloud Plus.[^s1]
- Sandboxes: the feature needs at least six months of data, so use a full sandbox and re-enable the feature after each refresh.[^s1]
- If an org scores more than a million leads, the companion lead scoring analytics app may stop working.[^s1]

Each change to scoring settings updates the segment identifiers, so dashboard figures can be briefly inconsistent until scores recompute.[^s1] Apex that references the score field should not be deployed before enablement finishes, or those references become invalid.[^s1]

## When to use it (and when not)

Use Einstein Lead Scoring when a team has steady lead volume and enough conversion history, and wants prioritization driven by outcomes rather than guesswork.[^s1][^s2] It answers how interested the business should be in a lead. Einstein Behavior Scoring in Account Engagement answers the opposite question, how interested a prospect is in the business, using engagement signals on a 0 to 100 scale.[^s3] The two complement each other, and Sales Cloud Einstein or High Velocity Sales customers can use Lead Scoring without Account Engagement.[^s4] For outcomes or objects the packaged score does not cover, a custom model built in Einstein Prediction Builder is the alternative.[^s1]

## Connections

Einstein Lead Scoring is **part of** `kt:sales-cloud` through the Sales Cloud Einstein add-on,[^s1] and it is the lead-side sibling of `kt:einstein-opportunity-scoring`, which predicts deal outcomes.[^s1] It learns from `kt:lead-conversion` history, since the chosen conversion milestone defines a successful outcome.[^s1] It is related to `kt:einstein-behavior-scoring` in `kt:marketing-cloud-account-engagement`, which measures prospect engagement instead of fit,[^s3] and to `kt:sales-engagement` (formerly High Velocity Sales), whose customers also get access.[^s4] Its scores are **consumed by** `kt:crm-analytics` dashboards,[^s2] its Lightning component is **configured via** `kt:lightning-app-builder`,[^s1] and it is an **alternative to** `kt:einstein-prediction-builder` for custom predictions.[^s1]

## Sources
[^s1]: Salesforce, "Set Up Sales Cloud Einstein" (Spring '23). https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/sales_einstein_implementation_guide.pdf (accessed 2026-12-11)
[^s2]: Trailhead, "Target the Best Leads". https://trailhead.salesforce.com/modules/ai_sales/units/ai_sales_leads (accessed 2026-12-11)
[^s3]: Trailhead, "Einstein Behavior and Lead Scoring Overview". https://trailhead.salesforce.com/content/learn/modules/lead-scoring-and-grading-in-account-engagement/einstein-scoring-in-account-engagement (accessed 2026-12-11)
[^s4]: Trailhead, "Explore Einstein Features for Account Engagement". https://trailhead.salesforce.com/content/learn/modules/account-engagement-for-targeted-audiences/explore-einstein-features-for-account-engagement (accessed 2026-12-11)
