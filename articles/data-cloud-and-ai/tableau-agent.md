---
id: kt:tableau-agent
type: Feature
title: Tableau Agent
aliases: [Einstein Copilot for Tableau, Tableau Agent in Pulse, Tableau Agent in Prep, Tableau AI assistant]
domain: data-cloud-and-ai
summary: >-
  Tableau's generative AI assistant (formerly Einstein Copilot for Tableau) that builds vizzes, writes and explains
  calculations, drafts Prep flow steps and answers Pulse questions in natural language; on Tableau Cloud it needs
  Tableau+ or Tableau Cloud+ and a connected Salesforce org, and its prompts run through the Einstein Trust Layer.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-pulse, kt:tableau-next, kt:tableau-semantics, kt:crm-analytics, kt:agentforce]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
  - {predicate: dependsOn, object: kt:data-cloud}
  - {predicate: consumedBy, object: kt:tableau-prep}
  - {predicate: configuredVia, object: kt:external-client-apps}
sources:
  - id: s1
    title: "Explore Your Data with Tableau Agent"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/web_author_einstein.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "Tableau Agent FAQ"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-gb/web_author_einstein_faq.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Turn On AI in Your Tableau Cloud Site"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/setup_tabAI_site_setting.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "AI in Tableau and Trust"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/tableau/en-us/tableau_gai_einstein_trust.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "Build Tableau Prep flows with Tableau Agent"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/prep/en-us/prep_einstein.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s6
    title: "Get to Know Tableau Agent (Tableau Agent: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-for-tableau-quick-look/get-to-know-einstein-copilot-for-tableau
    type: official-learning
    accessed: 2026-12-21
created: 2026-12-21
---

# Tableau Agent

Tableau Agent is the conversational AI assistant built into Tableau. Users describe what they want in plain language and the agent suggests questions to ask of a data source, builds visualizations, and writes, explains or edits calculations.[^s1][^s6] It began life as Einstein Copilot for Tableau; Trailhead notes the rename to Tableau Agent and the matching UI changes in Prep, Catalog and web authoring from October 2024.[^s6] The Pulse question-answering layer formerly called Enhanced Q&A (Discover) is now called Tableau Agent in Pulse, with the same functions.[^s3]

## Where it runs

- **Web authoring:** a conversation pane in worksheets on Tableau Cloud, also usable in Tableau Desktop 2025.1+ signed in to an AI-enabled site, and on Tableau Server 2025.3+.[^s1]
- **Dashboards:** a dashboard Q&A tab on Cloud and Server 2026.3+; viewers need AI Access and Full Data Query permissions, and it answers in English (en_US) only.[^s2]
- **Tableau Prep:** drafts flow steps in Prep Builder and Prep web authoring from version 2025.2 on Cloud and 2025.3 on Server.[^s5]
- **Pulse and Catalog:** answers metric questions in Pulse and drafts asset descriptions in Catalog when those features are switched on.[^s3]

## Setup and licensing

On Tableau Cloud, AI features beyond basic Pulse summaries need the Tableau+ or Tableau Cloud+ edition and a connection to a Salesforce org with Einstein generative AI turned on.[^s2][^s3] That org also needs a Data 360 instance, which these editions supply, plus Einstein and Einstein Trust Layer setup.[^s3] A site administrator connects the org once through OAuth 2.0 with PKCE, using Tableau's global connected app or a custom external client app, and then switches on each feature (Pulse, authoring, dashboards, Prep, Catalog) and can limit some of them to groups.[^s3] In web authoring the user must be a Creator or Explorer.[^s1] Tableau states that authoring use has been unmetered since October 2025 and no longer consumes Einstein Request credits.[^s1]

## How it handles data

On Tableau Cloud every prompt passes through the Einstein Trust Layer. Prompts, metadata, samples and outputs are not kept by third-party model providers and are not used to train foundation models.[^s4] Answers respect the user's permissions, row-level security and data source filters, and admins can turn on pattern-based masking of personal data.[^s1][^s4] To ground answers, the agent indexes field names, types, roles and the first 150 characters of field descriptions, and summarizes up to 1,000 unique string values per field into embeddings.[^s1][^s4] In Prep it sees only the selected step: column names, data types and 5 sample rows.[^s5] Tableau Server does not use the Trust Layer; from 2026.2 it calls an OpenAI or Azure OpenAI provider that the admin configures, so governance shifts to the customer.[^s2][^s4]

## Limits and gotchas

- It covers 17 chart types but cannot format vizzes, build dashboards, or add groups, sets, parameters, reference lines or filter controls.[^s1]
- It cannot pick a data source or change data types, roles or captions; with blended data it uses only the primary source, and cubes are not supported.[^s1]
- A new calculated field cannot be used in the same request that creates it, and functions such as DATEPARSE need an extract.[^s1]
- In Prep it works on linear flows only, up to a 10-step maximum, and cannot create input, output, join, union, script or prediction steps.[^s5]
- It is not offered on Tableau Cloud for Government, and wide sources with many similar field names reduce answer quality.[^s1][^s2]
- Conversations are per sheet and are cleared when the workbook closes.[^s1]

## When to use it (and when not)

Use Tableau Agent to speed up exploration and calculation writing for analysts who already work in Tableau Cloud or Desktop with well-described, curated data sources; good field descriptions directly improve its answers.[^s1] It is not a general chatbot and cannot answer lineage or consulting questions, so for metric monitoring use Tableau Pulse digests, and for analytics built on Salesforce's semantic layer and Agentforce actions look at Tableau Next.[^s1][^s2]

## Connections

Tableau Agent is **part of** `kt:tableau` and appears inside `kt:tableau-pulse` as its Q&A layer.[^s3] On Tableau Cloud it **depends on** `kt:einstein-trust-layer` for prompt routing, retention and masking, and on a `kt:data-cloud` (Data 360) instance in the connected org.[^s3][^s4] It is **consumed by** `kt:tableau-prep` to draft flow steps, and the org link can be **configured via** `kt:external-client-apps`.[^s3][^s5] It is related to `kt:tableau-next` and `kt:tableau-semantics`, Salesforce's newer agentic analytics stack, to `kt:crm-analytics` as the in-CRM alternative, and to `kt:agentforce`, the wider agent platform it shares trust plumbing with.[^s3][^s4]

## Sources

[^s1]: Tableau (Salesforce), "Explore Your Data with Tableau Agent". https://help.tableau.com/current/online/en-us/web_author_einstein.htm (accessed 2026-12-21)
[^s2]: Tableau (Salesforce), "Tableau Agent FAQ". https://help.tableau.com/current/online/en-gb/web_author_einstein_faq.htm (accessed 2026-12-21)
[^s3]: Tableau (Salesforce), "Turn On AI in Your Tableau Cloud Site". https://help.tableau.com/current/online/en-us/setup_tabAI_site_setting.htm (accessed 2026-12-21)
[^s4]: Tableau (Salesforce), "AI in Tableau and Trust". https://help.tableau.com/current/tableau/en-us/tableau_gai_einstein_trust.htm (accessed 2026-12-21)
[^s5]: Tableau (Salesforce), "Build Tableau Prep flows with Tableau Agent". https://help.tableau.com/current/prep/en-us/prep_einstein.htm (accessed 2026-12-21)
[^s6]: Trailhead, "Get to Know Tableau Agent (Tableau Agent: Quick Look)". https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-for-tableau-quick-look/get-to-know-einstein-copilot-for-tableau (accessed 2026-12-21)
