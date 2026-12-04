---
id: kt:quick-text
type: Feature
title: Quick Text
aliases: [Salesforce Quick Text, quick text messages, QuickText object]
domain: automation
summary: >-
  Reusable, predefined message snippets, such as greetings, closings or answers to common questions, that
  service users insert into emails, chats, call logs and other fields with a button or keyboard shortcut;
  each message can hold merge fields and is tied to one or more channels that decide where it can be used.
release: "Winter '27"
status: current
broader: [kt:service-cloud, kt:process-automation]
related: [kt:macros, kt:lightning-service-console, kt:email-templates, kt:flow-text-templates]
relations:
  - {predicate: consumedBy, object: kt:macros}
  - {predicate: consumedBy, object: kt:quick-actions}
  - {predicate: configuredVia, object: kt:app-manager}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: alternativeTo, object: kt:email-templates}
sources:
  - id: s1
    title: "Learn About Service Console Productivity Tools"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service-cloud-agent-productivity/learn-about-service-console-productivity-tools
    type: official-learning
    accessed: 2026-12-04
  - id: s2
    title: "Set Up Service Console Productivity Tools"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service-cloud-agent-productivity/set-up-the-productivity-tools
    type: official-learning
    accessed: 2026-12-04
  - id: s3
    title: "Create Macros and Quick Text to Reduce Clicks"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service-cloud-agent-productivity/create-a-macro-and-quick-text
    type: official-learning
    accessed: 2026-12-04
created: 2026-12-04
---

# Quick Text

**Quick Text** is a Salesforce productivity feature for storing short, predefined messages, such as a greeting, a note, a standard phrase or the answer to a common question, and inserting them into the text a user is writing. Service reps use it in emails, chats and other text areas, either by clicking a button or by pressing a keyboard shortcut. Salesforce positions it as a way to standardize wording and to replace copying and pasting from documents or old messages.[^s1]

It is most visible in the Service Console, where it sits alongside macros, mass quick actions, split view and keyboard shortcuts as one of the core agent productivity tools.[^s1]

## How it works

Each quick text record has a name, a message, a category and one or more channels. The message can contain line breaks, lists, special characters and merge fields, up to 4,000 characters. Merge fields pull in the value of a field on the specific record being worked, and the Preview button lets the author pick a sample recipient and related record (for example a case) to check how the merged text will look before saving.[^s3]

**Channels** decide where a message can be inserted:[^s3]

- **Email** works with the email action and is the default channel selection.[^s3]
- **Chat** works with chat in the Service Console; **Phone** works with the Log a Call action.[^s3]
- **Portal** (community or customer portal) and **Internal** (internal fields such as the Change Status action) exist but don't map to any action in Lightning Experience.[^s3]

A message with no channel can't be used anywhere, so choosing at least one channel is effectively mandatory.[^s3]

Users create messages from the **Quick Text** navigation item in the console app: open the Quick Text list view, click New Quick Text, enter the name and message, choose a category and channels, preview, and save.[^s3]

## Setup, access and sharing

In Lightning Experience, quick text is enabled by default, and in orgs created after Spring '18 every profile has read access to the quick text object by default. It is not supported for users on Salesforce Platform licenses.[^s2] To let a group of users author messages, Trailhead's setup pattern is a permission set (for example "Quick Text Power User") granting Read, Create, Edit and Delete on the Quick Text object.[^s2] Admins then use **App Manager** to add Quick Text (and Macros) to the console app's navigation items.[^s2]

Sharing is private by default. There are three models:[^s3]

- **Folders** (Lightning Experience): turn on "Share and organize quick text in folders" in Quick Text Settings, then share folders.[^s2][^s3]
- **Individual items** (Salesforce Classic, the default there): share each message with the Share button.[^s3]
- **Org-wide**: set the org-wide default to public; Salesforce does not recommend this for most orgs.[^s3]

## Limits and gotchas

- A message is capped at 4,000 characters, so long knowledge answers belong in articles or templates instead.[^s3]
- Folder sharing overrides item-level sharing, and once folders are enabled the Classic item-level settings are ignored.[^s3]
- A message not placed in a folder is visible only to its owner, its creator and admins, which surprises teams who expect shared access.[^s3]
- The Folder field must be on the page layout for folder-based sharing to be usable.[^s3]
- The Portal and Internal channels aren't supported in Lightning Experience, so messages limited to them can't be inserted there.[^s3]

## When to use it (and when not)

Use quick text for short, reusable fragments a rep drops into a message they are still composing: an opening line, a closing, a policy sentence or a canned answer.[^s1] For a complete, formatted email with a subject line, use an **email template** instead. When the task is a sequence of steps, such as inserting text, updating a field and sending, use a **macro**, which can insert quick text as one of its instructions and runs from the utility bar.[^s1][^s3] Quick text is a snippet library for people composing messages; it is not a building block for text generated inside automation.

## Connections

Quick text belongs to **Service Cloud** and the wider family of point-and-click **process automation** productivity tools, and it is surfaced in the **Lightning Service Console** through navigation items **configured via App Manager**.[^s1][^s2] It is **consumed by macros**, whose Macro Builder can insert quick text, and by publisher **quick actions** such as Email and Log a Call, and by chat in the Service Console.[^s3] Authoring rights **depend on permission sets** granting object access.[^s2] It is an **alternative to email templates** for short fragments rather than whole messages, and a user-facing counterpart to **flow text templates**.[^s1]

## Sources

[^s1]: Trailhead, "Learn About Service Console Productivity Tools". https://trailhead.salesforce.com/content/learn/modules/service-cloud-agent-productivity/learn-about-service-console-productivity-tools (accessed 2026-12-04)
[^s2]: Trailhead, "Set Up Service Console Productivity Tools". https://trailhead.salesforce.com/content/learn/modules/service-cloud-agent-productivity/set-up-the-productivity-tools (accessed 2026-12-04)
[^s3]: Trailhead, "Create Macros and Quick Text to Reduce Clicks". https://trailhead.salesforce.com/content/learn/modules/service-cloud-agent-productivity/create-a-macro-and-quick-text (accessed 2026-12-04)
