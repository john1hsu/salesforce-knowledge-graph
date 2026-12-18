---
id: kt:einstein-work-summaries
type: Feature
title: Einstein Work Summaries
aliases: [Work Summaries, Service Work Summaries, Einstein Email Summaries, Conversation Catch-Up]
domain: data-cloud-and-ai
summary: >-
  A generative AI Service Cloud feature, part of Einstein for Service, that drafts a summary, issue and resolution
  at the end of a voice call, messaging session, chat or email so service reps can review and save it to record fields.
release: "Winter '27"
status: current
broader: [kt:service-cloud, kt:generative-ai]
related: [kt:einstein-case-classification, kt:salesforce-voice, kt:messaging-for-in-app-and-web, kt:lightning-service-console]
relations:
  - {predicate: configuredVia, object: kt:prompt-builder}
  - {predicate: dependsOn, object: kt:einstein-generative-ai-setup}
  - {predicate: dependsOn, object: kt:permission-sets}
sources:
  - id: s1
    title: "Get to Know the Future of Service and Generative AI"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-work-summaries-service/get-to-know-future-of-service-and-generative-ai
    type: official-learning
    accessed: 2026-12-18
  - id: s2
    title: "Configure and Activate Work Summaries"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-work-summaries-service/configure-activate-work-summaries
    type: official-learning
    accessed: 2026-12-18
  - id: s3
    title: "Set Up Einstein Work Summaries"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/customer-service-replies-and-work-summaries/set-up-einstein-work-summaries
    type: official-learning
    accessed: 2026-12-18
  - id: s4
    title: "Setting Up Work Summaries"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.work_summaries_set_up.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s5
    title: "Give Service Reps Access to Work Summaries"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=service.cc_generative_ai_work_summaries_give_agents_access.htm&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s6
    title: "Customize the Work Summaries for Enhanced Messaging Prompt Template"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=service.work_summaries_messaging_prompt_template.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-18
created: 2026-12-18
---

# Einstein Work Summaries

Einstein Work Summaries is a generative AI feature in Service Cloud that writes the after-contact notes a service rep would otherwise type by hand. When a conversation ends, it drafts a concise summary that captures why the customer got in touch and how the conversation turned out.[^s1] Salesforce positions it as part of Einstein for Service, and Trailhead frames it as a way to cut rep workload at the wrap-up stage of each interaction.[^s1] Newer Help pages often shorten the name to "Work Summaries".[^s4]

## What it generates and where

For voice calls, enhanced messaging sessions and live chats, the feature fills three outputs: a summary, an issue and a resolution.[^s4] Admins map each output to a long text field on the conversation record or a related record such as the case, so the content becomes ordinary, reportable data.[^s2][^s3] Email works a little differently: the Einstein Email Summaries component summarizes case-associated emails on a record page.[^s4] A beta variant, Work Summaries for Case, drafts the same three outputs from case fields, comments, email messages and the case feed.[^s4]

A related capability, Conversation Catch-Up (called midconversation summaries in Help), gives a real-time summary to a rep or supervisor who joins a call or messaging session already in progress, for example after a transfer.[^s1][^s4] It is switched on from a tab of the same Work Summaries setup page.[^s3]

## How it is set up

Setup follows the same pattern for each channel.[^s4]

1. Turn on Einstein generative AI, then turn on Einstein Work Summaries in Setup.[^s2][^s6]
2. Create Issue, Resolution and Summary fields of type Text Area or Text Area (Long) on the target object.[^s2][^s3]
3. Create an "Update a Record" quick action that holds those three fields, so the rep can save the draft.[^s2][^s3]
4. Add the Einstein Field Recommendations (Wrap Up) component to the record page in Lightning App Builder.[^s2][^s4]
5. On the channel's tab in Work Summaries setup, map each output to its field, then activate summaries for that channel.[^s3][^s4]

By default, summaries are generated when the conversation ends and the rep reviews them before saving; saving them automatically is an option.[^s4] Reps need the Work Summaries User permission set, which Salesforce includes with the Einstein for Service add-on license.[^s5] The feature can't be tried in a Trailhead Playground, so admins check licensing with their account team first.[^s2]

## Customizing the prompt

Each channel's output comes from a standard prompt template. For enhanced messaging, the template is "Summarize Messaging Session", of the Work Summary template type.[^s6] Admins with the Prompt Template Manager permission set can copy it with Save As in Prompt Builder, change its instructions, preview it against a real messaging session, and activate it.[^s6] If more than one version is active, the feature uses the most recently modified active version.[^s6]

## Gotchas

- The draft is generated from the transcript and record data, so results can vary and reps should read it before saving.[^s3][^s6]
- Field mapping decides where the text lands: Trailhead examples map to Messaging Session fields in one module and to Case fields in another.[^s2][^s3]
- Extra permissions apply beyond the base permission set, such as Execute Prompt Templates for email summaries.[^s5]

## Connections

Work Summaries sits under **Service Cloud** and the wider **generative AI** topic, and it ships as part of Einstein for Service.[^s1][^s5] It runs on the conversation records created by **Salesforce Voice** and **Messaging for In-App and Web** channels, and reps see it in the **Lightning Service Console**.[^s4][^s5] It depends on **Einstein generative AI setup** being turned on and on assigning **permission sets** to reps, and its output is configured through **Prompt Builder** templates.[^s5][^s6] It complements **Einstein Case Classification**, which predicts field values from past cases; Work Summaries instead writes free-text notes from the current conversation.[^s1][^s4]

## Sources
[^s1]: Trailhead, "Get to Know the Future of Service and Generative AI". https://trailhead.salesforce.com/content/learn/modules/einstein-work-summaries-service/get-to-know-future-of-service-and-generative-ai (accessed 2026-12-18)
[^s2]: Trailhead, "Configure and Activate Work Summaries". https://trailhead.salesforce.com/content/learn/modules/einstein-work-summaries-service/configure-activate-work-summaries (accessed 2026-12-18)
[^s3]: Trailhead, "Set Up Einstein Work Summaries". https://trailhead.salesforce.com/content/learn/projects/customer-service-replies-and-work-summaries/set-up-einstein-work-summaries (accessed 2026-12-18)
[^s4]: Salesforce Help, "Setting Up Work Summaries". https://help.salesforce.com/s/articleView?id=sf.work_summaries_set_up.htm&language=en_US&type=5 (accessed 2026-12-18)
[^s5]: Salesforce Help, "Give Service Reps Access to Work Summaries". https://help.salesforce.com/s/articleView?language=en_US&id=service.cc_generative_ai_work_summaries_give_agents_access.htm&type=5 (accessed 2026-12-18)
[^s6]: Salesforce Help, "Customize the Work Summaries for Enhanced Messaging Prompt Template". https://help.salesforce.com/s/articleView?id=service.work_summaries_messaging_prompt_template.htm&language=en_US&type=5 (accessed 2026-12-18)
