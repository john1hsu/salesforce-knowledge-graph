---
id: kt:lightning-sync
type: Feature
title: Lightning Sync
aliases: [Lightning Sync for Microsoft Exchange, Lightning Sync for Google, Lightning Sync for Microsoft Exchange and Google]
domain: integration
summary: >-
  A server-side Salesforce feature that syncs contacts and events between Salesforce and users' Microsoft Exchange or
  Google calendars and address books without user logins; closed to new orgs since Winter '21 and scheduled to retire
  on January 28, 2028, with Einstein Activity Capture as the migration path.
release: "Winter '27"
status: deprecated
broader: [kt:sales-cloud]
related: [kt:activity-data-model, kt:batch-data-synchronization, kt:oauth-2-0, kt:salesforce-for-outlook, kt:outlook-integration]
relations:
  - {predicate: replacedBy, object: kt:einstein-activity-capture}
  - {predicate: dependsOn, object: kt:microsoft-graph}
  - {predicate: integratesWith, object: kt:outlook-integration}
sources:
  - id: s1
    title: "Salesforce Active Product & Feature Retirements"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000381744&type=1
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Lightning Sync Security Guide"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_lightning_sync_security_guide.pdf
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "Microsoft Exchange Web Services (EWS) Retirement: Salesforce Inbox, Lightning Sync and Einstein Activity Capture"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=002630842&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "Upgrade Lightning Sync from Exchange Web Services to Microsoft Graph"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005389876&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-11
  - id: s5
    title: "Outlook Integration: Set Up the Outlook Integration and Einstein Activity Capture"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/outlook_integration/outlook_integration_unit_3
    type: official-learning
    accessed: 2026-12-11
  - id: s6
    title: "Email and Calendar Integrations Quick Look: Learn About Email and Calendar Integration Tools"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/it/content/learn/modules/email-and-calendar-integrations-quick-look/learn-about-email-and-calendar-integration-tools
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Lightning Sync

Lightning Sync is a Salesforce feature that keeps **contacts and events** in step between Salesforce and each user's Microsoft Exchange or Google account. It runs entirely on Salesforce's servers: once an admin configures it, individual users don't have to log in or install anything for their records to sync.[^s2] It works with records from Salesforce Classic, Lightning Experience and the Salesforce mobile app, and the security guide lists it for Professional, Enterprise, Performance, Unlimited and Developer Editions with Sales Cloud, Service Cloud or Lightning Platform.[^s2]

Lightning Sync is a legacy feature. Starting in Winter '21 it stopped being offered to new Salesforce customers, and Trailhead directs orgs to Einstein Activity Capture as the long-term solution.[^s5][^s6] Salesforce's retirement list shows an extended retire date of **January 28, 2028**.[^s1]

## How it works

Admins build sync configurations and assign them to users or profiles. A configuration chooses whether to sync contacts, events or both, and in which direction each syncs.[^s2] For events, admins can sync all events or only those users pick with the Outlook or Gmail integration, sync event series (Exchange with Lightning Experience or mobile only), include private events, auto-relate events to contacts or a lead, and remove events that were deleted on the other side.[^s2]

Syncing is semi-continuous. Changes made in Salesforce are queued for delivery, while changes on the email server are picked up by periodic polling; the guide states no fixed interval.[^s2] Only contacts and events are in scope, so email logging and tasks need a different tool.[^s2][^s6]

## Connection methods

How Salesforce reaches the mail server depends on the provider:[^s2]

- **Microsoft service account**: an Exchange admin creates a service account that impersonates all syncing users; EWS must be reachable over TLS 1.2 or higher.[^s2]
- **Microsoft OAuth 2.0**: for Office 365, a Microsoft admin with global administrator permissions grants access, and access tokens expire hourly.[^s2]
- **Google**: a mix of OAuth 2.0 and a service account, with the admin uploading the account's private key to Salesforce.[^s2]

The service-account method stopped being available to Exchange Online customers on October 1, 2022, because Microsoft retired Basic Authentication there.[^s2]

## Limits and gotchas

- **EWS retirement.** Microsoft began shutting down Exchange Web Services on October 1, 2026, with a possible tenant extension until April 1, 2027. Lightning Sync, Salesforce Inbox and Einstein Activity Capture must move to Microsoft Graph.[^s3]
- **Graph upgrade.** Admins start it from Setup's Outlook Integration and Sync page, and users don't need to do anything. Configurations still on EWS stop syncing once EWS is retired.[^s4]
- **Dead end.** No new orgs can enable it, and it retires in January 2028. A Graph upgrade only keeps sync running until the move to Einstein Activity Capture.[^s1][^s5]
- **Switching tools.** Trailhead tells admins to turn off Lightning Sync before setting up Einstein Activity Capture, since both sync the same records.[^s5]

## When to use it vs. alternatives

New implementations can't choose Lightning Sync. Existing users should treat it as technical debt and plan the move to **Einstein Activity Capture**, which also syncs contacts and events and adds email capture. Trailhead notes that each Sales Cloud license comes with an EAC Standard seat.[^s5][^s6] The **Outlook integration** and Gmail integration are complementary side panels that let reps work with Salesforce records from their inbox, so they don't replace background sync.[^s5][^s6] **Salesforce for Outlook**, the older desktop sync client, is on the same retirement list with a January 30, 2027 date.[^s1]

## Connections

- **broader → `kt:sales-cloud`**: Lightning Sync is a Sales Cloud productivity feature, also licensed with Service Cloud and Lightning Platform.[^s2]
- **replacedBy → `kt:einstein-activity-capture`**: the migration path Salesforce names, used since Winter '21.[^s5]
- **dependsOn → `kt:microsoft-graph`**: after the EWS retirement, Microsoft connections must run over Microsoft Graph.[^s3][^s4]
- **integratesWith → `kt:outlook-integration`**: users pick which events sync through the Outlook or Gmail integration.[^s2]
- **related**: `kt:oauth-2-0` (Microsoft and Google connection methods),[^s2] `kt:activity-data-model` (synced events become Salesforce Event records), `kt:batch-data-synchronization` (polling-based record sync), and `kt:salesforce-for-outlook` (another legacy sync tool being retired).[^s1]

## Sources

[^s1]: Salesforce Help, "Salesforce Active Product & Feature Retirements". https://help.salesforce.com/s/articleView?id=000381744&type=1 (accessed 2026-12-11)
[^s2]: Salesforce, "Lightning Sync Security Guide". https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_lightning_sync_security_guide.pdf (accessed 2026-12-11)
[^s3]: Salesforce Help, "Microsoft Exchange Web Services (EWS) Retirement: Salesforce Inbox, Lightning Sync and Einstein Activity Capture". https://help.salesforce.com/s/articleView?id=002630842&language=en_US&type=1 (accessed 2026-12-11)
[^s4]: Salesforce Help, "Upgrade Lightning Sync from Exchange Web Services to Microsoft Graph". https://help.salesforce.com/s/articleView?id=005389876&language=en_US&type=1 (accessed 2026-12-11)
[^s5]: Trailhead, "Outlook Integration: Set Up the Outlook Integration and Einstein Activity Capture". https://trailhead.salesforce.com/content/learn/modules/outlook_integration/outlook_integration_unit_3 (accessed 2026-12-11)
[^s6]: Trailhead, "Email and Calendar Integrations Quick Look: Learn About Email and Calendar Integration Tools". https://trailhead.salesforce.com/it/content/learn/modules/email-and-calendar-integrations-quick-look/learn-about-email-and-calendar-integration-tools (accessed 2026-12-11)
