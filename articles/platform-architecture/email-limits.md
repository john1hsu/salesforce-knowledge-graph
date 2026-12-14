---
id: kt:email-limits
type: Limit
title: Email Limits
aliases: [Salesforce email limits, daily single email limit, Maximum Single Email Message Recipients Per Day, daily mass email limit, daily workflow email limit, SINGLE_EMAIL_LIMIT_EXCEEDED]
domain: platform-architecture
summary: >-
  The org-level daily allocations that cap outbound email from Salesforce: the single email limit for Apex and API
  sends, the mass and list email limit, and the workflow email allocation for email alerts, each counted per GMT day.
release: "Winter '27"
status: current
broader: [kt:governor-limits, kt:email-administration]
related: [kt:email-alerts, kt:send-email-action, kt:email-templates, kt:approval-processes, kt:record-triggered-flow]
relations:
  - {predicate: contrastsWith, object: kt:api-request-limits}
  - {predicate: contrastsWith, object: kt:daily-asynchronous-apex-execution-limit}
sources:
  - id: s1
    title: "Overview of Salesforce Email Limit Types"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000386730&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Daily Allocations for Email Alerts"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.workflow_limits_email.htm&type=5
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "Mass Email Limitations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&amp=&id=sales.limitations_email_mass.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "SingleEmailMessage Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-classes-email-outbound-single.html
    type: official-docs
    accessed: 2026-12-14
created: 2026-12-14
---

# Email Limits

Email limits are the daily allocations Salesforce applies to outbound email from an org. They are not per-transaction governor limits; they are org-wide budgets that protect the shared mail infrastructure and the sender reputation of the platform. Salesforce groups them into four kinds: the maximum single email message recipients per day, the daily mass email limit, the maximum number of workflow emails per day, and individual emails sent from records.[^s1] The limits apply in both Salesforce Classic and Lightning Experience, and system emails such as password resets and welcome messages count against none of them.[^s1]

## The four limit types

- **Single email limit**: covers mail sent through a single email message call from Apex or the APIs, counting external addresses and user email addresses.[^s1]
- **Mass and list email**: covers Mass Email Contacts/Leads and Send List Email; licensed orgs can reach 5,000 external addresses per org per day.[^s1][^s3]
- **Workflow email**: covers email alerts fired by workflow rules, approval processes, flows and the REST API, with a per-license allocation.[^s1][^s2]
- **Individual email from records**: single emails sent directly from Contact, Lead, Person Account or User record pages are not limited.[^s1]

For API and Apex single email, the cap is also 5,000 external email addresses per day, while email sent from the user interface to internal users, including portal users, is unlimited.[^s3] Developer Edition and trial orgs have much stricter allowances: mass and list email is limited to 10 external recipients per org per day.[^s3]

## Which sends count where

What counts toward the single email limit depends on when the org was created. In orgs created in Spring '19 or later, the daily limit also includes email alerts, simple email actions, Send Email actions and REST API sends; in older orgs only Apex and the non-REST Salesforce APIs count.[^s1] Flows count only toward the workflow allocation unless they send to an external address.[^s1] An email alert addressed to both an internal user and an external address still consumes the limit.[^s1]

Duplicates are not collapsed. The single, mass and list email limits count an address every time it appears, so an address listed ten times uses ten units.[^s3] Mass and list email can only target Contacts, Person Accounts, Leads and internal users, and cannot use Visualforce email templates.[^s3]

## Workflow email allocation

The email alert allocation is 1,000 emails per standard user license, with an org-wide ceiling of 2,000,000; Developer Edition and trial orgs get 15 per day.[^s2] The day runs from midnight to midnight GMT, the same day boundary used for mass email.[^s2][^s3] Approval notifications, task, lead and case assignment notifications, case escalation notifications and Salesforce Sites usage alerts are excluded.[^s2] When the allocation runs out, queued alert emails for that day are dropped rather than retried later, only the email action of a workflow rule is blocked, approval-related email actions are blocked too, and the failure is written to the debug log.[^s2] For a newly counted email type that cannot be sent, Salesforce notifies the administrator by email.[^s1]

## Apex and API details

Each `SingleEmailMessage` can address at most 150 recipients across `toAddresses`, `ccAddresses` and `bccAddresses`, and all of them count against the limit for email sent with Apex or the API.[^s4] Each of those fields holds up to 4,000 bytes, attachments may total at most 10 MB, and every message needs at least one recipient or a `targetObjectId`.[^s4] Apex sends also require domain-level and user-level email verification, and BCC fails when org-wide BCC compliance is enabled.[^s4]

## Gotchas and design guidance

- Bulk automation spends the same daily budget as everything else: email alerts from flows, approvals and the REST API all draw on the workflow allocation.[^s1][^s2]
- Because unsent workflow email is discarded at the day boundary, failed notifications need their own retry or logging path.[^s2]
- Developer Edition and trial orgs cap email far below licensed orgs, so volume tests there do not reflect production behavior.[^s2][^s3]
- Listing the same address several times, or adding many cc and bcc recipients, uses up the limit faster than the message count suggests.[^s3][^s4]

## Connections

This node sits under `kt:governor-limits` as one of the platform's resource budgets, and under `kt:email-administration`, where deliverability and sending settings are managed.[^s1] The workflow allocation governs `kt:email-alerts` used in `kt:approval-processes` and `kt:record-triggered-flow`, while `kt:send-email-action` and Apex `SingleEmailMessage` draw on the single email limit.[^s1][^s2][^s4] `kt:email-templates` supply the content for both paths, with the Visualforce template restriction for mass email.[^s3] It contrasts with `kt:api-request-limits` and `kt:daily-asynchronous-apex-execution-limit`, which are separate daily allocations that do not include email volume.[^s1]

## Sources
[^s1]: Salesforce Help, "Overview of Salesforce Email Limit Types". https://help.salesforce.com/s/articleView?id=000386730&language=en_US&type=1 (accessed 2026-12-14)
[^s2]: Salesforce Help, "Daily Allocations for Email Alerts". https://help.salesforce.com/s/articleView?id=platform.workflow_limits_email.htm&type=5 (accessed 2026-12-14)
[^s3]: Salesforce Help, "Mass Email Limitations". https://help.salesforce.com/s/articleView?language=en_US&amp=&id=sales.limitations_email_mass.htm&amp=&type=5 (accessed 2026-12-14)
[^s4]: Salesforce Developers, "SingleEmailMessage Class (Apex Reference Guide)". https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-classes-email-outbound-single.html (accessed 2026-12-14)
