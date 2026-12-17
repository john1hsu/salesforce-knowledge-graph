---
id: kt:outlook-integration
type: Feature
title: Outlook Integration
aliases: [Salesforce Outlook integration, Salesforce add-in for Outlook, Outlook side panel]
domain: integration
summary: >-
  A Salesforce add-in for Microsoft Outlook that shows Salesforce records in a side pane next to email and calendar
  items, and lets reps log emails and events to records without leaving Outlook.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:lightning-sync, kt:activity-data-model, kt:email-templates, kt:my-domain]
relations:
  - {predicate: integratesWith, object: kt:einstein-activity-capture}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
  - {predicate: replaces, object: kt:salesforce-for-outlook}
sources:
  - id: s1
    title: "Outlook Integration Implementation Guide (Winter '27)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sales_outlook_integration_impl_guide.pdf
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Microsoft Updating Salesforce Outlook Integration 2024/2025"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=002723592&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "Salesforce for Outlook Retirement"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000393445&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Set Up the Outlook Integration and Einstein Activity Capture"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/outlook_integration/outlook_integration_unit_3
    type: official-learning
    accessed: 2026-12-17
  - id: s5
    title: "Turbo Charge Your Sales Reps with Inbox Features"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/outlook_integration/outlook_integration_unit_4
    type: official-learning
    accessed: 2026-12-17
  - id: s6
    title: "New Nested App Authentication for Office Add-ins"
    publisher: Microsoft 365 Developer Blog
    url: https://devblogs.microsoft.com/microsoft365dev/new-nested-app-authentication-for-office-add-ins-legacy-exchange-tokens-off-by-default-in-october-2024/
    type: partner
    accessed: 2026-12-17
created: 2026-12-17
---

# Outlook Integration

The Outlook integration puts Salesforce inside Microsoft Outlook. Reps see related Salesforce data in a side pane while they read or write email, and log messages and events to records from there. It is built on Microsoft's Office add-in framework, so part of its behaviour depends on Microsoft's platform rather than Salesforce's.[^s1]

The base integration comes with Sales Cloud, Service Cloud or Lightning Platform and works in both Lightning Experience and Salesforce Classic.[^s1][^s4] **Salesforce Inbox** is a licensed layer on top, available in Lightning Experience only. It adds insertable calendar availability, open and click tracking, text shortcuts and scheduled sending.[^s1][^s5]

## How it works

1. **Turn it on.** An admin with Customize Application enables it on the Outlook Integration and Sync page in Setup, and allows any custom Outlook on the web domains.[^s1]
2. **Set the logging mode.** With Enhanced Email on, logged messages are stored as standard message records. Without it, they are stored as tasks.[^s1][^s4]
3. **Design the pane.** Email application panes are Lightning App Builder pages. Admins can add, remove or reorder components and assign different panes to different profiles.[^s1]
4. **Deploy the add-in.** Salesforce recommends AppSource, which updates after each release. Microsoft Centralized Deployment and a downloaded manifest file are the other options.[^s1]

No service account is needed. Reps sign in on first use, and the pane then follows the Salesforce session timeout. Single sign-on users can enter their My Domain login URL instead.[^s1]

A logged email can relate to its recipients (contacts, leads and users) plus one other record: an account, opportunity, case or custom object record.[^s1]

## Requirements

- **Mail server:** Exchange Online with Office 365, Exchange 2019, 2016 or 2013 on-premises, or a hybrid setup. GCC High works only if the org doesn't use Inbox.[^s1]
- **Outlook API:** Outlook JavaScript API 1.4 or later. Orgs that don't want to expose their Exchange Web Services (EWS) endpoint publicly need 1.8 or later, and can't use Inbox.[^s1]
- **Web browsers:** current Chrome, Firefox, Edge or Safari, with Salesforce cookies allowed. Mobile browsers aren't supported.[^s1]

## Limits and gotchas

- **Token change.** Microsoft is replacing legacy Exchange Online tokens with Nested App Authentication. A Microsoft 365 admin, not a Salesforce admin, must grant tenant-wide consent; users may otherwise lose access once Microsoft stops letting tenants re-enable the old tokens.[^s2] Microsoft's announcement says on-premises Exchange is not affected.[^s6]
- **Old Outlook versions.** Support for Outlook 2013, Outlook 2016 and volume-licensed Outlook 2019 ended on December 31, 2022. The add-in still runs there, but gets no fixes.[^s1]
- **Manifest installs go stale.** Users who installed from the manifest file must reinstall when a release changes it. Centralized Deployment can take 24–72 hours to reach users.[^s1]
- **Case links are sticky.** To move a logged email to another case, the rep must first delete the original Email Message record.[^s1]
- **Required Type is ignored.** The event Type field isn't enforced when reps log from Outlook, even if the page layout requires it.[^s1]
- **Attachments differ.** Email attachments can be logged, but event attachments are not.[^s4]
- **Login flows don't run.** Custom login flows aren't supported in the integration.[^s1]
- **Inbox features can be hidden.** Reps on a custom pane don't see Inbox features until those are added to the pane or the standard pane is reassigned.[^s5]

## When to use it (and when not)

Use the integration when reps should choose what to log and need Salesforce data next to their mail. For automatic capture, or for syncing contacts and calendar events, add **Einstein Activity Capture**. The two work together: once a user is on Einstein Activity Capture, the pane shows sharing options instead of manual logging.[^s1]

Teams still on **Salesforce for Outlook** need both tools. That desktop client is due to retire on January 30, 2027. The Outlook integration replaces its side panel and Einstein Activity Capture replaces its sync. Some settings, such as custom field mappings and sync filters, must be rebuilt by hand.[^s3]

## Connections

- **broader → `kt:sales-cloud`**: it is a sales productivity feature, although Service Cloud and Lightning Platform licenses also include it.[^s1]
- **integratesWith → `kt:einstein-activity-capture`**: automates the logging and syncing that the side pane leaves to reps.[^s1]
- **configuredVia → `kt:lightning-app-builder`**: email application panes are built and assigned there.[^s1]
- **replaces → `kt:salesforce-for-outlook`**: takes over the side panel of the retiring desktop client.[^s3]
- **related**: `kt:lightning-sync` (older sync tool managed on the same Setup page),[^s4] `kt:activity-data-model` (where logged emails, tasks and events are stored),[^s4] `kt:email-templates` (Lightning templates can be added to the pane)[^s4] and `kt:my-domain` (the login URL for single sign-on users).[^s1]

## Sources

[^s1]: Salesforce, "Outlook Integration Implementation Guide" (Winter '27). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sales_outlook_integration_impl_guide.pdf (accessed 2026-12-17)
[^s2]: Salesforce Help, "Microsoft Updating Salesforce Outlook Integration 2024/2025". https://help.salesforce.com/s/articleView?id=002723592&language=en_US&type=1 (accessed 2026-12-17)
[^s3]: Salesforce Help, "Salesforce for Outlook Retirement". https://help.salesforce.com/s/articleView?id=000393445&language=en_US&type=1 (accessed 2026-12-17)
[^s4]: Trailhead, "Set Up the Outlook Integration and Einstein Activity Capture". https://trailhead.salesforce.com/content/learn/modules/outlook_integration/outlook_integration_unit_3 (accessed 2026-12-17)
[^s5]: Trailhead, "Turbo Charge Your Sales Reps with Inbox Features". https://trailhead.salesforce.com/content/learn/modules/outlook_integration/outlook_integration_unit_4 (accessed 2026-12-17)
[^s6]: Microsoft 365 Developer Blog, "New Nested App Authentication for Office Add-ins". https://devblogs.microsoft.com/microsoft365dev/new-nested-app-authentication-for-office-add-ins-legacy-exchange-tokens-off-by-default-in-october-2024/ (accessed 2026-12-17)
