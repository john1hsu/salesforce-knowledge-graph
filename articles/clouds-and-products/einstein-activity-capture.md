---
id: kt:einstein-activity-capture
type: Feature
title: Einstein Activity Capture
aliases: [EAC, Activity Capture, Einstein Activity Capture Standard]
domain: clouds-and-products
summary: >-
  Sales Cloud feature that connects reps' Google or Microsoft email and calendar accounts to Salesforce, automatically
  adding sent and received emails and events to the activity timeline of related records and syncing contacts and events.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:activity-data-model, kt:pipeline-inspection, kt:sales-engagement, kt:agentforce-sdr, kt:einstein-conversation-insights, kt:microsoft-graph]
relations:
  - {predicate: partOf, object: kt:sales-cloud}
  - {predicate: replaces, object: kt:lightning-sync}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: integratesWith, object: kt:sales-engagement}
  - {predicate: integratesWith, object: kt:pipeline-inspection}
sources:
  - id: s1
    title: "Set Up the Gmail Integration and Einstein Activity Capture (Salesforce, Gmail, and Google Calendar Integration)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/gmail_integration/gmail_integration_unit_2
    type: official-learning
    accessed: 2026-12-06
  - id: s2
    title: "Set Up the Outlook Integration and Einstein Activity Capture (Salesforce and Outlook Integration)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/outlook_integration/outlook_integration_unit_3
    type: official-learning
    accessed: 2026-12-06
  - id: s3
    title: "AI for Admins: A Closer Look at Einstein Activity Capture"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2021/ai-for-admins-a-closer-look-at-einstein-activity-capture
    type: official-blog
    accessed: 2026-12-06
  - id: s4
    title: "Automate Sales Activities"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/ai_sales/units/ai_sales_automate
    type: official-learning
    accessed: 2026-12-06
created: 2026-12-06
---

# Einstein Activity Capture

Einstein Activity Capture (EAC) links a sales rep's email and calendar account to Salesforce so that the emails and events the rep sends and receives are added automatically to the activity timeline of the related Salesforce records, and later replies or updates to those threads and meetings follow them there.[^s1][^s2] It works with Google accounts and with Microsoft accounts, and Trailhead describes captured activity landing on records such as accounts, person accounts, contacts, leads, opportunities, quotes and contracts.[^s4] Besides capture, EAC syncs contacts and events between Salesforce and the connected account, so reps stop keying the same data into two systems.[^s1][^s2]

## How it works

EAC handles three data types — emails, events and contacts — and each **configuration** decides which of them are captured or synced, in which direction, and for which users.[^s3] An admin first grants access through a permission set, then opens the Einstein Activity Capture settings page in Setup, where a guided flow connects Salesforce to the Google or Microsoft server, creates a configuration and assigns users to it.[^s1][^s2] Optional settings exclude emails and events tied to particular people or companies and set the default sharing that new EAC users apply to their captured activity; those sharing settings determine who else can see the related emails and events.[^s1][^s2] Reps can also adjust which of their activities are added and who sees them, either in Salesforce or from their inbox.[^s4]

On the Microsoft side, the Trailhead setup unit lists Exchange Server 2019, 2016 or 2013 on-premises and Exchange Online with Office 365, and notes that hybrid Exchange deployments support capture only.[^s2] EAC runs in Lightning Experience only, unlike the Gmail and Outlook integrations, which also run in Salesforce Classic.[^s1][^s2]

## Storage, reporting and the features built on it

The most important design point is where data lives. Salesforce's admin blog explains that captured email is kept in Salesforce's AWS infrastructure and is not used to create Salesforce records, whereas synced events and contacts do become standard records.[^s3] The Trailhead units likewise state that EAC stores some data with a public cloud provider in addition to Google or Microsoft and Salesforce servers.[^s1][^s2] Practically, captured emails do not appear in standard reports; the Activities dashboard and Activity Metrics fields are the intended way to analyse them.[^s3]

EAC is the data source for several other tools:[^s1][^s2]

- **Einstein Email Insights** surfaces sales context next to relevant emails; with EAC Standard an admin must switch it on.[^s1]
- **Activities dashboard** summarises manual and EAC-captured activity by owner, type and date.[^s1]
- **Activity Metrics** and **recommended connections** (which colleague knows a lead or contact best) are not available with EAC Standard.[^s1][^s2]

## Licensing and gotchas

Trailhead's Outlook unit says customers get a matching number of EAC Standard seats for each Sales Cloud license, intended so Lightning Sync users can migrate without being left behind.[^s2] The Gmail unit's requirements table instead describes Standard as covering up to 100 users, with paid add-ons (Sales Cloud Einstein, Inbox, or High Velocity Sales, now Sales Engagement) beyond that, so confirm the current entitlement for your contract before rollout.[^s1] Further gotchas:

- Captured email never becomes a Salesforce record, so standard reports and record-based automation cannot use it.[^s3]
- Users must belong to a configuration to get syncing; the admin blog recommends always adding EAC users to one and piloting with a small group.[^s3]
- Neither EAC nor the Gmail and Outlook integrations work in a Trailhead Playground; setup assumes a production org.[^s1][^s2]
- EAC is separate from rep-driven logging: the Gmail and Outlook integrations with Enhanced Email log selected emails as standard message records.[^s1][^s2]

## When to use it (and when not)

Use EAC when the goal is broad, low-effort visibility into rep engagement on the activity timeline and in activity analytics. When every email must exist as a reportable record for automation or compliance, rely on rep logging through the Gmail or Outlook integration with Enhanced Email instead, or combine the two.[^s1][^s3]

## Connections

EAC is **part of** [[kt:sales-cloud]] and **replaces** [[kt:lightning-sync]] as Salesforce's long-term mechanism for syncing contacts and events with Microsoft and Google, starting Winter '21.[^s1][^s2] It **depends on** [[kt:permission-sets]] for user access.[^s1] Its stored email sits outside the standard [[kt:activity-data-model]], which explains the reporting gap.[^s3] It **integrates with** [[kt:sales-engagement]] (formerly High Velocity Sales), whose engagement data draws on captured email, and with [[kt:pipeline-inspection]], which surfaces deal activity; [[kt:agentforce-sdr]] and [[kt:einstein-conversation-insights]] are related sources of sales-activity intelligence.[^s1][^s3]

## Sources
[^s1]: Trailhead, "Set Up the Gmail Integration and Einstein Activity Capture". https://trailhead.salesforce.com/content/learn/modules/gmail_integration/gmail_integration_unit_2 (accessed 2026-12-06)
[^s2]: Trailhead, "Set Up the Outlook Integration and Einstein Activity Capture". https://trailhead.salesforce.com/content/learn/modules/outlook_integration/outlook_integration_unit_3 (accessed 2026-12-06)
[^s3]: Salesforce Admins, "AI for Admins: A Closer Look at Einstein Activity Capture". https://admin.salesforce.com/blog/2021/ai-for-admins-a-closer-look-at-einstein-activity-capture (accessed 2026-12-06)
[^s4]: Trailhead, "Automate Sales Activities". https://trailhead.salesforce.com/modules/ai_sales/units/ai_sales_automate (accessed 2026-12-06)
