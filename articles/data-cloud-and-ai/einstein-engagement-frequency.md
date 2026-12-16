---
id: kt:einstein-engagement-frequency
type: Feature
title: Einstein Engagement Frequency
aliases: [EEF, Einstein Frequency Split, Frequency Split activity, Einstein frequency optimization, mc_eef_recommendation]
domain: data-cloud-and-ai
summary: >-
  A predictive Einstein feature that estimates how many marketing messages each contact can receive before engagement
  suffers, and labels contacts undersaturated, on target or saturated so journeys and lists can adjust send volume.
release: "Winter '27"
status: current
broader: [kt:marketing-cloud-engagement]
related: [kt:einstein-send-time-optimization, kt:einstein-engagement-scoring, kt:einstein-copy-insights]
relations:
  - {predicate: consumedBy, object: kt:journey-builder}
  - {predicate: consumedBy, object: kt:marketing-cloud-account-engagement}
  - {predicate: consumedBy, object: kt:engagement-studio}
sources:
  - id: s1
    title: "Einstein Engagement Frequency"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.mc_anb_eef.htm&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Einstein Engagement Frequency Model Card"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_engagement_frequency_model_card.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Send the Right Number of Messages"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-send-time-and-frequency-optimization/send-the-right-number-of-messages
    type: official-learning
    accessed: 2026-12-15
  - id: s4
    title: "Analyze Send Time and Frequency"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-send-time-and-frequency-optimization/analyze-send-time-and-frequency
    type: official-learning
    accessed: 2026-12-15
  - id: s5
    title: "How Einstein Engagement Frequency Works"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.pardot_einstein_engagement_frequency_how.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Activate Einstein Engagement Frequency"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.mc_anb_eef_activate.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s7
    title: "Einstein Engagement Frequency: Marketing Cloud and Account Engagement (Pardot)"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/einstein-engagement-frequency-marketing-cloud-and-account-engagement-pardot/
    type: community
    accessed: 2026-12-15
created: 2026-12-15
---

# Einstein Engagement Frequency

Einstein Engagement Frequency (EEF) is a machine-learning feature of Marketing Cloud Engagement that looks at each contact's engagement record and recommends how often to send them email or MobilePush messages.[^s2] The goal is to raise engagement and reduce unsubscribes by finding the point where more messages stop helping.[^s1] A separate version with the same purpose exists in Marketing Cloud Account Engagement (formerly Pardot).[^s5]

## How it works

The model is a recommendation system based on matrix factorization. It reads sends, bounces, opens, clicks, unsubscribes, spam complaints and timestamps, and returns a personal frequency band for each active subscriber plus an ideal band for the business unit. For MobilePush, the band is set per app. It doesn't use demographic data, third-party data or the content of the message. Each customer's model is trained only on that customer's own data.[^s2]

Contacts fall into saturation groups:[^s3]

- **Undersaturated**: has room for more. Add an email or two, or test new content.[^s3]
- **On Target**: receiving about the right number. Keep going.[^s3]
- **Almost Saturated**: an early warning offered as a journey path. The marketer defines it as 1 to 5 emails away from saturation, and should send only the most important messages.[^s3]
- **Saturated**: receiving too many. Limit email and consider another channel.[^s3]

## Using it in a journey

In Journey Builder, the marketer drags the Frequency Split activity onto the canvas and adds a path for each saturation group that needs its own treatment.[^s3] Contacts that match none of the chosen paths follow a default Remainder path. After the journey runs, the activity shows how many contacts were evaluated and which path they took.[^s7]

## Dashboard

The email dashboard shows how many contacts fall into each group, how last month's sending contributed to saturation, and the average open, click and unsubscribe rates at each send frequency. The MobilePush version adds an app selector and an opt-out chart.[^s4] A What-If analyzer helps marketers work out how to get more contacts on target.[^s1]

## Setup

An admin activates EEF for each business unit (MID) in Marketing Cloud Engagement Setup, with separate tabs for Email and MobilePush. Journey Builder must be provisioned first, and MobilePush also needs at least one mobile app. Activation can take up to 72 hours.[^s6]

## Limits and gotchas

- **Send variety is required.** The business unit's audience must have received at least five email variants over 28 days, where a variant means a different sending frequency. A weekly newsletter sent to everyone at once counts as one variant and produces no results.[^s1]
- The model also needs at least 10 subscribers, and the model card lists Corporate, Enterprise and Enterprise+ editions.[^s2]
- Only commercial email is analyzed. Transactional and test sends are left out, so they don't show up as message pressure.[^s1]
- Salesforce describes the data window in two ways: the overview bases metrics on the past 28 days, while the model card lists up to 90 days of history as input.[^s1][^s2]
- Subscribers with too little data still get a label, inferred from how scores are distributed across the same tenant. Treat labels for new contacts with caution.[^s1]
- Email scores refresh weekly, so a split won't react to what a contact did today.[^s2]
- EEF recommends; it doesn't enforce. Ranking messages by saturation and manually capping frequency per campaign are outside its intended use.[^s2]
- Activating the current version removes the older undersaturation and oversaturation data extensions left from before the October 2020 upgrade. Check for queries or audiences that still use them.[^s6]

## In Account Engagement

The Account Engagement version needs the Advanced or Premium edition. It considers 90 days of engagement but focuses on the past 28 to assign a status. It needs five or more send variations within 28 days, with at least 10 recipients in each, and it ignores operational emails.[^s5] The result is stored on the prospect in the `mc_eef_recommendation` field, which can drive an Engagement Studio rule or a dynamic suppression list.[^s7]

## When to use it (and when not)

Use EEF when several teams or campaigns mail the same audience and fatigue is a concern, or when unsubscribes rise with volume. It suits programs whose send cadence already varies between contacts. It adds little for a single newsletter sent on a fixed schedule, because there is no variation to learn from.[^s1] It answers *how often*; use Einstein Send Time Optimization for *when*. The two can be combined in one journey.[^s7]

## Connections

EEF is a feature of `kt:marketing-cloud-engagement`, and `kt:journey-builder` consumes its labels through the Frequency Split.[^s3] `kt:marketing-cloud-account-engagement` has its own version, whose status `kt:engagement-studio` programs can test in a rule.[^s5][^s7] It is a sibling of `kt:einstein-send-time-optimization`, which shares a dashboard area and picks the hour rather than the volume.[^s4] `kt:einstein-engagement-scoring` is the other related split: it groups contacts by likelihood to engage, while EEF groups them by message load.[^s7]

## Sources

[^s1]: Salesforce Help, "Einstein Engagement Frequency". https://help.salesforce.com/s/articleView?language=en_US&id=sf.mc_anb_eef.htm&type=5 (accessed 2026-12-15)
[^s2]: Salesforce Help, "Einstein Engagement Frequency Model Card". https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_engagement_frequency_model_card.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s3]: Trailhead, "Send the Right Number of Messages". https://trailhead.salesforce.com/content/learn/modules/einstein-send-time-and-frequency-optimization/send-the-right-number-of-messages (accessed 2026-12-15)
[^s4]: Trailhead, "Analyze Send Time and Frequency". https://trailhead.salesforce.com/content/learn/modules/einstein-send-time-and-frequency-optimization/analyze-send-time-and-frequency (accessed 2026-12-15)
[^s5]: Salesforce Help, "How Einstein Engagement Frequency Works". https://help.salesforce.com/s/articleView?id=sf.pardot_einstein_engagement_frequency_how.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s6]: Salesforce Help, "Activate Einstein Engagement Frequency". https://help.salesforce.com/s/articleView?id=sf.mc_anb_eef_activate.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s7]: Salesforce Ben, "Einstein Engagement Frequency: Marketing Cloud and Account Engagement (Pardot)". https://www.salesforceben.com/einstein-engagement-frequency-marketing-cloud-and-account-engagement-pardot/ (accessed 2026-12-15)
