---
id: kt:einstein-behavior-scoring
type: Feature
title: Einstein Behavior Scoring
aliases: [Einstein Behavior Score, Pardot Einstein Behavior Scoring, Behavior Score]
domain: data-cloud-and-ai
summary: >-
  A machine learning feature of Marketing Cloud Account Engagement (formerly Pardot) that gives each prospect a 0 to 100
  score for how ready to buy their engagement makes them look, with positive and negative reasons for the score.
release: "Winter '27"
status: current
broader: [kt:marketing-cloud-account-engagement, kt:machine-learning]
related: [kt:einstein-lead-scoring, kt:einstein-engagement-scoring, kt:einstein-opportunity-scoring]
relations:
  - {predicate: requiresLicense, object: kt:marketing-cloud-account-engagement}
  - {predicate: consumedBy, object: kt:engagement-studio}
  - {predicate: consumedBy, object: kt:b2b-marketing-analytics}
  - {predicate: contrastsWith, object: kt:prospect-scoring-and-grading}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
sources:
  - id: s1
    title: "Einstein Behavior Scoring"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=pardot_einstein_behavior_scoring.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Considerations for Behavior Scoring"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=pardot_einstein_behavior_scoring_considerations.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "How Behavior Scoring Works"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=pardot_einstein_behavior_score_how_it_works.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "Enable Einstein Behavior Scoring"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.pardot_einstein_behavior_scoring_setup.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s5
    title: "Einstein Behavior and Lead Scoring Overview"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lead-scoring-and-grading-in-account-engagement/einstein-scoring-in-account-engagement
    type: official-learning
    accessed: 2026-12-18
  - id: s6
    title: "Machine Learning Driven Sales and Marketing for Everyone with Einstein Behavior Scoring (Part 1)"
    publisher: Salesforce Engineering Blog
    url: https://engineering.salesforce.com/machine-learning-driven-sales-and-marketing-for-everyone-with-einstein-behavior-scoring-part-1-afdb76a5a480/
    type: official-blog
    accessed: 2026-12-18
  - id: s7
    title: "Einstein Behavior Scoring Dashboard for B2B Marketing Analytics"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.pardot_b2bma_einstein_behavior_scoring_dashboard.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-18
created: 2026-12-18
---

# Einstein Behavior Scoring

Einstein Behavior Scoring is a machine learning feature of Marketing Cloud Account Engagement (formerly Pardot). It looks at how each prospect engages with marketing and gives them a score from 0 to 100 that shows how ready they seem to buy.[^s1] Each score comes with positive and negative reasons, and prospects are ranked against the rest of the database.[^s3][^s5] It launched as part of Pardot Einstein in Spring 2019.[^s6]

## How it works

The model learns from Account Engagement data (visitor activity, lifecycle stage and lifecycle history) and from Salesforce data (the lead and contact records linked to prospects, and opportunity contact roles).[^s3] It weights each activity by type, asset, how often it happens and how recent it is. For example, an email opened last week counts for more than a form submitted 90 days ago.[^s3] Signals that can push a score up or down include email opens, file, form and video views, event registrations and check-ins, unsubscribes and spam complaints.[^s3]

A prospect counts as converted, and stops being scored, when its lead or contact is linked to an opportunity, when its contact is an opportunity contact role, or when its lifecycle stage becomes Sales Qualified Lead.[^s3] The org starts on a baseline model. Once it has enough data, the model learns patterns specific to the org's own prospects and assets.[^s3] Salesforce engineers describe training several candidate models per org and picking a winner through a "model tournament."[^s6] Decay is built in, so admins no longer need to reset scores to zero by hand.[^s5]

## Where the score shows up

Admins turn the feature on in Marketing Setup by searching for Einstein and selecting Einstein Behavior Scoring.[^s4] Optional steps add a Behavior Score column to Lead and Contact list views and a Behavior Score card with insights to Lead and Contact Lightning pages.[^s4] The score can also drive Engagement Studio programs, Account Engagement automations, workflow rules and Process Builder criteria, and it appears in the Insights section of the prospect record.[^s1] An optional Einstein Behavior Scoring dashboard in B2B Marketing Analytics shows which engagement activities and assets most influence opportunities.[^s7]

## Requirements, limits and gotchas

The Help pages list Account Engagement Advanced Edition (some pages add Premium) with Salesforce Enterprise, Performance or Unlimited Edition.[^s1][^s2] Viewing scores on Lightning pages needs the Sales Cloud User, Service Cloud User or CRM User permission set.[^s4]

The considerations page, checked against Winter '27, sets these rules:[^s2]

- The org needs at least 6 months of prospect engagement data and at least 20 prospects linked to opportunities.[^s2]
- A prospect needs engagement activity from the past year to be scored.[^s2]
- Scores can take up to 24 hours to appear after enabling, and they are typically updated every 4 hours.[^s2]
- Person accounts are not supported, and prospects with the "Disable CRM Sync" automation action are not scored.[^s2]
- A lead or contact linked to several prospects across business units can't be scored, and duplicate prospects are not merged.[^s2]
- Prospects already tied to an opportunity when the feature is turned on train the model but get no score.[^s2]

The Trailhead unit gives looser figures, a year of engagement data and up to 48 hours for scores to appear, so plan for the longer timeline.[^s5]

## When to use it (and when not)

Standard Account Engagement scoring adds points for a prospect's activities by rules, and that score has no upper bound.[^s5][^s6] Einstein Behavior Scoring instead uses an algorithm and ranks each prospect against others on a fixed 0 to 100 scale, which makes it easier to compare prospects and set handoff thresholds.[^s5][^s6] Use it when the org has enough conversion history. Keep rule-based scoring and grading when you need fully transparent point values. Einstein Lead Scoring answers a different question: it studies historical field data on the Lead object to predict fit, and Sales Cloud Einstein customers can use it without Account Engagement.[^s5]

## Connections

Einstein Behavior Scoring is part of `kt:marketing-cloud-account-engagement` and **requires** that license, and it is an applied form of `kt:machine-learning`.[^s1][^s6] It **contrasts with** the rule-based `kt:prospect-scoring-and-grading`.[^s5] Its score is **consumed by** `kt:engagement-studio` and other automations, and by the `kt:b2b-marketing-analytics` dashboard.[^s1] Its Lightning card is **configured via** `kt:lightning-app-builder` on lead and contact pages.[^s4] It is related to `kt:einstein-lead-scoring`, which scores fit rather than engagement,[^s5] and, as a sibling Einstein score, to `kt:einstein-engagement-scoring` and `kt:einstein-opportunity-scoring`. Its training stops at the point where a prospect is linked to an opportunity, the handoff where opportunity-level scoring takes over.[^s3]

## Sources
[^s1]: Salesforce Help, "Einstein Behavior Scoring". https://help.salesforce.com/s/articleView?id=pardot_einstein_behavior_scoring.htm&language=en_US&type=5 (accessed 2026-12-18)
[^s2]: Salesforce Help, "Considerations for Behavior Scoring". https://help.salesforce.com/s/articleView?id=pardot_einstein_behavior_scoring_considerations.htm&language=en_US&type=5 (accessed 2026-12-18)
[^s3]: Salesforce Help, "How Behavior Scoring Works". https://help.salesforce.com/s/articleView?id=pardot_einstein_behavior_score_how_it_works.htm&language=en_US&type=5 (accessed 2026-12-18)
[^s4]: Salesforce Help, "Enable Einstein Behavior Scoring". https://help.salesforce.com/s/articleView?language=en_US&id=sf.pardot_einstein_behavior_scoring_setup.htm&amp=&type=5 (accessed 2026-12-18)
[^s5]: Trailhead, "Einstein Behavior and Lead Scoring Overview". https://trailhead.salesforce.com/content/learn/modules/lead-scoring-and-grading-in-account-engagement/einstein-scoring-in-account-engagement (accessed 2026-12-18)
[^s6]: Salesforce Engineering Blog, "Machine Learning Driven Sales and Marketing for Everyone with Einstein Behavior Scoring (Part 1)". https://engineering.salesforce.com/machine-learning-driven-sales-and-marketing-for-everyone-with-einstein-behavior-scoring-part-1-afdb76a5a480/ (accessed 2026-12-18)
[^s7]: Salesforce Help, "Einstein Behavior Scoring Dashboard for B2B Marketing Analytics". https://help.salesforce.com/s/articleView?language=en_US&id=sf.pardot_b2bma_einstein_behavior_scoring_dashboard.htm&amp=&type=5 (accessed 2026-12-18)
