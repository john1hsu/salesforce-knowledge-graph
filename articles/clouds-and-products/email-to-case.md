---
id: kt:email-to-case
type: Feature
title: Email-to-Case
aliases: [On-Demand Email-to-Case, Email to Case, E2C, Email-to-Case routing addresses]
domain: clouds-and-products
summary: >-
  Service Cloud channel that turns emails sent to a company's support addresses into Case records, filling case
  fields from per-address routing settings and storing each message as an EmailMessage on the case.
release: "Winter '27"
status: current
broader: [kt:service-cloud]
related: [kt:queues, kt:escalation-rules, kt:entitlement-management, kt:send-email-action, kt:validation-rules]
relations:
  - {predicate: partOf, object: kt:service-cloud}
  - {predicate: contrastsWith, object: kt:apex-email-services}
  - {predicate: contrastsWith, object: kt:web-to-case}
  - {predicate: integratesWith, object: kt:omni-channel}
  - {predicate: integratesWith, object: kt:assignment-rules}
  - {predicate: integratesWith, object: kt:auto-response-rules}
sources:
  - id: s1
    title: "Set Up Email-to-Case"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=service.setting_up_email-to-case.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Email-to-Case Limits and Limitations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=service.email_to_case_limits_and_limitations.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Add Routing Addresses for Email-to-Case"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=customizesupport_configuring_routing_addresses.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Email-to-Case Agent End Of Life (EOL) — How to Migrate to On-Demand Email-to-Case"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000389548&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Set Up Email and Web Case Channels for Support (Create Basic Service Channels)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_channels
    type: official-learning
    accessed: 2026-12-05
  - id: s6
    title: "Troubleshooting On-Demand Email-to-Case When Cases Are Not Created in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000384980&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# Email-to-Case

Email-to-Case is the Service Cloud channel that listens on a company's support mailboxes and, when a customer writes in, automatically creates a case and populates its fields.[^s1] Setup is organised around turning the feature on, configuring it, and adding one routing address per support mailbox; Salesforce also lists adding an Agentforce Service Agent to the email channel as part of the same setup area.[^s1]

## How it works

Each support mailbox (for example support@ or billing@) becomes a **routing address** in Setup under Email-to-Case. Salesforce sends a verification email to the address; only the user who started verification can complete it, and an unverified address can't send email and its routing settings aren't applied to cases.[^s3] The admin then forwards mail from the real support mailbox to the long, generated Email Services address that Salesforce issues for that routing address, so mail keeps arriving at the familiar public address while Salesforce processes it.[^s3] The Trailhead walkthrough uses Salesforce Go to turn the feature on, connect an "Other Email" mailbox, copy the forwarding address and let Salesforce test that forwarding works.[^s5]

Routing-address settings decide what the new case looks like: Case Owner, Case Priority, Case Origin and Case Record Type; whether to create a task from the email (and its status); an Accept Email From list of addresses or domains; whether to save email headers; an optional external service (Gmail or Outlook) for outbound mail; and, for routed work, an Omni-Channel flow, a fallback queue and permission-set control.[^s3] Setting an explicit case owner on the address bypasses auto-assignment rules, so owners and queue members aren't notified by default.[^s3] Salesforce also recommends defaulting the case Email action's From field to the support address.[^s3]

## On-Demand vs. the retired agent

Today's feature is **On-Demand Email-to-Case**, a cloud service with nothing to install. The older Email-to-Case Agent, which ran inside the customer's own network, is end of life: it is no longer supported, updated or downloadable, and Salesforce's migration guidance is to enable On-Demand Email-to-Case, create routing addresses, and repoint mail-server forwarding or DNS to the generated service addresses.[^s4]

## Limits and gotchas

Limits as stated by Salesforce Help for the Winter '27 release:[^s2]

- All email services combined process up to 1,000 emails per user license per day, capped at 1,000,000 per day.[^s2]
- Over-limit messages are bounced, discarded or queued for the next day, per each service's failure settings.[^s2]
- Email-to-Case accepts at most 250 inbound emails per case per day, counted over a rolling 24 hours.[^s2]
- Inbound messages (header, body and attachments) must be under 25 MB; encoding can inflate size by about a third.[^s2]
- On the EmailMessage record, headers are truncated at 32,000 characters and body text at 131,072 characters.[^s2]

Saved headers also consume storage, up to 32 KB per header set.[^s3] When cases silently fail to appear, the usual culprit is the org's own customization rather than the mail path: Salesforce's troubleshooting guide says to test the long service address directly, confirm the Automated Case User can access every case record type the routing addresses use, check that user's mailbox for failure notices, and review validation rules, triggers, required fields and debug logs.[^s6] Because cases arrive through the API, a custom text field whose default value is longer than the field limit makes case creation fail, where manual entry would just truncate it.[^s6] Record-triggered flows or Apex triggers on EmailMessage or Case can also conflict with an email Omni-Channel flow.[^s3]

## When to use it (and when not)

Use Email-to-Case whenever customers already write to a support mailbox and those messages should become trackable, assignable cases. For web forms, Web-to-Case is the companion channel; the same Trailhead unit sets both up and notes that Web-to-Case can collect up to 5,000 new cases a day.[^s5] If inbound mail must create something other than a case, or needs custom parsing, an Apex email service is the programmable alternative, sharing the same daily email-services allowance.[^s2]

## Connections

Email-to-Case is **part of** `kt:service-cloud` and **contrasts with** `kt:web-to-case` (form intake) and `kt:apex-email-services` (custom code on inbound mail).[^s5][^s2] It **integrates with** `kt:omni-channel` through the per-address Omni-Channel flow and fallback queue, with `kt:assignment-rules` and `kt:queues` when no explicit owner is set, and with `kt:auto-response-rules` for acknowledgements.[^s3] Cases it creates are then subject to `kt:escalation-rules` and `kt:entitlement-management`, and its failures often trace back to `kt:validation-rules` or automation on Case.[^s6]

## Sources

[^s1]: Salesforce Help, "Set Up Email-to-Case". https://help.salesforce.com/s/articleView?id=service.setting_up_email-to-case.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s2]: Salesforce Help, "Email-to-Case Limits and Limitations". https://help.salesforce.com/s/articleView?language=en_US&id=service.email_to_case_limits_and_limitations.htm&amp=&type=5 (accessed 2026-12-05)
[^s3]: Salesforce Help, "Add Routing Addresses for Email-to-Case". https://help.salesforce.com/s/articleView?id=customizesupport_configuring_routing_addresses.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s4]: Salesforce Help, "Email-to-Case Agent End Of Life (EOL) — How to Migrate to On-Demand Email-to-Case". https://help.salesforce.com/s/articleView?id=000389548&language=en_US&type=1 (accessed 2026-12-05)
[^s5]: Trailhead, "Set Up Email and Web Case Channels for Support". https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_channels (accessed 2026-12-05)
[^s6]: Salesforce Help, "Troubleshooting On-Demand Email-to-Case When Cases Are Not Created in Salesforce". https://help.salesforce.com/s/articleView?id=000384980&language=en_US&type=1 (accessed 2026-12-05)
