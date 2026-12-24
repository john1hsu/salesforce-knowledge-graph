---
id: kt:api-usage-notifications
type: Feature
title: API Usage Notifications
aliases: [API usage notification, API usage alert, API rate limit notification]
domain: integration
summary: >-
  A Setup feature that emails a chosen Salesforce user when the org's API requests exceed a set percentage of the
  daily API request allocation within a chosen interval of hours, giving admins early warning before integrations
  hit the limit.
release: "Winter '27"
status: current
broader: [kt:integration-monitoring-and-alerting]
related: [kt:api-request-limits, kt:api-throttling-and-rate-limiting, kt:system-overview-page, kt:orglimits-class]
relations:
  - {predicate: contrastsWith, object: kt:rest-api-limits-resource}
  - {predicate: contrastsWith, object: kt:api-total-usage-event-type}
  - {predicate: mitigates, object: kt:api-request-limits}
sources:
  - id: s1
    title: "Create an API Usage Notification"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.monitor_rate_limit_edit.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "API Request Limits and Allocations (Salesforce Developer Limits and Allocations Quick Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "API Limits and Monitoring Your API Usage"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage
    type: official-blog
    accessed: 2026-12-24
  - id: s4
    title: "Learn About Daily Rate Limits (App Development Without Limits)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-rate
    type: official-learning
    accessed: 2026-12-24
created: 2026-12-24
---

# API Usage Notifications

API Usage Notifications are a Setup feature that sends email to a designated user once the org's API requests pass a chosen share of its allocation.[^s2] Trailhead describes them as emails sent when the org has used a defined percentage of its daily allocation, which makes them the simplest built-in alarm for runaway integrations.[^s4] Because the daily request allocation is shared by every client of the org, an alert gives the admin time to find the noisy caller before other integrations start failing.[^s2]

## How it works

An admin opens Setup, enters "API Usage Notifications" in Quick Find, and clicks New. Each notification has three settings: the recipient, a threshold and a notification interval.[^s1]

- **Notification Recipient**: the Salesforce user who gets the email.[^s1]
- **Threshold**: a percentage of the rate limit, between 0 and 100; passing it within the interval triggers the email.[^s1]
- **Notification Interval (Hours)**: the window over which requests are counted, such as 24 hours.[^s1]

Changing the interval on an existing notification only takes effect after the next notification under the old interval is sent.[^s1] The feature is available in Enterprise, Performance, Unlimited, Developer and Database.com editions, in both Lightning Experience and Salesforce Classic.[^s1] Viewing, creating, editing or deleting notifications requires the Modify All Data permission.[^s1]

## Designing a set of alerts

Several notifications can work together as a tiered warning system. The Salesforce Developers Blog gives three examples: a 50% threshold checked every 24 hours, an 80% threshold every four hours, and a 90% threshold every hour.[^s3] The shorter windows catch a sudden spike that a 24-hour view would only report after much of the allocation is gone.[^s3]

Pick the recipient with care. The email goes to one Salesforce user, so a shared integration-operations user or a monitored mailbox avoids alerts landing with someone who is on leave.[^s1]

## Limits and gotchas

- The alert only reports the total. It does not say which integration made the calls; the daily API Total Usage event log and Event Monitoring are the tools that attribute usage to users and connected apps.[^s3][^s4]
- An alert does not stop calls. The daily allocation is a soft limit with some overage for paid, active orgs, but a hard cap still applies, and trial, Developer Edition and sandbox orgs get no overage.[^s2]
- The allocation is 100,000 calls plus per-license amounts for Enterprise and similar editions, and 15,000 for Developer Edition, so the same percentage means very different call counts in each org.[^s2]
- Salesforce advises against planning normal volumes around the overage; treat an alert as a signal to fix the integration, not as routine.[^s3]

## When to use it (and when not)

Use API Usage Notifications as a baseline in every production org with integrations, since they need no code. For automated responses, such as pausing a batch job, read the REST `/limits` resource or the `Sforce-Limit-Info` header instead, because those return numbers a program can act on.[^s2][^s3] For a quick manual check, the System Overview and Company Information pages in Setup show recent usage.[^s3][^s4]

## Connections

API Usage Notifications are one tool within **integration monitoring and alerting**, and they help **mitigate** the risk of hitting **API request limits** by warning before the cap is reached.[^s2] They complement **API throttling and rate limiting** in client design, which keeps call volume down in the first place.[^s3] They **contrast with** the **REST limits resource**, which gives programmatic readings of `DailyApiRequests`, and with the **API Total Usage event type**, which identifies who made the calls.[^s3] The **OrgLimits** Apex class is a related in-code way to read the same allocations. The **System Overview page** shows the same usage on demand rather than by email.[^s3]

## Sources

[^s1]: Salesforce Help, "Create an API Usage Notification". https://help.salesforce.com/s/articleView?id=sf.monitor_rate_limit_edit.htm&language=en_US&type=5 (accessed 2026-12-24)
[^s2]: Salesforce Developers, "API Request Limits and Allocations". https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html (accessed 2026-12-24)
[^s3]: Salesforce Developers Blog, "API Limits and Monitoring Your API Usage". https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage (accessed 2026-12-24)
[^s4]: Trailhead, "Learn About Daily Rate Limits". https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-rate (accessed 2026-12-24)
