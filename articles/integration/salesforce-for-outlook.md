---
id: kt:salesforce-for-outlook
type: Tool
title: Salesforce for Outlook
aliases: [SFO, Salesforce for Outlook (Retiring), Connect for Outlook]
domain: integration
summary: >-
  A retiring Windows desktop application that syncs contacts, events and tasks between Microsoft Outlook and
  Salesforce, adds Outlook emails to Salesforce records and shows related records in an Outlook side panel.
release: "Winter '27"
status: deprecated
broader: [kt:sales-cloud]
related: [kt:lightning-sync, kt:activity-data-model, kt:delegated-authentication, kt:login-ip-ranges-and-trusted-ip-ranges]
relations:
  - {predicate: replacedBy, object: kt:outlook-integration}
  - {predicate: replacedBy, object: kt:einstein-activity-capture}
  - {predicate: dependsOn, object: kt:transport-layer-security}
  - {predicate: integratesWith, object: kt:single-sign-on-saml}
sources:
  - id: s1
    title: "Getting Microsoft Outlook and Salesforce in Sync (Winter '27)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sfo_getting_started_guide.pdf
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Salesforce for Outlook (Retiring)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000199252
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Email and Calendar Integrations: Quick Look — Learn About Email and Calendar Integration Tools"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/email-and-calendar-integrations-quick-look/learn-about-email-and-calendar-integration-tools
    type: official-learning
    accessed: 2026-12-18
  - id: s4
    title: "Every Salesforce Deadline Admins Can't Miss Before Summer '27"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/every-salesforce-deadline-admins-cant-miss-before-summer-27/
    type: community
    accessed: 2026-12-18
created: 2026-12-18
---

# Salesforce for Outlook

Salesforce for Outlook (SFO) is a Microsoft Outlook integration application that each user installs on a Windows desktop. It syncs **contacts, events and tasks** between Outlook and Salesforce, lets users add Outlook emails, attachments, events and tasks to Salesforce records, and shows related Salesforce records inside Outlook.[^s1] Every page of the Winter '27 guide labels the product "(Retiring)" and points users to the Outlook integration and Einstein Activity Capture as its successors.[^s1][^s2]

The retirement date has moved. The Winter '27 getting-started guide and a Trailhead quick look both give December 2027 for full retirement.[^s1][^s3] Salesforce Help's product page and an independent deadline tracker give a nearer date of **January 30, 2027**, and the tracker describes this as the retirement being pulled forward.[^s2][^s4] Plan for the earlier date.

## How it works

An admin assigns users an **Outlook configuration**; without one, the Download button doesn't appear in a user's personal settings. Admins can also push the app to many desktops with an .msi installer.[^s1] The default configuration syncs contacts, events and tasks in both directions, but an org can narrow it, for example to contacts and events flowing only from Salesforce to Outlook. Admins also decide whether users may change what syncs, the sync direction and the conflict behavior, and whether they may add emails manually.[^s1]

Users either sync all items (excluding some with a "Don't Sync with Salesforce" category) or sync only items they mark "Sync with Salesforce".[^s1] Sync speed depends on activity: events and tasks sync every 10 minutes and contacts every hour, slowing to every 30 minutes, then hourly, then every 4 hours as the user stays idle for 30 minutes, 2 hours and 4 hours.[^s1] Items with missing or duplicate matches land in **My Unresolved Items**, where users assign them to records or mark them "Don't Assign".[^s1]

The **side panel** shows up to 10 contacts and leads from an email's From, To and Cc fields, or from a selected calendar event. From there users add the email to records. One email can go to several contacts plus one other record, such as an account, case or opportunity.[^s1]

## Limits and gotchas

- Windows only: Windows 10, 8.1 and 7 with Outlook 2016, 2013 or 2010 (32- or 64-bit). Mac users are told to use the Outlook integration instead.[^s1]
- The installer needs .NET Framework 4.x, Visual Studio 2010 Tools for Office Runtime and Outlook's Primary Interop Assemblies, and Internet Explorer 11 must be installed with TLS 1.1 or later enabled.[^s1]
- Version 3.0.0 or later is required once Salesforce disables TLS 1.0 connections.[^s1]
- IMAP and POP3 mail servers, terminal servers such as Citrix, and .pac proxy files are not supported; Exchange Online, GCC High and on-premises Exchange are.[^s1]
- Logins from untrusted IP addresses are blocked until the user activates the computer from an emailed link.[^s1]
- Custom field mappings and sync filters don't carry over to the successor products and must be rebuilt by hand.[^s4]

## When to use it (and when not)

Don't start new deployments. Salesforce recommends the **Outlook integration** for the in-inbox side panel and **Einstein Activity Capture** for background sync of email, contacts and events.[^s2][^s4] After retirement the app stops connecting and syncing, and the Outlook configuration pages leave Setup, so users lose the side panel, email logging and record sync at once.[^s4] A migration starts with an inventory: the tracker suggests checking Login History to find active users and documenting each configuration's settings.[^s4] Trailhead frames Salesforce for Outlook, like Lightning Sync, as a legacy tool to replace with these next-generation products.[^s3]

## Connections

- **broader → `kt:sales-cloud`**: a sales productivity tool for logging email and syncing calendars and contacts.[^s3]
- **replacedBy → `kt:outlook-integration`** and **`kt:einstein-activity-capture`**: the side panel and the sync move to these two products respectively.[^s2][^s4]
- **related `kt:lightning-sync`**: the other legacy contact and event sync tool, unavailable to new customers since Winter '21.[^s3]
- **related `kt:activity-data-model`**: synced events and tasks and added emails become Salesforce activity records.[^s1]
- **dependsOn → `kt:transport-layer-security`**: v3.0.0 or later is needed after TLS 1.0 is disabled.[^s1]
- **integratesWith → `kt:single-sign-on-saml`** and **related `kt:delegated-authentication`**: SSO users can sign in through SAML with My Domain or delegated authentication.[^s1]
- **related `kt:login-ip-ranges-and-trusted-ip-ranges`**: untrusted IP addresses trigger an activation step.[^s1]

## Sources

[^s1]: Salesforce, "Getting Microsoft Outlook and Salesforce in Sync" (Winter '27). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sfo_getting_started_guide.pdf (accessed 2026-12-18)
[^s2]: Salesforce Help, "Salesforce for Outlook (Retiring)". https://help.salesforce.com/HTViewSolution?id=000199252 (accessed 2026-12-18)
[^s3]: Trailhead, "Learn About Email and Calendar Integration Tools". https://trailhead.salesforce.com/content/learn/modules/email-and-calendar-integrations-quick-look/learn-about-email-and-calendar-integration-tools (accessed 2026-12-18)
[^s4]: Salesforce Ben, "Every Salesforce Deadline Admins Can't Miss Before Summer '27". https://www.salesforceben.com/every-salesforce-deadline-admins-cant-miss-before-summer-27/ (accessed 2026-12-18)
