---
id: kt:agentforce-sales-coach
type: Feature
title: Agentforce Sales Coach
aliases: [Sales Coach, Agentforce for Sales Coaching, Sales Coach Agent, Agentforce Sales Coaching, Sales Cloud Coach]
domain: data-cloud-and-ai
summary: >-
  A prebuilt Agentforce for Sales agent that coaches sellers on a specific opportunity: it runs AI role-plays in which
  it plays the buyer, reviews pitch practice, and returns stage-specific feedback grounded in the deal's CRM data.
release: "Winter '27"
status: current
broader: [kt:agentforce, kt:sales-cloud]
related: [kt:agentforce-sdr, kt:einstein-conversation-insights, kt:agentforce-subagents, kt:lightning-app-builder, kt:permission-sets]
relations:
  - {predicate: partOf, object: kt:agentforce}
  - {predicate: configuredVia, object: kt:agentforce-studio}
  - {predicate: configuredVia, object: kt:prompt-builder}
  - {predicate: dependsOn, object: kt:data-cloud}
  - {predicate: dependsOn, object: kt:einstein-generative-ai-setup}
  - {predicate: dependsOn, object: kt:retrieval-augmented-generation-in-salesforce}
sources:
  - id: s1
    title: "Get to Know Agentforce Sales Coach (Agentforce Sales Coach Setup and Customization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/get-to-know-agentforce-sales-coach
    type: official-learning
    accessed: 2026-12-04
  - id: s2
    title: "Enable and Set Up Agentforce Sales Coach (Agentforce Sales Coach Setup and Customization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/enable-and-set-up-sales-coach
    type: official-learning
    accessed: 2026-12-04
  - id: s3
    title: "Customize Agentforce Sales Coach (Agentforce Sales Coach Setup and Customization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/customize-your-sales-coach-agent
    type: official-learning
    accessed: 2026-12-04
  - id: s4
    title: "Discover Agentforce for Sales (Agentforce for Sales: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/agentforce-sales-agents-quick-look/discover-agentforce-sales-agents
    type: official-learning
    accessed: 2026-12-04
  - id: s5
    title: "The Salesforce AI Sales Playbook: Better Conversations, Bigger Deals"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/?p=142491
    type: official-blog
    accessed: 2026-12-04
  - id: s6
    title: "AI Sales Coaching: A Complete Guide"
    publisher: Salesforce
    url: https://www.salesforce.com/sales/ai-sales-agent/ai-sales-coaching/?sa=cl
    type: news
    accessed: 2026-12-04
created: 2026-12-04
---

# Agentforce Sales Coach

**Agentforce Sales Coach** is the prebuilt coaching agent in Agentforce for Sales. Trailhead describes it as on-demand,
deal-specific feedback on a seller's messaging and customer communication, available without waiting for a human
coach.[^s1] Reps use it to practice a pitch before a meeting or to rehearse a negotiation, and the agent tailors its
feedback to the opportunity and its current stage.[^s4] Salesforce markets it as a way to prepare before a customer
conversation, with feedback on how a seller says things as well as what they say.[^s5]

## How it works

Sales Coach runs two kinds of session. In pitch practice the rep presents to the agent and gets feedback; in a
role-play the agent simulates the customer or buyer on the rep's actual deal, then gives opportunity-specific feedback
after each session.[^s1][^s4] It reads CRM data and uses retrieval-augmented generation, and it cross-checks what the
rep says against certain opportunity fields to test accuracy.[^s4] Salesforce's coaching overview adds that reps reach
these skills from the opportunity record, can repeat sessions as often as they like, and get feedback on tone,
clarity, empathy and objection handling.[^s6]

Out of the box the agent ships with three prebuilt subagents: Opportunity Coaching, Negotiation/Review Role-Play and
Proposal Quote Role-Play.[^s1] Opportunity Coaching covers five stages (Qualification, Needs Analysis, Discovery,
Proposal/Pricing and Negotiation/Review), and each stage has its own prompt template that holds the grounding data,
the evaluation criteria and the feedback format.[^s1] The customization unit also notes an OffTopic subagent that
cannot be disabled.[^s3]

## Setup

Sales Coach relies on four platform features: Agentforce, Einstein generative AI (which runs the prompt templates),
Agentforce Studio (for subagents and actions) and Data 360, which hosts files and supports RAG.[^s1] The Trailhead
setup unit walks through these steps:[^s2]

- Enable all supporting features from Agentforce Sales Coach Setup, confirm Data Cloud is on, then turn on Sales Coach.[^s2]
- Create an agent user with the Einstein Agent license and profile, and give it the Sales Coach Agent permission set.[^s2]
- Assign Manage Agentforce Sales Coach to admins and Use Agentforce Sales Coach to the sellers who need it.[^s2]
- Add the Agentforce Sales Coach component to the Opportunity record page in Lightning App Builder; it is the reps' main interface.[^s2]
- Create the agent from the Agentforce Sales Coach template in Agent Builder, optionally keeping conversation records with enhanced event logs.[^s2]

The unit warns that Agentforce is not available in a Trailhead Playground for these steps.[^s2]

## Customization and gotchas

There are two levers. Role-play behavior lives in subagent (topic) instructions: for example, an admin can add an
instruction so that the simulated buyer in the Negotiation stage raises a named competitor's lower price.[^s3] The
agent must be deactivated before it can be edited and reactivated afterwards, and instructions attach to the topic
rather than to individual actions.[^s3] Feedback is shaped in Prompt Builder: the admin deactivates a stage template
such as Get Negotiation/Review Stage Feedback, saves a new version and edits its criteria and output format.[^s3] The
sample template merges opportunity fields such as stage, amount, probability and next step with the session
transcript, and caps feedback at 400 words.[^s3] Both kinds of change can be tested before rollout, prompts through
Prompt Builder preview with a pasted transcript and instructions through the builder's conversation preview.[^s3]

Reviewing each template's criteria shows which CRM data the coach can access, so admins should check it before
rollout; because the coach cross-checks against opportunity fields, stale deal data weakens its feedback.[^s1][^s4]

## When to use it

Salesforce positions Sales Coach for managers with large teams or little time to coach.[^s4] Salesforce's sales playbook
frames it as coaching before the conversation and presents Conversation Intelligence as a separate capability.[^s5] For top-of-funnel lead nurturing, the companion agent is Agentforce SDR instead.[^s4]

## Connections

Sales Coach is part of `kt:agentforce` and sits within `kt:sales-cloud` as one of the Agentforce for Sales agents,
alongside `kt:agentforce-sdr`.[^s4] It depends on `kt:data-cloud`, `kt:einstein-generative-ai-setup` and
`kt:retrieval-augmented-generation-in-salesforce`, and it is configured through `kt:agentforce-studio` and its
`kt:agentforce-subagents` plus stage templates in `kt:prompt-builder`.[^s1][^s3] Access is granted with
`kt:permission-sets`, and the rep-facing component is placed with `kt:lightning-app-builder`.[^s2] It is related to
`kt:einstein-conversation-insights`, which Salesforce presents as a separate sales capability.[^s5]

## Sources

[^s1]: Trailhead, "Get to Know Agentforce Sales Coach". https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/get-to-know-agentforce-sales-coach (accessed 2026-12-04)
[^s2]: Trailhead, "Enable and Set Up Agentforce Sales Coach". https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/enable-and-set-up-sales-coach (accessed 2026-12-04)
[^s3]: Trailhead, "Customize Agentforce Sales Coach". https://trailhead.salesforce.com/content/learn/modules/agentforce-for-sales-coaching-setup-and-customization/customize-your-sales-coach-agent (accessed 2026-12-04)
[^s4]: Trailhead, "Discover Agentforce for Sales". https://trailhead.salesforce.com/content/learn/modules/agentforce-sales-agents-quick-look/discover-agentforce-sales-agents (accessed 2026-12-04)
[^s5]: Salesforce, "The Salesforce AI Sales Playbook: Better Conversations, Bigger Deals". https://www.salesforce.com/blog/?p=142491 (accessed 2026-12-04)
[^s6]: Salesforce, "AI Sales Coaching: A Complete Guide". https://www.salesforce.com/sales/ai-sales-agent/ai-sales-coaching/?sa=cl (accessed 2026-12-04)
