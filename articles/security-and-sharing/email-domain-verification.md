---
id: kt:email-domain-verification
type: SecurityControl
title: Email Domain Verification
aliases: [Authorized Email Domains, AuthorizedEmailDomain, email-sending domain verification requirement, Salesforce email domain verification, verified email domains]
domain: security-and-sharing
summary: >-
  Salesforce's requirement, enforced from Spring '26, that the domain of every From address used for
  Salesforce-sent email be proven to belong to the org, either by an active DKIM key or by a DNS TXT record
  registered as an Authorized Email Domain; mail from unverified domains is blocked or discarded.
release: "Winter '27"
status: current
broader: [kt:email-administration]
related: [kt:organization-wide-email-addresses, kt:email-alerts, kt:send-email-action, kt:experience-cloud, kt:tooling-api]
relations:
  - {predicate: alternativeTo, object: kt:dkim-keys}
  - {predicate: mitigates, object: kt:email-spoofing}
  - {predicate: configuredVia, object: kt:tooling-api}
  - {predicate: consumedBy, object: kt:organization-wide-email-addresses}
  - {predicate: contrastsWith, object: kt:sender-policy-framework}
sources:
  - id: s1
    title: "Spring '26 Email-Sending Domain Verification Requirement"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005316090
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "AuthorizedEmailDomain (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-authorizedemaildomain.html
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "The Salesforce Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-12-03
  - id: s4
    title: "Salesforce's New Email Domain Verification Explained"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforces-new-email-domain-verification-explained/
    type: community
    accessed: 2026-12-03
created: 2026-12-03
---

# Email Domain Verification

**Email Domain Verification** is the control that makes Salesforce refuse to send email from a domain the org has not proven it owns. Under the requirement introduced with Spring '26, delivery fails for Salesforce-sent mail when the part of the From address after the @ is not verified, and the domain check is layered on top of the older per-address verification, which still applies.[^s1] An org satisfies it in one of two ways: an active key under **Setup > DKIM Keys**, or a verified entry under **Setup > Authorized Email Domains**. Only one of the two is needed per domain, and Salesforce recommends DKIM because it also improves sender reputation.[^s1][^s4]

## How it works

The Authorized Email Domains route is a DNS ownership challenge. An admin adds the domain, Salesforce generates a verification code, the domain owner publishes it as a TXT record, and the admin then switches on domain-ownership verification for the entry.[^s4][^s2] Behind the Setup page sits the Tooling API object `AuthorizedEmailDomain`, available since API version 64.0, which supports create, query, update, upsert and delete and requires the Email Administration permission to create or change records.[^s2]

The API flow mirrors the UI:

- Create the record with `DomainName` set and `IsDomainOwnershipVerified` false; the code takes the form of the 15-character org ID, an equals sign, and the record ID.[^s2]
- Publish that code as a TXT record on the domain, with or without an `_sfdv.` prefix, and allow up to 48 hours for DNS propagation.[^s2]
- Set `IsDomainOwnershipVerified` to true to start the check; if Salesforce can't find the record, the flag reverts to false and an error is returned.[^s2]
- Later fields include `IsUsedForE360DynamicReplyDomain` (API 67.0) and `IsEmailChangeVerfRqr` (API 68.0, the Winter '27 version).[^s2][^s3]

The DKIM route proves ownership differently: the admin publishes Salesforce-generated CNAME records for a selector and activates the key, after which Salesforce signs outbound mail for that domain.[^s4] Patch changes in Spring '26 also extended DKIM signing to the Reply-To header, added a domain-status check to the Deliverability page, and introduced an `<orgid>._sfdv.<domain>` TXT location for partner-hosted orgs.[^s1]

## Rollout and enforcement

Salesforce built an allowlist from domains each org had used between January 7 and February 25, 2026 (January 25 to February 25 for Government Cloud). Shortly after Spring '26 patch 11, verification became mandatory for new sending domains and for existing ones not on the list. Enforcement for allowlisted domains followed in a phased window from June 29 to July 27, 2026.[^s1] Third-party coverage written earlier in the year reported different, earlier dates, so the Help article is the authoritative timeline.[^s4][^s1]

## Limits and gotchas

- In the email composer an unverified domain is blocked with an "unauthorized domain" error, but Apex, Flow and alerts can fail with no UI message.[^s1]
- Admins should search email logs for the 550 5.7.1 "Delivery not authorized, message discarded" bounce to find silent failures.[^s1][^s4]
- From-address dropdowns only show verified domains, so an unverified org-wide address quietly disappears from users' choices.[^s1]
- Experience Cloud sender addresses can no longer be set through the Network Metadata API `emailSenderAddress` field; updates there are ignored, so set the sender from the site's Administration workspace.[^s1]
- Exempt senders include Marketing Cloud, the Gmail and Outlook integrations, Einstein Activity Capture, and public addresses such as gmail.com, hotmail.com and outlook.com.[^s1][^s4]

## When to use it (and when not)

For a domain you control, DKIM is the better option: it verifies ownership and signs mail in one step.[^s1] Authorized Email Domains suits a domain where you can add a TXT record but don't want Salesforce to sign mail, or where your mail team manages DKIM elsewhere.[^s4] If neither is possible, such as a public mailbox domain or an Experience Cloud site user, a Deliverability setting called "Use a substitute email address for unverified domains" (added in April 2026) sends from an address under `sfcustomeremail.com` instead, as long as the individual address is verified.[^s1] In scratch orgs, the `enableSubstituteFromAddress` email-authorization setting lets Apex tests send from unverified domains.[^s3]

## Connections

Email Domain Verification is part of `kt:email-administration` and is an **alternative to** `kt:dkim-keys`: either one satisfies the requirement.[^s1] It is **configured via** the `kt:tooling-api` through the `AuthorizedEmailDomain` object.[^s2] It gates every sender in `kt:organization-wide-email-addresses`, and therefore the mail sent by `kt:email-alerts`, the Flow `kt:send-email-action` and `kt:experience-cloud` sites.[^s1] Like DKIM, it **mitigates** `kt:email-spoofing` by stopping an org from sending as a domain it doesn't own.[^s1] It **contrasts with** `kt:sender-policy-framework`, which the domain owner publishes to authorise sending servers, while this control proves to Salesforce that the org owns the domain.[^s4][^s1]

## Sources

[^s1]: Salesforce Help, "Spring '26 Email-Sending Domain Verification Requirement". https://help.salesforce.com/apex/HTViewSolution?id=005316090 (accessed 2026-12-03)
[^s2]: Salesforce Developers, "AuthorizedEmailDomain", Tooling API Developer Guide. https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-authorizedemaildomain.html (accessed 2026-12-03)
[^s3]: Salesforce Developers Blog (Mohith Shrivastava), "The Salesforce Developer's Guide to the Winter '27 Release". https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-12-03)
[^s4]: Salesforce Ben (Mariel Domingo), "Salesforce's New Email Domain Verification Explained". https://www.salesforceben.com/salesforces-new-email-domain-verification-explained/ (accessed 2026-12-03)
