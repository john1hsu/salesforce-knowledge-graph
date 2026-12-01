---
id: kt:organization-wide-email-addresses
type: Feature
title: Organization-Wide Email Addresses
aliases: [org-wide email address, org-wide email addresses, OWEA, OrgWideEmailAddress, default no-reply address]
domain: security-and-sharing
summary: >-
  Shared, verified sender addresses (the OrgWideEmailAddress object) that let users, automation and Apex send
  Salesforce email as a team or department instead of an individual user, with access limited by profile or
  permission set and one address optionally designated as the org's default no-reply sender.
release: "Winter '27"
status: current
broader: [kt:email-administration]
related: [kt:guest-user-record-access, kt:experience-cloud, kt:service-cloud, kt:sandbox-types, kt:email-templates]
relations:
  - {predicate: consumedBy, object: kt:email-alerts}
  - {predicate: consumedBy, object: kt:send-email-action}
  - {predicate: configuredVia, object: kt:profiles}
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: dependsOn, object: kt:email-domain-verification}
  - {predicate: dependsOn, object: kt:dkim-keys}
sources:
  - id: s1
    title: "Organization-Wide Email Addresses"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewHelpDoc?id=orgwide_email.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "OrgWideEmailAddress (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_orgwideemailaddress.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "SingleEmailMessage Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_classes_email_outbound_single.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Org-Wide Email Addresses in Salesforce – Why Do I Need Them?"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/org-wide-email-addresses-what-are-they-and-why-do-i-need-them/
    type: community
    accessed: 2026-12-01
  - id: s5
    title: "How Salesforce Admins Can Override Default System Email Addresses"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/how-salesforce-admins-can-override-default-system-email-addresses/
    type: community
    accessed: 2026-12-01
  - id: s6
    title: "Salesforce's New Email Domain Verification Explained"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforces-new-email-domain-verification-explained/
    type: community
    accessed: 2026-12-01
created: 2026-12-01
---

# Organization-Wide Email Addresses

An **organization-wide email address** is a shared sender identity that lets people and processes send Salesforce
email on behalf of a team or department (support, renewals, a no-reply mailbox) rather than from an individual
user's address. When sending, a user who has access can choose the org-wide address as the From address instead of
their own, and replies go to that shared address.[^s1][^s4] The feature is available in all editions, in both
Lightning Experience and Salesforce Classic.[^s1] In the API each address is a record of the `OrgWideEmailAddress`
object, introduced in API version 16.0.[^s2]

Although it is set up under email administration, it is fundamentally an access-control feature: it decides *who*
(which profiles or permission sets) may send *as* a shared identity, and it must be verified before Salesforce will
use it.[^s1][^s5]

## How it works

An admin adds the address in Setup (Organization-Wide Email Addresses → Add), enters a display name and the email
alias, chooses a purpose and, for user-selectable addresses, picks the profiles allowed to use it. Salesforce then
sends a verification link to the alias; the address is usable only after someone with access to that mailbox
clicks it.[^s4][^s5] The `OrgWideEmailAddress` object exposes the same configuration:[^s2]

- **Address** and **DisplayName**: the email alias and the sender name recipients see.[^s2]
- **IsAllowAllProfiles**: when true, every profile can use the address; when false (the default), only the profiles specified for it can send from it.[^s2]
- **Purpose** (API 51.0+): `UserSelection`, `DefaultNoreply` or `UserSelectionAndDefaultNoReply`.[^s2]
- **IsVerified** (API 58.0+): a read-only flag showing whether the owner has verified the address.[^s2]

Only authenticated users with the View Setup and Configuration permission can access the object through the API.[^s2]

The **default no-reply** purpose designates the address Salesforce uses for system mail where no reply is
expected; users can't pick that address themselves unless the combined purpose is chosen.[^s1][^s2] Service Cloud
uses it, for example, when **Send Case Notifications from System Address** is enabled, covering notifications such
as new comments, ownership changes and escalations.[^s4][^s5]

## Where it is used

Org-wide addresses can be the sender of email alerts, of the Flow Send Email action, and of emails users compose
in the email composer.[^s5] In Apex, a developer queries the address's ID rather than hard-coding it and passes it
to `setOrgWideEmailAddressId` on a `Messaging.SingleEmailMessage`.[^s3][^s2] Other Setup areas that accept an
org-wide sender include report and dashboard subscription settings, the Automated Process user and Classic approval
request sender in Process Automation Settings, Chatter email settings, and Experience Cloud site emails.[^s5]

## Limits and gotchas

- **Verification is mandatory.** Apex email needs domain-level and user-level verification, and delivery fails if any verification is incomplete.[^s3] Salesforce Ben reports new addresses can take from 30 minutes to several days to become usable.[^s4]
- **Guest users** sending email from Apex must use a verified org-wide address as the sender, or the emails are blocked.[^s3] An unverified Experience Cloud guest-user address silently prevents email from being sent.[^s5]
- **Display name clash:** the address's DisplayName can't be applied when `setSenderDisplayName` is already set on the message.[^s3]
- **Domain verification:** Salesforce Ben reports that from Spring '26 mail must come from a verified sending domain (an active DKIM key or a verified authorized email domain), even when the org-wide address itself is verified; public domains such as gmail.com are exempt.[^s6]
- **Not deployable:** addresses aren't moved by deployments, though a new or refreshed sandbox copies them from its source org, so production must be configured by hand.[^s5]
- Messages sent through `SingleEmailMessage` still count against the org's daily single email limit, whatever the sender.[^s3]

## When to use it (and when not)

Use an org-wide address whenever a message represents a team or a system process rather than a person: support
replies, renewal reminders, scheduled reports and automated notifications. It keeps replies in a monitored shared
mailbox and avoids notifications appearing to come from whichever admin built the automation.[^s4][^s5] For a
one-to-one sales email where the rep's own identity matters, the user's own address remains the right sender.[^s1]
Restrict each user-selectable address to the profiles or permission sets of the team that owns it, rather than
allowing all profiles, so other users can't impersonate that team.[^s2][^s4]

## Connections

The feature is part of **email administration**, alongside sender authentication. It **depends on email domain
verification** and **DKIM keys** for custom domains under the Spring '26 sending rules.[^s6] Access is **configured
via profiles** and **permission sets**.[^s2][^s5] It is **consumed by email alerts** and the **Send Email action**
in Flow, both of which can name an org-wide sender, and it can supply the sender for messages built from **email
templates**.[^s5] It matters for **guest user** access in **Experience Cloud** sites, where a verified address is
required for guest email.[^s3][^s5] **Service Cloud** case notifications use the default no-reply address, and
**sandbox** creation and refresh copy the addresses from the source org.[^s4][^s5]

## Sources
[^s1]: Salesforce Help, "Organization-Wide Email Addresses". https://help.salesforce.com/HTViewHelpDoc?id=orgwide_email.htm (accessed 2026-12-01)
[^s2]: Salesforce Developers, "OrgWideEmailAddress (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_orgwideemailaddress.htm (accessed 2026-12-01)
[^s3]: Salesforce Developers, "SingleEmailMessage Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_classes_email_outbound_single.htm (accessed 2026-12-01)
[^s4]: Salesforce Ben (Stacy O'Leary), "Org-Wide Email Addresses in Salesforce – Why Do I Need Them?". https://www.salesforceben.com/org-wide-email-addresses-what-are-they-and-why-do-i-need-them/ (accessed 2026-12-01)
[^s5]: Salesforce Ben (Tom Bassett), "How Salesforce Admins Can Override Default System Email Addresses". https://www.salesforceben.com/how-salesforce-admins-can-override-default-system-email-addresses/ (accessed 2026-12-01)
[^s6]: Salesforce Ben (Mariel Domingo), "Salesforce's New Email Domain Verification Explained". https://www.salesforceben.com/salesforces-new-email-domain-verification-explained/ (accessed 2026-12-01)
