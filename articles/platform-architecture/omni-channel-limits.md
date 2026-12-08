---
id: kt:omni-channel-limits
type: Limit
title: Omni-Channel Limits
aliases: [Omni-Channel allocations, maximum pending routing requests, maximum queued work items per hour, Omni-Channel limit exceeded]
domain: platform-architecture
summary: >-
  The org-wide caps on Omni-Channel routing throughput: a ceiling on records pending routing (200,000 for standard and
  300,000 for Enhanced Omni-Channel) and a ceiling of 45,000 records queued per hour across all Omni-Channel-enabled queues.
release: "Winter '27"
status: current
broader: [kt:governor-limits, kt:omni-channel]
related: [kt:queues, kt:presence-configuration, kt:skills-based-routing, kt:email-to-case, kt:omni-channel-flow]
relations:
  - {predicate: dependsOn, object: kt:multitenancy}
  - {predicate: contrastsWith, object: kt:object-limits-and-allocations}
  - {predicate: queriedWith, object: kt:soql}
sources:
  - id: s1
    title: "Salesforce Unlimited Edition Allocations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.overview_limits_unlimited.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Salesforce Pro Suite Edition Allocations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.overview_limits_pro_suite.htm&type=5
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Omni-Channel Limit Exceeded Errors and Troubleshooting in Agentforce Service (formerly Service Cloud)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000383291&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-08
  - id: s4
    title: "Understand Queue-Based Routing"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omni-channel-lex/understand-qbr
    type: official-learning
    accessed: 2026-12-08
  - id: s5
    title: "Optimize Workflows with Enhanced Omni-Channel Routing"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enhanced-omni-channel/improve-work-distribution-with-enhanced-omni-channel
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# Omni-Channel Limits

Omni-Channel limits are the org-wide allocations that cap how much work Salesforce's routing engine will hold and accept. They are not per-rep capacity settings: they apply to the whole org, across every Omni-Channel-enabled queue, and when one is hit, new work stops entering routing until the backlog drains.[^s1][^s3] Salesforce publishes them in the edition allocation tables of Salesforce Help, and the figures are the same in the Unlimited and Pro Suite edition pages checked for Winter '27.[^s1][^s2]

## The two allocations

- **Maximum pending routing requests**: 200,000 for standard Omni-Channel and 300,000 for Enhanced Omni-Channel.[^s1][^s2]
- **Maximum queued work items**: 45,000 records per hour, counted across all Omni-Channel-enabled queues in the org.[^s1][^s2]

A record is *pending routing* when it has been placed in an Omni-Channel queue but no rep is available to take it, so the pending count is effectively the routing backlog.[^s1][^s3] The hourly queued-items cap is a rate: when a record is assigned to a queue, Salesforce looks at how many records were queued over the preceding hour, and if the allocation is already used up, the record is not assigned to the queue.[^s1][^s2]

The allocation tables also carry a performance note rather than a hard cap: Omni-Channel Supervisor can slow down once queues pass 10,000 pending routing requests, well below the hard ceilings.[^s1][^s2]

## How it shows up

Breaching a limit surfaces as errors on the inbound channel rather than as a routing message. Salesforce's troubleshooting article lists a generic `LIMIT_EXCEEDED` error for Email-to-Case and social conversations, and a "maximum limit for this feature" error when Omni-enabled records such as cases are saved.[^s3] Admins can see current consumption against both allocations from the Omni-Channel limits view in Setup.[^s3]

To find what is clogging the backlog, the same article suggests counting records still owned by queues that have a routing configuration, using a SOQL query that filters `OwnerId` to groups whose `QueueRoutingConfigId` is not null.[^s3] Removing the routing configuration from a queue that should not be routed is the other documented remedy.[^s3]

## Why the backlog grows

Pending work accumulates whenever demand outruns available capacity. Omni-Channel only pushes work to reps whose presence status is available for the relevant service channel, and it never assigns a rep more work than their total capacity allows; each work item consumes a set number of capacity units.[^s4] Enhanced Omni-Channel adds percentage-based capacity, so a call might take all of a rep's capacity while a case takes a quarter of it, plus separate primary and interruptible capacity.[^s5] When too few reps are online, capacity is set too low, or records land in queues nobody staffs, the pending count rises toward the cap.[^s3][^s4]

## Gotchas

- The caps are org-wide, so one noisy channel, such as a misbehaving Email-to-Case loop, can starve every other queue.[^s1][^s3]
- Bulk-loading or mass-reassigning records into routed queues counts against the 45,000-per-hour rate, so stage large migrations outside routed queues.[^s1][^s2]
- Monitoring becomes unreliable before the hard limit: Supervisor degradation is documented past 10,000 pending requests.[^s1]
- The higher 300,000 pending ceiling applies only to Enhanced Omni-Channel, so moving off standard Omni-Channel raises headroom.[^s1][^s2]

## Connections

Omni-Channel Limits are a member of the wider family of `kt:governor-limits`, the platform's guard rails, and are **broader-linked** to `kt:omni-channel`, the routing engine they cap.[^s1] Like other allocations they exist because of `kt:multitenancy`: routing runs on shared infrastructure, so each org's throughput is bounded.[^s1] They **contrast with** `kt:object-limits-and-allocations`, which caps metadata such as fields and objects rather than routing volume.[^s1] The backlog is diagnosed **with** `kt:soql`, and it fills through `kt:queues`, `kt:email-to-case` and `kt:omni-channel-flow`; how fast it drains depends on the capacity set in `kt:presence-configuration` and on `kt:skills-based-routing` matching.[^s3][^s4][^s5]

## Sources
[^s1]: Salesforce Help, "Salesforce Unlimited Edition Allocations". https://help.salesforce.com/s/articleView?id=xcloud.overview_limits_unlimited.htm&language=en_US&type=5 (accessed 2026-12-08)
[^s2]: Salesforce Help, "Salesforce Pro Suite Edition Allocations". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.overview_limits_pro_suite.htm&type=5 (accessed 2026-12-08)
[^s3]: Salesforce Help, "Omni-Channel Limit Exceeded Errors and Troubleshooting in Agentforce Service (formerly Service Cloud)". https://help.salesforce.com/s/articleView?id=000383291&language=en_US&type=1 (accessed 2026-12-08)
[^s4]: Trailhead, "Understand Queue-Based Routing". https://trailhead.salesforce.com/content/learn/modules/omni-channel-lex/understand-qbr (accessed 2026-12-08)
[^s5]: Trailhead, "Optimize Workflows with Enhanced Omni-Channel Routing". https://trailhead.salesforce.com/content/learn/modules/enhanced-omni-channel/improve-work-distribution-with-enhanced-omni-channel (accessed 2026-12-08)
