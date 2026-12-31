---
id: kt:service-setup-assistant
type: Tool
title: Service Setup Assistant
aliases: [Service Cloud Setup Assistant, Service Setup app, Agentforce Service setup assistant]
domain: clouds-and-products
summary: >-
  A one-time guided Setup tool for Service Cloud (Agentforce Service) that builds a preconfigured service console app,
  profiles, queues, Email-to-Case, routing and sample data; it isn't offered in orgs created in Spring '26 or later,
  which use Salesforce Go instead.
release: "Winter '27"
exam_checked: 2026-12-31
status: current
broader: [kt:service-cloud]
related: [kt:lightning-service-console, kt:macros]
relations:
  - {predicate: partOf, object: kt:service-cloud}
  - {predicate: enables, object: kt:email-to-case}
  - {predicate: enables, object: kt:omni-channel}
  - {predicate: alternativeTo, object: kt:salesforce-go}
sources:
  - id: s1
    title: "Optimize Setup with the Service Setup Assistant"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.console_lex_service_setup.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "Features Included in the Service Setup Assistant"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.console_lex_update_service_setup_assistant.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "Set Up Your Contact Center Instantly (Service Setup Assistant Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service-setup-assistant-quick-look/set-up-your-contact-center-instantly
    type: official-learning
    accessed: 2026-12-19
  - id: s4
    title: "Set Up, Configure, and Monitor Features (Salesforce Go Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sales-cloud-go-quick-look/discover-set-up-and-configure-a-feature
    type: official-learning
    accessed: 2026-12-19
created: 2026-12-19
---

# Service Setup Assistant

The Service Setup Assistant is a guided tool in Setup that gets a Service Cloud org (now branded Agentforce Service) working quickly. In one pass it builds a ready-to-use service app with the profiles, queues, routing, email handling and sample data a small contact center needs.[^s1][^s3] Salesforce describes it as a way to create a work-ready service app for your team.[^s1]

## How it works

An admin with the Customize Application permission searches Setup for "Service Setup Assistant", switches the toggle on, waits for the status check to show Ready, and clicks Get Started.[^s1] The wizard asks for the main support email address and can generate a secure forwarding address, so mail sent to it becomes cases.[^s1] The admin then adds reps and supervisors by email, gives them the Service Admin or Service Agent profile, assigns feature licenses and queues, and clicks Complete.[^s1]

The result is a Lightning Service Console app named after the business (or labeled "Preconfigured") in the App Launcher, plus queues, macros, flows, quick text, case page layouts and case email notifications.[^s1][^s2] Afterwards, the Service Setup page shows service metrics and recommended next steps, including guided setup flows for tasks such as connecting a messaging channel or importing business data.[^s1][^s3]

## What it configures

The features list grew release by release, and each task carries its own "available since" release, starting in Winter '21.[^s2] The main groups are:

- **Console and users**: the service console app, Service Admin and Service rep profiles, license and permission set assignment, and feature walkthroughs.[^s2]
- **Knowledge**: enabling Knowledge, setting up the article record page and channels, and a help center with a web form that creates cases.[^s2]
- **Case management**: Email-to-Case with its queue, case layouts, extra Case Status values, Case Merge and automatic case email notifications.[^s2]
- **Routing**: Omni-Channel case routing and Messaging or Enhanced Chat routing, with in-app and web Messaging routing added in Spring '24.[^s2]
- **Sample data**: sample cases, macros, knowledge articles, quick text, and sample CSAT and NPS surveys.[^s2]

Trailhead adds that Salesforce ships new assistant features every release, three times a year, and that the assistant reminds admins to install the updates.[^s3]

## Limits and gotchas

- **New orgs can't use it.** The assistant and the Service Setup app aren't available in orgs created in Spring '26 or later; those orgs set up service features in Salesforce Go.[^s1][^s2]
- **No off switch.** Once turned on, the assistant can't be turned off, though everything it builds can be customized later.[^s1]
- **No scratch orgs.** It isn't available in scratch orgs, so it can't be part of a source-driven scratch-org setup.[^s1]
- **Test in a sandbox first.** Salesforce recommends trying it in a sandbox before production; if it is already on in production, use a full sandbox copy for testing.[^s1]
- **It skips, rather than overwrites.** Existing support settings are left alone, names may get a "Preconfigured" suffix to avoid clashes, and tasks are skipped when a license is missing or Omni-Channel was enabled before.[^s2]

## When to use it (and when not)

It suits an older org that has never set up Service Cloud and wants a working baseline fast, especially for Email-to-Case, Knowledge and simple queue-based routing.[^s1][^s3] For orgs created in Spring '26 or later, Salesforce Go is the path: it lists features as cards that admins turn on, configure step by step and monitor by license use.[^s1][^s4] Mature service orgs with custom routing and layouts gain little, because the assistant won't overwrite existing configuration.[^s2]

## Connections

The assistant is **part of** `kt:service-cloud`, and its main output is a `kt:lightning-service-console` app stocked with `kt:macros`.[^s1][^s2] It **enables** `kt:email-to-case` (support address, forwarding and queue) and `kt:omni-channel` case routing.[^s2] `kt:salesforce-go` is its **alternative** and the only guided route for orgs created in Spring '26 or later.[^s1][^s4]

## Sources

[^s1]: Salesforce Help, "Optimize Setup with the Service Setup Assistant". https://help.salesforce.com/s/articleView?id=sf.console_lex_service_setup.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-19)
[^s2]: Salesforce Help, "Features Included in the Service Setup Assistant". https://help.salesforce.com/s/articleView?id=sf.console_lex_update_service_setup_assistant.htm&language=en_US&type=5 (accessed 2026-12-19)
[^s3]: Trailhead, "Set Up Your Contact Center Instantly". https://trailhead.salesforce.com/content/learn/modules/service-setup-assistant-quick-look/set-up-your-contact-center-instantly (accessed 2026-12-19)
[^s4]: Trailhead, "Set Up, Configure, and Monitor Features". https://trailhead.salesforce.com/content/learn/modules/sales-cloud-go-quick-look/discover-set-up-and-configure-a-feature (accessed 2026-12-19)
