---
id: kt:omni-channel-flow
type: Feature
title: Omni-Channel Flow
aliases: [Omni-Channel flows, Omni-Channel routing flow, Omni-Flow, Omni flow, routing flow, Advanced Routing with Omni-Channel Flows]
domain: automation
summary: >-
  A Flow Builder flow type that brings Omni-Channel routing into Flow: it receives a work item's recordId, can
  look up data and branch, and ends in a Route Work action that sends the work to a queue, a skill set, a
  service rep, a bot or an Agentforce agent, with a fallback queue if routing fails.
release: "Winter '27"
status: current
broader: [kt:omni-channel, kt:flow-builder]
related: [kt:queues, kt:skills-based-routing, kt:subflows, kt:messaging-for-in-app-and-web, kt:email-to-case, kt:salesforce-voice]
relations:
  - {predicate: dependsOn, object: kt:omni-channel}
  - {predicate: consumedBy, object: kt:record-triggered-flow}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: integratesWith, object: kt:einstein-bots}
  - {predicate: partOf, object: kt:service-cloud}
sources:
  - id: s1
    title: "Advanced Routing with Omni-Channel Flows"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=service.omnichannel_flows.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "How Does an Omni-Channel Flow Work?"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=service.how_does_an_omni_channel_flow_work.htm&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "Step 5: Configure Omni-Channel Flow with RouteWork Action (Bring Your Own Bot for Messaging)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/messaging-byob/guide/configure-flow-routework.html
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "Manage Inbound Call Routing (Optimize Call Routing with Omni-Channel Flows for Voice)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/ai-integration-for-agentforce-contact-center/manage-inbound-call-routing
    type: official-learning
    accessed: 2026-12-06
  - id: s5
    title: "Improve Work Distribution with Enhanced Omni-Channel"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enhanced-omni-channel/improve-work-distribution-with-enhanced-omni-channel
    type: official-learning
    accessed: 2026-12-06
created: 2026-12-06
---

# Omni-Channel Flow

An **Omni-Channel flow** is a dedicated flow type in Flow Builder that moves Omni-Channel routing logic into Flow. Salesforce positions it as a single place to set up routing for voice calls, chats, messaging sessions, cases, leads and custom objects, instead of configuring each channel's routing separately.[^s1] The flow decides *where* a work item goes; Omni-Channel then delivers it according to the capacity and presence rules of the target.[^s2][^s5]

## How it works

An Omni-Channel flow starts when a customer opens a real-time conversation (chat, voice or messaging) on a channel the flow is assigned to. It can run ordinary Flow logic first and finishes with one or more **Route Work** actions that send the work item to a queue, a skill set, a service rep or a bot.[^s2] Salesforce's own example looks up the customer's Contact with Get Records, uses a Decision on the contact's language, and routes English speakers to one queue and French speakers to another.[^s2]

Building one follows a fixed pattern. In Flow Builder you pick the **Omni-Channel Flow** type, which only appears when the org has Omni-Channel enabled and configured.[^s3] The flow needs a Text variable with the API name `recordId`, marked available for input, which receives the ID of the work record (for example the voice call or messaging session).[^s3][^s4] The Route Work element then takes that record ID variable, a service channel, a **Route To** target and a fallback queue.[^s3][^s4]

Route Work targets seen in Salesforce's walkthroughs include:

- **Queue, skills or service rep**, routed through the service channel's routing details.[^s2]
- **Agentforce Service Agent**, used in the voice walkthrough with the Phone service channel and a single work record.[^s4]
- **External Conversation Bot**, used when a third-party bot is connected through Bring Your Own Bot; only active bots appear in the picker.[^s3]

The **fallback queue** is a safety net: if the chosen target cannot take the work, the item goes there instead.[^s3][^s4] For voice, Trailhead says to set a fallback queue both in the Route Work element and in the channel's Omni-Channel Routing section.[^s4]

## Invoking the flow

How the flow is triggered depends on the work type:

- **Real-time channels**: assign the flow to the channel itself, such as a chat button, a messaging channel or a phone channel's Flow Definition setting.[^s1][^s4]
- **Email-to-Case**: Salesforce provides a separate setup to assign an Omni-Channel flow to Email-to-Case routing.[^s1]
- **Cases, leads and custom objects**: these are not real-time, so you call the Omni-Channel flow as a subflow from a parent flow, such as a record-triggered flow on case creation or a screen flow.[^s1]

Salesforce also ships templates. For example, "Basic Routing with Case Creation" identifies the caller, routes to a queue, creates a case and pops it on accept; you can change its defaults, such as the target queue.[^s1]

## Skills and routing models

Omni-Channel flows are the most common place to attach skills, because the flow can build the required skill list dynamically from record data.[^s5] Trailhead warns that a work item uses either queue-based or skills-based routing, never both, and that too many required skills can leave no qualified rep.[^s5] Queue-based work still follows the queue's routing configuration, including routing model, capacity, priority and push timeout.[^s5]

## When to use it

Use an Omni-Channel flow when routing depends on data or branching, for example language, customer tier or case attributes. It also lets one design cover voice, digital channels and records, and can hand conversations to AI agents with a human fallback.[^s1][^s2][^s4] For a simple "everything goes to one queue" setup, plain queue-based routing on the channel or object may be enough.[^s5]

## Connections

Omni-Channel flow is a flow type in **Flow Builder** and the flow-based routing layer of **Omni-Channel**, which it depends on for presence, capacity and delivery.[^s1][^s2] It routes to **queues** or to **skills-based routing** requirements.[^s2][^s5] For records such as cases, it is **consumed by** a parent **record-triggered flow** or screen flow as a **subflow**.[^s1] It is the routing step for **Messaging for In-App and Web**, **Email-to-Case** and **voice** channels.[^s1][^s4] It integrates with **Agentforce** service agents and external bots as routing targets.[^s3][^s4] It is part of **Service Cloud**.[^s1]

## Sources

[^s1]: Salesforce Help, "Advanced Routing with Omni-Channel Flows". https://help.salesforce.com/s/articleView?id=service.omnichannel_flows.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-06)
[^s2]: Salesforce Help, "How Does an Omni-Channel Flow Work?". https://help.salesforce.com/s/articleView?language=en_US&id=service.how_does_an_omni_channel_flow_work.htm&type=5 (accessed 2026-12-06)
[^s3]: Salesforce Developers, "Step 5: Configure Omni-Channel Flow with RouteWork Action". https://developer.salesforce.com/docs/service/messaging-byob/guide/configure-flow-routework.html (accessed 2026-12-06)
[^s4]: Trailhead, "Manage Inbound Call Routing". https://trailhead.salesforce.com/content/learn/modules/ai-integration-for-agentforce-contact-center/manage-inbound-call-routing (accessed 2026-12-06)
[^s5]: Trailhead, "Improve Work Distribution with Enhanced Omni-Channel". https://trailhead.salesforce.com/content/learn/modules/enhanced-omni-channel/improve-work-distribution-with-enhanced-omni-channel (accessed 2026-12-06)
