---
id: kt:einstein-engagement-scoring
type: Feature
title: Einstein Engagement Scoring
aliases: [Einstein Engagement Scoring for Email, Einstein Engagement Scoring for Mobile, Einstein Scoring Split, engagement personas]
domain: data-cloud-and-ai
summary: >-
  A predictive Einstein feature in Marketing Cloud Engagement that scores each contact's likelihood to engage with
  email and MobilePush messages and groups contacts into personas for segmentation and Journey Builder splits.
release: "Winter '27"
status: current
broader: [kt:marketing-cloud-engagement]
related: [kt:einstein-send-time-optimization, kt:einstein-engagement-frequency, kt:einstein-lead-scoring, kt:einstein-copy-insights]
relations:
  - {predicate: consumedBy, object: kt:journey-builder}
sources:
  - id: s1
    title: "Einstein Engagement Scoring"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=mc_anb_einstein_engagement_scoring.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Engagement Scoring Benefits & Insights"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-engagement-scoring-in-marketing-cloud/explore-engagement-scoring-
    type: official-learning
    accessed: 2026-12-15
  - id: s3
    title: "Engagement Personas in Journey Builder"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-engagement-scoring-in-marketing-cloud/use-engagement-personas-in-journey-builder
    type: official-learning
    accessed: 2026-12-15
  - id: s4
    title: "Einstein Engagement Scoring for Mobile Model Card"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_engagement_scoring_for_mobile_model_card.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Einstein Engagement Scoring for MobilePush Data Extension"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_engagement_scoring_mobile_data_extension.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Overview of Einstein in Marketing Cloud"
    publisher: University of Colorado
    url: https://cu.edu/crm/integrated-online-services/posts/overview-einstein-marketing-cloud
    type: community
    accessed: 2026-12-15
created: 2026-12-15
---

# Einstein Engagement Scoring

Einstein Engagement Scoring (EES) is a machine-learning feature of Marketing Cloud Engagement that predicts how likely each contact is to engage with email and MobilePush messages.[^s1] For email, it scores the likelihood that a subscriber will open, click, stay subscribed, or convert on the website. Marketers use the results to build audiences, target personas and split journeys.[^s2]

## How it works

**Email.** The dashboard shows predicted engagement by persona, plus separate tiles for subscriber retention, opens, clicks and web conversions over the next 7 days.[^s2] Each tile also carries a change from last week, an audience health indicator and a model confidence indicator.[^s6]

**Mobile.** The mobile model returns five scores per contact for each app: the chance of tapping a push, the chance of an inferred open, predicted time in app and predicted sessions over the next 7 days, and overall app engagement. It learns from up to 90 days of push and app activity. It excludes demographic data, purchased data and the text of the message.[^s4] Each org gets a model trained on its own data unless it opts in to global models.[^s4]

**Output tables.** Scores are written to data extensions. Salesforce Help names them `Einstein_MC_Predictive_Scores` for email and `Einstein_MC_MobilePush_Scores` for push.[^s1] Marketers can build filtered data extensions from these tables for segmentation.[^s2]

## Personas

Email personas come from a blended score in which clicks are the main signal:[^s3]

- **Loyalists** open and click often. Offer them exclusives, events or more frequent sends.[^s3]
- **Window Shoppers** open often but click little. Test calls to action, recommendations and incentives.[^s3]
- **Selective Subscribers** open little but click when they do. Work on subject lines and personalization.[^s3]
- **Win-back/Dormant** contacts rarely open or click. Try a win-back offer, a preference survey or another channel.[^s3]

MobilePush uses a different scale, running from Most Engaged through More and Less Engaged to Least Engaged.[^s5]

## Using scores in a journey

The Scoring Split activity in Journey Builder routes contacts down different paths. For email it can split on persona or on the likelihood to open, click, unsubscribe or convert. For mobile, the marketer picks the app and a blended Mobile Engagement option, then adds a path for each engagement group.[^s3]

## Setup

An admin activates the feature in Setup. Salesforce Help gives a threshold of at least 1,000 events in the 90 days before activation, and says first scores typically appear in 24–48 hours but can take up to 90 days.[^s1] Trailhead describes a notification email about 48 hours after activation, once the required data exists. The two data extensions are then created in a JourneyIQ folder.[^s2]

## Limits and gotchas

- Up to 250 business units per Enterprise ID are supported for email scoring.[^s1]
- A contact needs at least one push or open event to receive mobile scores.[^s4]
- Web conversion scoring is optional and needs the Collect Tracking Code on the website.[^s1]
- Open predictions are weaker than click predictions because some email clients mask opens. Einstein now weighs engagement and unsubscribe rates rather than opens alone.[^s2]
- Salesforce Help says scores refresh weekly, while Trailhead says personas update daily. Design journeys so they don't depend on same-day changes.[^s1][^s3]
- Trailhead calls the email table `MC_Einstein_Predictive_Scores`, unlike Help. Check the name in your own account before writing queries against it.[^s1][^s2]
- Don't delete or modify the score data extensions.[^s5] The University of Colorado's guide also tells its users not to send email directly from the email table.[^s6]
- The mobile model card limits mobile scoring to the Corporate, Enterprise and Enterprise+ editions.[^s4]

## When to use it (and when not)

Use EES when the question is *who* is likely to engage: suppressing or re-engaging dormant subscribers, rewarding loyal ones, or choosing which offer each group sees.[^s3][^s6] It doesn't choose the delivery hour; Einstein Send Time Optimization does that. Einstein Engagement Frequency covers how often to send.[^s6] New accounts with little send history will get limited value until enough events build up, unless they use global modeling data.[^s2]

## Connections

EES is a feature of `kt:marketing-cloud-engagement`, and `kt:journey-builder` consumes its scores through the Scoring Split.[^s3] It complements `kt:einstein-send-time-optimization` and `kt:einstein-engagement-frequency`, which tune timing and volume from the same kind of engagement history.[^s6] It is distinct from `kt:einstein-lead-scoring`: EES predicts how contacts respond to messages, not which sales leads will convert.[^s1]

## Sources

[^s1]: Salesforce Help, "Einstein Engagement Scoring". https://help.salesforce.com/s/articleView?id=mc_anb_einstein_engagement_scoring.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s2]: Trailhead, "Engagement Scoring Benefits & Insights". https://trailhead.salesforce.com/content/learn/modules/einstein-engagement-scoring-in-marketing-cloud/explore-engagement-scoring- (accessed 2026-12-15)
[^s3]: Trailhead, "Engagement Personas in Journey Builder". https://trailhead.salesforce.com/content/learn/modules/einstein-engagement-scoring-in-marketing-cloud/use-engagement-personas-in-journey-builder (accessed 2026-12-15)
[^s4]: Salesforce Help, "Einstein Engagement Scoring for Mobile Model Card". https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_engagement_scoring_for_mobile_model_card.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s5]: Salesforce Help, "Einstein Engagement Scoring for MobilePush Data Extension". https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_engagement_scoring_mobile_data_extension.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s6]: University of Colorado, "Overview of Einstein in Marketing Cloud". https://cu.edu/crm/integrated-online-services/posts/overview-einstein-marketing-cloud (accessed 2026-12-15)
