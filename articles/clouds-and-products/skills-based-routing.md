---
id: kt:skills-based-routing
type: Feature
title: Skills-Based Routing
aliases: [Omni-Channel skills-based routing, SBR, skill-based routing, Skills-Based Routing Rules]
domain: clouds-and-products
summary: >-
  An Omni-Channel routing model that sends a work item only to an available service rep who holds every skill the
  item requires, with skills stored on service resources and attached to work by routing configurations, mapping
  rules or Omni-Channel flows.
release: "Winter '27"
status: current
broader: [kt:omni-channel]
related: [kt:omni-channel-flow, kt:queues, kt:field-service, kt:presence-configuration]
relations:
  - {predicate: partOf, object: kt:service-cloud}
  - {predicate: alternativeTo, object: kt:queues}
  - {predicate: configuredVia, object: kt:omni-channel-flow}
  - {predicate: dependsOn, object: kt:omni-channel}
sources:
  - id: s1
    title: "Understand Skills-Based Routing"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omni-channel-lex/understand-sbr
    type: official-learning
    accessed: 2026-12-07
  - id: s2
    title: "Improve Work Distribution with Enhanced Omni-Channel"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enhanced-omni-channel/improve-work-distribution-with-enhanced-omni-channel
    type: official-learning
    accessed: 2026-12-07
  - id: s3
    title: "PendingServiceRouting | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_pendingservicerouting.htm
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# Skills-Based Routing

Skills-based routing is one of the two routing models in Omni-Channel. Instead of pushing work to whoever belongs to a queue, Omni-Channel looks at the skills a work item needs and sends it to an available rep who has those skills. Both work items and reps can carry several skills, and the decision also weighs the item's priority and the routing model in use (Least Active or Most Available).[^s1] Queue-based and skills-based routing are separate models: a given work item is routed by one or the other, never both at once.[^s2]

## How it works

Skills are records created in Setup (for example a language such as Spanish or a product line). Reps hold skills through **service resources**: each rep needs an active service resource of type Agent linked to their user, and skills are added in its Service Resource Skills related list. Each assignment can carry an optional skill level from 1 (novice) to 10 (expert) and a start date, plus an optional end date that is useful when a skill needs periodic recertification.[^s1] Because the service resource layout comes from Field Service, the Trailhead setup walk-through starts by enabling Field Service settings.[^s1]

Work items get their required skills in three ways. A **routing configuration** can list static skills when "Use with Skills-Based Routing Rules" is selected. **Skills-based routing rules** map field values on a record to skills, with one skill mapping set per object; the supported objects include cases, chat transcripts, contact requests, leads, messaging sessions, orders, social posts and custom objects. An **Omni-Channel flow** can add skills at run time and is the most common approach in Enhanced Omni-Channel.[^s1][^s2] A rep only receives the work if they hold every required skill named in the routing configuration, whatever their level.[^s1]

Behind the scenes each routing request is a `PendingServiceRouting` record. Its `RoutingType` field records whether the item is queue-based or skills-based, and its `RoutingPriority` field orders work items only under skills-based routing; queue-based work takes its priority from the routing configuration instead.[^s3] The object is available from API version 40.0 and also carries the routing model, capacity weight or percentage, push timeout and an optional preferred user.[^s3]

## Additional skills and timeouts

Required skills that are too narrow can strand work, because no rep ever qualifies, so Salesforce advises keeping the number of skill requirements per item small.[^s2] Skills can instead be marked as additional. The `DropAdditionalSkillsTimeout` field sets how long Omni-Channel waits before dropping those additional skills and routing the item to the best-matched rep, even if that rep lacks some of them.[^s3] If a custom requested time is set on the request, the timeout counts from it, and if that time plus the timeout has already passed, the additional skills are dropped as soon as the request is created.[^s3] Enhanced Omni-Channel exposes the same idea as a Drop Additional Skills Timeout setting on the routing configuration.[^s2]

## Limits and gotchas

- A rep without an active service resource cannot receive skills-based work, so provisioning service resources is part of user onboarding.[^s1]
- When a specific rep is required (`IsPreferredUserRequired`), don't set a push timeout; for inbound voice the push timeout must be between 0 and 20 seconds.[^s3]
- Voice calls must consume a rep's entire capacity, so set capacity percentage to 100 for them.[^s3]
- Under Unified Routing, skills-based routing spans voice and digital channels, so a single skill model covers phone and messaging work.[^s2]

## When to use it (and when not)

Choose skills-based routing when the right rep depends on attributes of the work, such as language, product or region, and when keeping a separate queue for every combination would explode the queue count. Stay with queue-based routing when teams map cleanly to channels or product lines and every queue member can handle every item.[^s1][^s2] When the logic needs lookups, branching or fallbacks, put it in an Omni-Channel flow rather than static mapping rules.[^s2]

## Connections

Skills-based routing is a routing model of `kt:omni-channel` and is **part of** `kt:service-cloud`.[^s1] It is an **alternative to** queue-based routing built on `kt:queues`, since an item uses one model or the other.[^s2] Its skill requirements are often **configured via** `kt:omni-channel-flow`, and rep capacity still comes from the rep's `kt:presence-configuration`.[^s2][^s3] It is related to `kt:field-service` because skills live on Field Service service resources.[^s1]

## Sources

[^s1]: Trailhead, "Understand Skills-Based Routing". https://trailhead.salesforce.com/content/learn/modules/omni-channel-lex/understand-sbr (accessed 2026-12-07)
[^s2]: Trailhead, "Improve Work Distribution with Enhanced Omni-Channel". https://trailhead.salesforce.com/content/learn/modules/enhanced-omni-channel/improve-work-distribution-with-enhanced-omni-channel (accessed 2026-12-07)
[^s3]: Salesforce Developers, "PendingServiceRouting | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_pendingservicerouting.htm (accessed 2026-12-07)
