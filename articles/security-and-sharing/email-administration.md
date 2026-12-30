---
id: kt:email-administration
type: Feature
title: Email Administration
aliases: [Email Administration settings, EmailAdministrationSettings, EmailAdministration.settings, Salesforce email deliverability settings, Deliverability page]
domain: security-and-sharing
summary: >-
  The group of org-wide Setup pages (Deliverability, Email Relays, DKIM Keys, Organization-Wide Addresses, Compliance
  BCC and related settings) that control whether and how Salesforce sends outbound email, stored in metadata as the
  EmailAdministrationSettings settings type.
release: "Winter '27"
status: current
exam_checked: 2026-12-30
broader: [kt:salesforce-platform]
related: [kt:email-alerts, kt:email-templates, kt:send-email-action, kt:apex-email-services, kt:sandbox-types]
relations:
  - {predicate: hasPart, object: kt:organization-wide-email-addresses}
  - {predicate: hasPart, object: kt:dkim-keys}
  - {predicate: hasPart, object: kt:email-relay}
  - {predicate: hasPart, object: kt:email-domain-verification}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: integratesWith, object: kt:sender-policy-framework}
sources:
  - id: s1
    title: "Guidelines for Configuring Deliverability Settings for Emails Sent from Salesforce"
    publisher: Salesforce Help
    url: "https://help.salesforce.com/s/articleView?id=sf.emailadmin_deliverability.htm&type=5&language=en_US"
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Set Up Email Relay"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "EmailAdministrationSettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_emailadministrationsettings.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "SPF and DKIM Alignment Fails in Salesforce Email Delivery"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000381292
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Why Emails Sent from Salesforce Are Rejected or Marked as Spam and How SPF and DKIM Fix It"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005224850
    type: official-docs
    accessed: 2026-12-03
  - id: s6
    title: "Remove noreply@salesforce.com or 'Sent on Behalf of' from Salesforce Outgoing Emails"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000167022
    type: official-docs
    accessed: 2026-12-03
created: 2026-12-03
---

# Email Administration

**Email Administration** is the Setup area where an admin decides whether a Salesforce org may send email at all, which servers and domains that mail travels through, and how it authenticates to receiving mail systems. In Lightning Experience its pages sit under Setup's Email section (for example **Deliverability**, **Email Relays** and **DKIM Keys**); Salesforce Classic still labels the menu "Email Administration".[^s1][^s4] The deliverability and security options are available in both interfaces and in every edition except Database.[^s1] Most of the org-level checkboxes are deployable as the `EmailAdministrationSettings` metadata type, introduced in API version 47.0 and stored in the `settings` directory.[^s3]

## How it works

The **Deliverability** page holds the master switch, *Access to Send Email*, which has three levels:[^s1]

- **No access** blocks outbound email to and from users, though password-reset messages still go out.[^s1]
- **System email only** allows only automatically generated mail such as new-user and password-reset emails.[^s1]
- **All email** allows every type of outbound email, including alerts, templates and user-sent mail.[^s1]

New sandboxes start at *System email only*, which keeps test orgs from emailing real customers until an admin opens the gate deliberately.[^s1]

The same page configures **bounce management**: hard-bounced addresses get an alert icon on the record, users cannot email that address again until it is fixed or confirmed, and bounces go to Salesforce rather than the sender's inbox, surfacing in the Bounced Contacts and Bounced Leads reports.[^s1] It also sets the outbound **TLS** policy (Off, Preferred as the default, Required, Preferred Verify or Required Verify), and any non-default policy can be scoped to a comma-separated list of recipient domains.[^s1] In metadata, the matching switches include `enableHandleBouncedEmails`, `enableResendBouncedEmails`, `enableRestrictTlsToDomains`, `enableComplianceBcc` (copy every outbound email to an archive address) and `sendTextOnlySystemEmails`.[^s3]

**Email Relays** route Salesforce-generated mail through the company's own SMTP server. Each relay needs a host, one of the supported ports (25, 587, 10025 or 11025), a TLS setting and optional SMTP authentication (PLAIN or LOGIN), and it only carries mail that matches an **email domain filter**; mail that matches no filter leaves through Salesforce's own servers.[^s2] Creating a relay requires the Email Administration, Customize Application and View Setup permissions.[^s2]

## Limits and gotchas

- **Legacy compliance options now hurt deliverability.** Bounce management and *Email Security Compliance* rewrite the envelope sender to a Salesforce VERP address, which breaks SPF alignment for DMARC.[^s4]
- **SPF plus DKIM is now the recommended path.** Gmail and other major receivers expect authenticated mail, so Salesforce advises publishing SPF and DKIM for the sending domain and then turning those two legacy options off.[^s5]
- **DKIM must match the From domain.** Alignment fails when the DKIM key's Domain field differs from the domain in the From header.[^s4]
- **Sender ID compliance shows "on behalf of".** With it enabled, Salesforce puts a no-reply salesforce.com address in the Sender field, so some clients display "sent on behalf of".[^s6]
- **Relays depend on DNS and your mail team.** TLS verification needs an MX or A record (not a CNAME), and the relay must be allowed to send if bounce or compliance handling stays on.[^s2]

## When to use it

Treat Email Administration as part of every go-live and sandbox-refresh checklist: confirm the access level, publish DKIM and SPF for every From domain before switching to *All email*, and add a relay only when policy requires mail to pass through corporate gateways for archiving or data-loss prevention.[^s1][^s2][^s5] Deploying `EmailAdministrationSettings` through source control keeps these switches consistent between orgs.[^s3]

## Connections

Email Administration is a configuration area of the `kt:salesforce-platform` and is deployed through the `kt:metadata-api` as a settings type.[^s3] Its parts include `kt:organization-wide-email-addresses`, `kt:dkim-keys`, `kt:email-relay` and `kt:email-domain-verification`, and it works alongside `kt:sender-policy-framework` records that the domain owner publishes in DNS.[^s2][^s4][^s5] Its access level and bounce settings decide whether `kt:email-alerts`, `kt:send-email-action` in Flow, `kt:email-templates` and Apex outbound mail actually reach recipients, and the sandbox default ties it to `kt:sandbox-types`.[^s1]

## Sources

[^s1]: Salesforce Help, "Guidelines for Configuring Deliverability Settings for Emails Sent from Salesforce". https://help.salesforce.com/s/articleView?id=sf.emailadmin_deliverability.htm&type=5&language=en_US (accessed 2026-12-03)
[^s2]: Salesforce Help, "Set Up Email Relay". https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm (accessed 2026-12-03)
[^s3]: Salesforce Developers, "EmailAdministrationSettings", Metadata API Developer Guide (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_emailadministrationsettings.htm (accessed 2026-12-03)
[^s4]: Salesforce Help, "SPF and DKIM Alignment Fails in Salesforce Email Delivery". https://help.salesforce.com/apex/HTViewSolution?id=000381292 (accessed 2026-12-03)
[^s5]: Salesforce Help, "Why Emails Sent from Salesforce Are Rejected or Marked as Spam and How SPF and DKIM Fix It". https://help.salesforce.com/apex/HTViewSolution?id=005224850 (accessed 2026-12-03)
[^s6]: Salesforce Help, "Remove noreply@salesforce.com or 'Sent on Behalf of' from Salesforce Outgoing Emails". https://help.salesforce.com/apex/HTViewSolution?id=000167022 (accessed 2026-12-03)
