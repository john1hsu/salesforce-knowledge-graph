---
id: kt:send-email-action
type: Feature
title: Send Email Action (Flow)
aliases: [Send Email action, Simple Email Actions, emailSimple, flow send email action, Send Email core action]
domain: automation
summary: >-
  The standard Flow action (API name emailSimple) that sends an email whose recipients, sender, subject, body,
  template, attachments and activity logging are supplied as inputs at run time, instead of being fixed in a
  reusable Setup definition like an email alert.
release: "Winter '27"
status: current
broader: [kt:process-automation]
related: [kt:screen-flow, kt:record-triggered-flow, kt:custom-notifications, kt:email-to-case]
relations:
  - {predicate: alternativeTo, object: kt:email-alerts}
  - {predicate: consumedBy, object: kt:flow-builder}
  - {predicate: queriedWith, object: kt:invocable-actions-api}
  - {predicate: dependsOn, object: kt:email-templates}
  - {predicate: dependsOn, object: kt:organization-wide-email-addresses}
  - {predicate: integratesWith, object: kt:activity-data-model}
sources:
  - id: s1
    title: "Simple Email Actions (Actions Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_email_simple.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "Data and Actions in Flows: Communicate Using the Action Element"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/it/content/learn/modules/data-and-actions-in-flows/communicate-with-users-flow
    type: official-learning
    accessed: 2026-12-01
  - id: s3
    title: "Build a Donor Email Flow for NPSP: Create a Preview Screen and Send Email Action"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/build-a-donor-email-flow-for-nonprofit-success-pack-npsp/create-a-preview-screen-and-send-email-action
    type: official-learning
    accessed: 2026-12-01
  - id: s4
    title: "How to Effectively Use the Send Email Action in Salesforce Flow: A Deep Dive"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/how-to-effectively-use-the-send-email-action-in-salesforce-flow-a-deep-dive/
    type: community
    accessed: 2026-12-01
created: 2026-12-01
---

# Send Email Action (Flow)

The **Send Email** action is the standard flow action for sending an email whose details are decided while the
flow runs. Where an email alert is a Setup record that fixes the template, recipients and sender in advance, the
Send Email action takes all of those as input values on the Action element, so each flow composes its own
message.[^s1][^s2] Under the hood it is the *simple email* standard action, exposed through REST at
`/services/data/vXX.X/actions/standard/emailSimple` and available since API version 32.0; several of its inputs
were added in later API versions.[^s1]

## How it works

In Flow Builder an admin adds an Action element, picks **Send Email**, and fills three groups of inputs:
recipients, sender and content.[^s3][^s4] A Trailhead project shows the typical screen-flow pattern: a text
template holds the formatted body, a screen previews it with a Display Text component, and the action then sends it
with the recipient address taken from a related contact's Email field and **Rich-Text Formatted Body** set to
True.[^s3] Text templates matter here because the Action element can't hold a long formatted message directly.[^s2]

The main inputs, as the Actions Developer Guide lists them:[^s1]

- **Recipients**: `recipientAddresses`, `ccAddresses` and `bccAddresses` accept a comma-delimited list or a text collection (each up to 4,000 bytes).[^s1]
- **Recipient ID**: `recipientId` names a lead or contact; it is mandatory when a template is used and identifies the person the email is logged to.[^s1]
- **Sender**: `senderType` is `CurrentUser` (the default), `DefaultWorkflowUser` or `OrgWideEmailAddress`, with `senderAddress` naming the org-wide address.[^s1]
- **Content**: either a subject and body (optionally rich text, with `useLineBreaks`) or an `emailTemplateId`, with `relatedRecordId` supplying merge fields from a non-recipient record.[^s1]
- **Attachments**: `attachmentId` (comma-delimited) or `attachmentIdCollection`, holding Document, ContentVersion or Attachment IDs.[^s1]
- **Logging and threading**: `logEmailOnSend` writes the email to the activity timeline, and threading tokens in the subject or body let Email-to-Case match replies.[^s1]

The action has no outputs.[^s1] According to Salesforce Ben, activity logging arrived in Summer '23, attachments in
Spring '25, and the recipient/sender/content grouping in Summer '25.[^s4]

## Limits and gotchas

- Recipients across the To, CC, BCC and recipient-ID inputs are capped at 150 combined per send.[^s1]
- Using a template or `logEmailOnSend` switches the API behind the action, so the send counts against the single email limit; otherwise it counts against the daily workflow email limit.[^s1]
- In schedule-triggered flows the only valid sender type is an organization-wide address, which must then be supplied.[^s1]
- Logging needs a `recipientId` or `relatedRecordId`, and a related record can't be the log target when the recipient is a lead.[^s1]
- Logging to a person requires emailing that person, so an email *about* a contact sent to someone else can't be logged to them without a workaround.[^s4]
- Salesforce Ben summarizes further documented considerations: user signatures aren't added, sends don't happen in rollback-mode debug runs, and total size including attachments tops out at 35 MB.[^s4]

## When to use it (and when not)

Trailhead still calls an email alert the recommended, most fully featured way to email from a flow, especially
where alerts already exist, and notes that email alerts are workflow *actions* that are not being retired with
workflow rules.[^s2] Reach for the Send Email action instead when recipients are computed, when the body is
assembled in the flow or typed by a user on a screen, or when you need attachments, CC/BCC lists or a one-off
message that doesn't justify a reusable Setup definition.[^s1][^s4] For in-app alerts rather than email, use
custom notifications or a Post to Chatter action.[^s2]

## Connections

The action is an **alternative to email alerts**: both are invoked from the Action element, but one is configured
per flow and the other once in Setup.[^s2][^s4] It is **consumed by Flow Builder** and can be **called through the
Invocable Actions API** as `emailSimple`.[^s1] It **depends on email templates** when sent in template mode and on
**organization-wide email addresses** for a fixed or scheduled-flow sender.[^s1] Logged sends land on the
**activity timeline**, and its threading tokens tie it to **Email-to-Case**.[^s1] It is most often used from
**screen flows** and **record-triggered flows**.[^s3][^s4]

## Sources
[^s1]: Salesforce Developers, "Simple Email Actions (Actions Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_email_simple.htm (accessed 2026-12-01)
[^s2]: Trailhead, "Data and Actions in Flows: Communicate Using the Action Element". https://trailhead.salesforce.com/it/content/learn/modules/data-and-actions-in-flows/communicate-with-users-flow (accessed 2026-12-01)
[^s3]: Trailhead, "Build a Donor Email Flow for NPSP: Create a Preview Screen and Send Email Action". https://trailhead.salesforce.com/content/learn/projects/build-a-donor-email-flow-for-nonprofit-success-pack-npsp/create-a-preview-screen-and-send-email-action (accessed 2026-12-01)
[^s4]: Salesforce Ben (Tim Combridge), "How to Effectively Use the Send Email Action in Salesforce Flow: A Deep Dive". https://www.salesforceben.com/how-to-effectively-use-the-send-email-action-in-salesforce-flow-a-deep-dive/ (accessed 2026-12-01)
