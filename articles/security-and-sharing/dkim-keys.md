---
id: kt:dkim-keys
type: SecurityControl
title: DKIM Keys
aliases: [DKIM key, Salesforce DKIM, DomainKeys Identified Mail keys, DKIM signing in Salesforce, EmailDomainKey]
domain: security-and-sharing
summary: >-
  Setup records that let Salesforce cryptographically sign outbound email for a customer-owned domain using
  DomainKeys Identified Mail, published through two Salesforce-generated CNAME records, rotated automatically,
  and now the recommended way to satisfy Salesforce's email-sending domain verification requirement.
release: "Winter '27"
exam_checked: 2027-01-01
status: current
broader: [kt:email-administration, kt:certificate-and-key-management]
related: [kt:organization-wide-email-addresses, kt:email-alerts, kt:send-email-action, kt:sandbox-types, kt:apex-email-services]
relations:
  - {predicate: implements, object: kt:domainkeys-identified-mail}
  - {predicate: alternativeTo, object: kt:email-domain-verification}
  - {predicate: consumedBy, object: kt:organization-wide-email-addresses}
  - {predicate: mitigates, object: kt:email-spoofing}
  - {predicate: contrastsWith, object: kt:sender-policy-framework}
sources:
  - id: s1
    title: "Best practices to setup DKIM"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000381186
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Unable to Activate the DKIM Keys in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000391930
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Salesforce SPF and DKIM FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000389240
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Spring '26 Email-Sending Domain Verification Requirement"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005316090
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "RFC 6376: DomainKeys Identified Mail (DKIM) Signatures"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc6376
    type: standards-body
    accessed: 2026-12-03
  - id: s6
    title: "Salesforce's New Email Domain Verification Explained"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforces-new-email-domain-verification-explained/
    type: community
    accessed: 2026-12-03
created: 2026-12-03
---

# DKIM Keys

**DKIM Keys** is the Setup feature that lets Salesforce sign the email it sends on your behalf with DomainKeys Identified Mail, so receiving servers can confirm that a message claiming to come from your domain was authorised by that domain and was not altered in transit. DKIM itself is an IETF Internet Standard (RFC 6376, STD 76, published September 2011), in which a domain owner takes some responsibility for a message by attaching a signature that receivers check against a public key published in DNS.[^s5] In Salesforce, admins create keys under **Setup > DKIM Keys**, and the same records can be created through the API using the `EmailDomainKey` object.[^s1][^s2]

## How it works

The standard splits a domain's key space into **selectors**, so a domain can publish several public keys at once and swap them routinely: publish the new key, start signing with it, then retire the old one.[^s5] A signature only asserts that the signed content has not changed since signing; it says nothing else about whether the message is trustworthy, and a failed check does not by itself oblige the receiver to reject the mail.[^s5]

Salesforce wraps this in a managed-rotation model:

- When you create a key, Salesforce hosts the key material and shows a **CNAME** and an **Alternate CNAME** that you publish in your own DNS, pointing a selector under `_domainkey` at a Salesforce `custdkim` host.[^s2][^s1]
- Behind those CNAMEs Salesforce publishes primary and alternate TXT records that hold the public keys; a lookup returns the TXT value only for the active key.[^s2][^s1]
- The **Activate** button stays greyed out until Salesforce can resolve both CNAME records correctly, and only one key is active at a time for signing.[^s1][^s3]
- Salesforce rotates keys every 30 days; activating a key creates a secondary, inactive key for the next rotation, and no admin action is needed.[^s3]
- Outbound SMTP servers sign each message with a private key held locally; canonicalization is fixed at relaxed headers and simple body, and can't be changed.[^s3][^s1]

Enter the actual email domain (not the My Domain name) when creating the key.[^s1] Salesforce Ben's walkthrough adds that a 2048-bit key is recommended, that a selector may be up to 62 letters, digits and hyphens, that the domain can't be edited after saving, and that a domain match pattern decides which sender addresses use the key.[^s6]

## Domain verification and why DKIM now matters

Since the Spring '26 email-sending domain verification requirement, Salesforce fails delivery of email whose sending domain is not verified either by an **active DKIM key** or by a verified entry in **Authorized Email Domains**; Salesforce lists DKIM as the recommended option.[^s4] Enforcement was phased: new and non-allowlisted domains first, after Spring '26 patch 11, and allowlisted domains from June 29, 2026, with monitored enforcement running to July 27, 2026.[^s4] Blocked messages show `550 5.7.1 Delivery not authorized, message discarded` in email logs.[^s4] Exceptions include Marketing Cloud, the Gmail and Office 365 integrations, Einstein Activity Capture, and addresses ending in gmail.com, hotmail.com or outlook.com.[^s4] Salesforce Ben notes that verification by DKIM is preferred because it also signs outbound mail rather than only proving ownership.[^s6]

## Limits and gotchas

- Two keys can't share one selector for the same domain; such keys can be created but never activated, so use unique selectors.[^s1]
- Keys can't be imported between orgs; after a sandbox refresh, recreate the keys and republish the CNAMEs.[^s1]
- CNAMEs often fail to resolve when a DNS provider proxies them (Cloudflare's Proxied setting is the usual example) or when the name also carries other records.[^s2]
- Activation problems are usually DNS-side: check each CNAME with a tool such as `dig` and confirm it resolves to the Salesforce value before expecting Activate to light up.[^s2]
- Enabling Bounce Management or Email Security Compliance switches the return path to a VERP address, which can break SPF or DKIM alignment for DMARC.[^s3]
- Salesforce says adding its IP addresses to your SPF record is possible but not recommended, which leaves DKIM as the more robust authentication path.[^s3]

## When to use it (and when not)

Create a DKIM key for every custom domain your org sends from, including the domains behind org-wide addresses, email alerts and Flow or Apex email; it both verifies the domain under the Spring '26 rule and improves DMARC alignment.[^s4][^s3] An Authorized Email Domain entry is the lighter option when you only need to prove ownership, for example for a domain that sends rarely.[^s4] Addresses on public mailbox domains such as gmail.com are exempt from the rule, so no key is needed for them.[^s4]

## Connections

DKIM Keys sit under `kt:email-administration` and alongside `kt:certificate-and-key-management`, since both manage cryptographic keys from Setup.[^s1] The feature **implements** `kt:domainkeys-identified-mail` (RFC 6376) and **mitigates** `kt:email-spoofing` by letting receivers verify the signing domain.[^s5] It is an **alternative to** `kt:email-domain-verification` through Authorized Email Domains for meeting the sending-domain rule, and it **contrasts with** `kt:sender-policy-framework`, which authorises sending servers rather than signing content.[^s4][^s3] Senders configured as `kt:organization-wide-email-addresses`, and mail from `kt:email-alerts` and the `kt:send-email-action`, depend on a verified, signed domain to be delivered.[^s4] Keys must be recreated after refreshing any of the `kt:sandbox-types`.[^s1] DKIM Keys govern outbound signing by Salesforce's mail servers, the counterpart to inbound processing in `kt:apex-email-services`.[^s3]

## Sources

[^s1]: Salesforce Help, "Best practices to setup DKIM". https://help.salesforce.com/apex/HTViewSolution?id=000381186 (accessed 2026-12-03)
[^s2]: Salesforce Help, "Unable to Activate the DKIM Keys in Salesforce". https://help.salesforce.com/apex/HTViewSolution?id=000391930 (accessed 2026-12-03)
[^s3]: Salesforce Help, "Salesforce SPF and DKIM FAQ". https://help.salesforce.com/apex/HTViewSolution?id=000389240 (accessed 2026-12-03)
[^s4]: Salesforce Help, "Spring '26 Email-Sending Domain Verification Requirement". https://help.salesforce.com/apex/HTViewSolution?id=005316090 (accessed 2026-12-03)
[^s5]: IETF, "RFC 6376: DomainKeys Identified Mail (DKIM) Signatures". https://www.rfc-editor.org/rfc/rfc6376 (accessed 2026-12-03)
[^s6]: Salesforce Ben, "Salesforce's New Email Domain Verification Explained". https://www.salesforceben.com/salesforces-new-email-domain-verification-explained/ (accessed 2026-12-03)
