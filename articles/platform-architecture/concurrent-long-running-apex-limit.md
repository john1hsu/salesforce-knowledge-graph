---
id: kt:concurrent-long-running-apex-limit
type: Limit
title: Concurrent Long-Running Apex Limit
aliases: [concurrent long-running Apex request limit, concurrent Apex request limit, long-running Apex transaction limit, ConcurrentLongRunningApexLimit, concurrent requests limit exceeded]
domain: platform-architecture
summary: >-
  The org-wide cap on how many synchronous Apex transactions may run longer than 5 seconds at the same time; it
  scales with user licenses (minimum 10, maximum 50), and once it is reached new Apex invocations are denied.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:asynchronous-apex, kt:apex-continuations, kt:apex-callouts, kt:multitenancy, kt:data-skew]
relations:
  - {predicate: contrastsWith, object: kt:api-request-limits}
  - {predicate: queriedWith, object: kt:event-monitoring}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-gov-limits.html
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Concurrent Long-Running Apex Limit Event Type (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_eventlogfile_concurrentlongrunningapexlimit.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Apex Transactions and Governor Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_limits_intro.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "Designing Force.com Applications That Avoid Hitting Concurrent Request Limits"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2013/05/force-com-concurrent-request-limits
    type: official-blog
    accessed: 2026-11-29
  - id: s5
    title: "Avoiding Apex Speeding Tickets (Concurrent Request Limits via Synchronous Callouts)"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2015/11/avoiding-the-concurrent-request-limit-via-synchronous-callout-optimization
    type: official-blog
    accessed: 2026-11-29
  - id: s6
    title: "Avoid Concurrency (Trailhead module: App Development Without Limits)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-concurrency
    type: official-learning
    accessed: 2026-11-29
created: 2026-11-29
---

# Concurrent Long-Running Apex Limit

The concurrent long-running Apex limit is a per-org governor that caps how many **synchronous** Apex transactions may be running at the same moment once each has lasted longer than 5 seconds.[^s1] Unlike most Apex governor limits, which reset with every transaction, this one is shared by every user and integration in the org, so one slow page or web service can block unrelated work.[^s3][^s4] When the cap is reached, new transactions are denied until the count drops, and users see an error along the lines of "Unable to process request: Concurrent requests limit exceeded".[^s1][^s5]

## How it works

The current Apex Developer Guide scales the limit with the org's licenses: one concurrent long-running transaction per 100 applicable licenses, with a floor of 10 and a ceiling of 50.[^s1] Worked examples from the guide: an org with 1,000 or fewer licenses gets 10, one with 4,000 gets 40, and one with 5,000 or more gets 50.[^s1] The licenses that count are full Salesforce and Salesforce Platform licenses, App Subscription licenses, Chatter Only users, Identity users and Company Communities users.[^s1] Older engineering posts describe a flat 10 per org; treat those as the historical baseline, now the minimum.[^s4][^s5]

Only time spent with an Apex context counts. HTTP callout processing time is excluded when the platform measures the 5-second threshold, and asynchronous requests don't count at all.[^s1][^s2] The 2013 engineering post lists the kinds of work that typically add to the count: Apex classes and triggers, SOQL run from Apex, Apex web services, and Visualforce interactions such as action pollers, JavaScript remoting and action functions. It says Bulk API, batch Apex, future methods, scheduled jobs and plain SOQL API calls stay outside it.[^s4]

## Limits and gotchas

- **Not the API concurrency limit.** Inbound API calls lasting 20 seconds or more have their own separate cap, which Trailhead gives as 25 at a time per org; Salesforce explicitly distinguishes the two.[^s4][^s6]
- **No early warning email.** Apex limit warning emails check only per-request limits, not per-org limits such as this one.[^s3]
- **Collateral damage.** Once the org is saturated, even short Visualforce, SOAP and REST requests fail, not just the slow ones.[^s5]
- **Hidden causes.** Slow synchronous work usually comes from unselective queries, heavy trigger and automation stacks on one object, or lock contention from data skew.[^s4][^s6]

## Monitoring

Event Monitoring records denials in the `ConcurrentLongRunningApexLimit` event type of EventLogFile (API version 45.0 and later).[^s2] Each row gives the request URI, the user, the number of long-running requests at the time (`NUMBER_REQUESTS`) and the org's cap (`REQUESTS_LIMIT`), so admins can find which pages or services pushed the org over.[^s2]

## When to design around it

The standard remedy is to take long work off the synchronous path: move it to Queueable, batch or future Apex, which don't count toward the limit.[^s2][^s4] Other recommendations from Salesforce engineering include tuning SOQL and DML, reducing the triggers and rules that fire on a busy object, and using streaming instead of client polling.[^s4][^s6] For Visualforce pages that wait on slow external systems, continuations were the classic fix, along with fail-fast timeouts and circuit breakers.[^s5] Because callout time no longer counts, continuations now mainly improve user experience rather than protect this limit.[^s1]

## Connections

This node is a specific member of `kt:governor-limits`, and it exists because of `kt:multitenancy`: shared application servers can't let one org tie up threads indefinitely.[^s1][^s4] It contrasts with `kt:api-request-limits`, whose concurrency rule uses a 20-second threshold for inbound API calls.[^s6] `kt:asynchronous-apex` is the main way to stay under the limit. `kt:apex-continuations` and `kt:apex-callouts` are relevant because the exclusion of callout time changed the guidance.[^s1][^s5] `kt:data-skew` is a common hidden cause of long transactions.[^s4] Denials are queried through `kt:event-monitoring` log files.[^s2]

## Sources
[^s1]: Salesforce Developers, "Execution Governors and Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-gov-limits.html (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Concurrent Long-Running Apex Limit Event Type". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_eventlogfile_concurrentlongrunningapexlimit.htm (accessed 2026-11-29)
[^s3]: Salesforce Developers, "Apex Transactions and Governor Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_limits_intro.htm (accessed 2026-11-29)
[^s4]: Salesforce Developers Blog, "Designing Force.com Applications That Avoid Hitting Concurrent Request Limits" (2013). https://developer.salesforce.com/blogs/engineering/2013/05/force-com-concurrent-request-limits (accessed 2026-11-29)
[^s5]: Salesforce Developers Blog, "Avoiding Apex Speeding Tickets (Concurrent Request Limits via Synchronous Callouts)" (2015). https://developer.salesforce.com/blogs/engineering/2015/11/avoiding-the-concurrent-request-limit-via-synchronous-callout-optimization (accessed 2026-11-29)
[^s6]: Trailhead, "Avoid Concurrency". https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-concurrency (accessed 2026-11-29)
