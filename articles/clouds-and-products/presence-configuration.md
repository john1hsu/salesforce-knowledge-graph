---
id: kt:presence-configuration
type: Feature
title: Presence Configuration
aliases: [Presence Configurations, Omni-Channel presence configuration, PresenceUserConfig, Default Presence Configuration]
domain: clouds-and-products
summary: >-
  The Omni-Channel setup record that sets a group of service reps' work capacity and how they handle pushed work
  (auto-accept or decline, decline reasons, status changes on decline or time-out, wrap-up time), assigned to users
  or profiles and stored as the PresenceUserConfig metadata type.
release: "Winter '27"
status: current
broader: [kt:omni-channel]
related: [kt:skills-based-routing, kt:queues, kt:salesforce-voice, kt:messaging-for-in-app-and-web, kt:service-presence-statuses]
relations:
  - {predicate: partOf, object: kt:service-cloud}
  - {predicate: dependsOn, object: kt:service-presence-statuses}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: integratesWith, object: kt:amazon-connect}
sources:
  - id: s1
    title: "Create Presence Configurations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=service.service_presence_create_presence_configurations.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Set Up Service Rep Statuses and Capacity"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.service_set_up_agent_status_and_capacity.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "PresenceUserConfig | Metadata API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_presenceuserconfig.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s4
    title: "PresenceUserConfig | Tooling API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-presenceuserconfig.html
    type: official-docs
    accessed: 2026-12-08
  - id: s5
    title: "Start Routing with Omni-Channel"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omni-channel-lex/start-routing-omnichannel
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# Presence Configuration

A presence configuration is the Omni-Channel setting that decides how much work a group of service reps can hold and how they deal with the work Omni-Channel pushes to them. Presence *statuses* say whether a rep is online and which channels they can take. A presence *configuration* sets the rep's capacity and behaviour: how requests arrive, whether reps can decline and with which reasons, and which status they land in after a missed or declined item.[^s2] An org can keep several configurations so different teams or experience levels get different options.[^s2][^s5]

## How it works

Admins create configurations in Setup under Presence Configurations. Each has a name (from which a developer name is derived) and these core settings:[^s1]

- **Capacity**: the most work a rep can hold at once. Each item uses capacity according to its size in the routing configuration.[^s1][^s3]
- **Interruptible capacity**: a separate budget for interruptible work. Left blank, it equals the primary capacity, and the field appears only when the Interruptible Capacity feature is on.[^s1][^s3]
- **Auto-accept or decline**: work can open automatically, or reps can be allowed to decline it. The two options exclude each other.[^s1][^s3]
- **Decline reasons and status on decline**: when declining is on, reps can be asked to choose a reason, and their status can change automatically after a decline.[^s1][^s3]
- **Status on push time-out**: the status a rep moves to when a pushed item times out unanswered.[^s1][^s3]
- **Wrap-up time**: an optional after-conversation work timer of 30 to 3,600 seconds, which reps can be allowed to extend (15 to 3,600 seconds per extension, 1 to 10 extensions).[^s1]
- **Sounds and agent settings**: request and disconnect sounds (custom audio from static resources, up to 30 seconds), an agent alias for Enhanced Messaging transcripts, and limits on transfer destinations.[^s1]

Configurations are then assigned to users, to profiles, or both. A user-level assignment wins over a profile-level one.[^s1] Enabling Omni-Channel creates a **Default Presence Configuration** that covers all service reps, and moving reps to a custom configuration takes them out of the default.[^s1][^s5]

Salesforce's setup order is: create presence statuses, grant access to them through profiles or permission sets, add decline reasons, create presence configurations, then set reps' capacities.[^s2]

## As metadata

The configuration is the `PresenceUserConfig` type in the Metadata API, with the `.presenceUserConfig` suffix in the `presenceUserConfigs` folder. It is available only when Omni-Channel is enabled.[^s3] Its fields mirror the Setup page: `capacity` (required), `interruptibleCapacity`, `enableAutoAccept`, `enableDecline`, `enableDeclineReason`, `declineReasons`, `presenceStatusOnDecline`, `presenceStatusOnPushTimeout` and an `assignments` block listing profiles and usernames.[^s3] API version 65.0 added the after-conversation work fields; the Metadata API documents 10 to 3,600 seconds for both timers and 1 to 10 extensions.[^s3] The Tooling API exposes the same record, with the status-on-decline and status-on-time-out fields as references to presence statuses.[^s4]

## Limits and gotchas

- A user belongs to only one presence configuration. Adding them to another silently removes them from the first, so audit assignments after changes.[^s1]
- Because user assignments override profile ones, a stray user-level assignment can quietly exempt one rep from a team's settings.[^s1]
- Declining is a poor fit where work must reach one specific required rep, so Salesforce advises against it there.[^s1]
- For voice, both auto status changes default to offline; Salesforce recommends a Busy or Offline status so Omni-Channel stays in sync with Amazon Connect.[^s1]
- Service-channel sound settings override the configuration's sound settings.[^s1]
- The Help wrap-up ranges (30 or 15 seconds minimum) are tighter than the 10-second minimum in the Metadata API field reference. Test deployed values against the Setup UI.[^s1][^s3]

## When to use it (and when not)

Create a separate configuration whenever a group of reps needs different capacity or accept and decline rules, such as new hires with lower capacity or a voice team that must not decline calls.[^s2][^s5] If reps only differ in which channels they work, change presence statuses and status access instead, since statuses carry the channels.[^s2] Keep configurations in source control as `PresenceUserConfig` metadata so capacity changes go through the same release process as routing configurations.[^s3]

## Connections

A presence configuration is **part of** `kt:service-cloud` and sits under `kt:omni-channel`, which reads its capacity when routing.[^s1] It **depends on** `kt:service-presence-statuses`, because the on-decline and on-time-out settings point to status records.[^s3][^s4] It is **configured via** `kt:metadata-api` as the `PresenceUserConfig` type.[^s3] It **integrates with** `kt:amazon-connect` through the voice status guidance, and relates to `kt:salesforce-voice` and `kt:messaging-for-in-app-and-web`, whose agent alias and transfer settings live here.[^s1] It is related to `kt:queues` and `kt:skills-based-routing`, which choose eligible reps, while this configuration limits how much each rep takes.[^s1][^s5]

## Sources

[^s1]: Salesforce Help, "Create Presence Configurations". https://help.salesforce.com/s/articleView?id=service.service_presence_create_presence_configurations.htm&language=en_US&type=5 (accessed 2026-12-08)
[^s2]: Salesforce Help, "Set Up Service Rep Statuses and Capacity". https://help.salesforce.com/s/articleView?id=sf.service_set_up_agent_status_and_capacity.htm&language=en_US&type=5 (accessed 2026-12-08)
[^s3]: Salesforce Developers, "PresenceUserConfig | Metadata API Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_presenceuserconfig.htm (accessed 2026-12-08)
[^s4]: Salesforce Developers, "PresenceUserConfig | Tooling API Developer Guide". https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-presenceuserconfig.html (accessed 2026-12-08)
[^s5]: Trailhead, "Start Routing with Omni-Channel". https://trailhead.salesforce.com/content/learn/modules/omni-channel-lex/start-routing-omnichannel (accessed 2026-12-08)
