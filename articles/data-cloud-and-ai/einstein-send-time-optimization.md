---
id: kt:einstein-send-time-optimization
type: Feature
title: Einstein Send Time Optimization
aliases: [Einstein STO, Send Time Optimization, STO activity]
domain: data-cloud-and-ai
summary: >-
  A predictive Einstein feature in Marketing Cloud Engagement that uses each contact's recent engagement history to
  pick the hour they are most likely to engage, then holds email or push sends in Journey Builder until that hour.
release: "Winter '27"
status: current
broader: [kt:marketing-cloud-engagement]
related: [kt:einstein-engagement-frequency, kt:einstein-engagement-scoring, kt:einstein-copy-insights]
relations:
  - {predicate: consumedBy, object: kt:journey-builder}
sources:
  - id: s1
    title: "Send Messages at the Right Time (Einstein Send Time and Frequency Optimization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-send-time-and-frequency-optimization/send-messages-at-the-right-time-1
    type: official-learning
    accessed: 2026-12-14
  - id: s2
    title: "Analyze Send Time and Frequency (Einstein Send Time and Frequency Optimization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-send-time-and-frequency-optimization/analyze-send-time-and-frequency
    type: official-learning
    accessed: 2026-12-14
  - id: s3
    title: "Activate Einstein Features in Marketing Cloud Engagement"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-einstein-activation-quick-look/activate-einstein-features-in-marketing-cloud
    type: official-learning
    accessed: 2026-12-14
  - id: s4
    title: "Overview of Einstein in Marketing Cloud"
    publisher: University of Colorado
    url: https://cu.edu/crm/integrated-online-services/posts/overview-einstein-marketing-cloud
    type: community
    accessed: 2026-12-14
created: 2026-12-14
---

# Einstein Send Time Optimization

Einstein Send Time Optimization (STO) is a machine-learning feature of Marketing Cloud Engagement that works out when each contact is most likely to engage with a message and delays the send until then. It applies to email and to MobilePush notifications sent from Journey Builder journeys, and it chooses a time within a window the marketer sets rather than sending at a fixed hour for the whole audience.[^s1]

## How it works

STO learns from 90 days of engagement data. Einstein collects roughly 20 factors per contact, such as how many emails a contact received, how many they opened, and which days of the week they opened them. The model weights each factor and then gives every contact a likelihood score for each of the 168 hours in a week.[^s1] The University of Colorado's Marketing Cloud team describes the input as subscriber engagement with email sent from all business units in the enterprise over the past 90 days, and the output as the best send time per subscriber.[^s4]

In a journey, the marketer drags the Einstein STO activity onto the canvas immediately before the email or push activity it should time. The activity offers two windows: the best hour in the next 24 hours, or the best hour in the next week. Contacts wait in the STO activity until their predicted hour and then flow into the message.[^s1] A common pattern is to put a Wait activity first and then STO, so the send lands on the best hour after the planned delay.[^s4]

## Setup and prerequisites

STO is activated per business unit from Einstein in Marketing Cloud Engagement Setup, with separate Email and Mobile tabs; for push, the marketer picks which MobilePush apps to activate. Activation can take up to 72 hours to finish before the activity is useful in Journey Builder.[^s3][^s1] Einstein engagement features that rely on an account's own data need at least 7 days of engagement history. Global models draw on pooled data from many customers, and an enterprise must opt in to contribute to that pool; the status appears under Einstein Settings.[^s3]

## Measuring the effect

The STO dashboard, on the Einstein tab, shows results for the whole enterprise or one business unit, along with the account's time zone and a data quality score. It reports how many emails were analyzed, which days contacts are most likely to engage, and which hour Einstein would choose on a given day. Transactional emails, bounces and test sends are left out of these insights. A similar dashboard covers MobilePush by app.[^s2] Trailhead recommends proving the lift with a Path Optimizer test that splits a journey into three equal paths: no optimization, STO, and STO with randomized send times as a control. The winner is judged on email engagement and click rate.[^s1]

## Limits and gotchas

- STO only times the message that follows it; it must sit directly before the email or push activity on the canvas.[^s1]
- The longest window is one week, so STO cannot hold a contact for longer than that before sending.[^s1]
- After activation, allow up to 72 hours before relying on the model's predictions.[^s3]
- Insights ignore transactional sends, bounces and tests, so accounts that send mostly transactional mail have less to learn from.[^s2]
- STO picks the hour, not how often to send. Contact fatigue is the job of Einstein Engagement Frequency.[^s1][^s4]

## When to use it (and when not)

Use STO for promotional or nurture messages where a delay of hours or days is acceptable and engagement rates matter more than precise timing. Skip it for time-critical messages such as flash-sale deadlines or event reminders, where the send must happen at a known moment. Where the worry is over-mailing rather than timing, Einstein Engagement Frequency, which classifies contacts as saturated, on target or undersaturated, is the better tool, and the two are often used together.[^s2][^s4]

## Connections

STO is a feature of `kt:marketing-cloud-engagement` and is consumed by `kt:journey-builder`, where it appears as a canvas activity.[^s1] It is a sibling of `kt:einstein-engagement-frequency`: one optimizes when to send and the other how often, and both share an activation flow and dashboards.[^s2][^s3] It sits alongside `kt:einstein-engagement-scoring` among the Einstein features of Marketing Cloud Engagement, which also learn from subscriber engagement data.[^s4]

## Sources

[^s1]: Trailhead, "Send Messages at the Right Time". https://trailhead.salesforce.com/content/learn/modules/einstein-send-time-and-frequency-optimization/send-messages-at-the-right-time-1 (accessed 2026-12-14)
[^s2]: Trailhead, "Analyze Send Time and Frequency". https://trailhead.salesforce.com/content/learn/modules/einstein-send-time-and-frequency-optimization/analyze-send-time-and-frequency (accessed 2026-12-14)
[^s3]: Trailhead, "Activate Einstein Features in Marketing Cloud Engagement". https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-einstein-activation-quick-look/activate-einstein-features-in-marketing-cloud (accessed 2026-12-14)
[^s4]: University of Colorado, "Overview of Einstein in Marketing Cloud". https://cu.edu/crm/integrated-online-services/posts/overview-einstein-marketing-cloud (accessed 2026-12-14)
