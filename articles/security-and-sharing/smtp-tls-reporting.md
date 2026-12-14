---
id: kt:smtp-tls-reporting
type: ExternalConcept
title: SMTP TLS Reporting (TLS-RPT)
aliases: [TLS-RPT, TLSRPT, RFC 8460, SMTP TLS reports]
domain: security-and-sharing
summary: >-
  An IETF standard (RFC 8460) that lets a receiving mail domain publish a DNS TXT record naming where sending
  servers should send daily JSON reports on successful and failed TLS sessions, so the domain can spot MTA-STS
  or DANE misconfigurations and downgrade attacks.
release: "Winter '27"
status: concept
broader: [kt:email-security]
related: [kt:mta-sts, kt:dane, kt:dmarc, kt:email-relay, kt:email-authentication]
relations:
  - {predicate: partOf, object: kt:email-security}
  - {predicate: dependsOn, object: kt:transport-layer-security}
  - {predicate: consumedBy, object: kt:mta-sts}
  - {predicate: consumedBy, object: kt:dane}
  - {predicate: contrastsWith, object: kt:dmarc}
sources:
  - id: s1
    title: "RFC 8460: SMTP TLS Reporting"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc8460.html
    type: standards-body
    accessed: 2026-12-14
  - id: s2
    title: "Using TLS Reporting (TLS-RPT) in your organisation"
    publisher: GOV.UK (Government Digital Service)
    url: https://www.gov.uk/government/publications/email-security-standards/using-tls-reporting-tls-rpt-in-your-organisation
    type: government
    accessed: 2026-12-14
  - id: s3
    title: "Set Up Email Relay"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm
    type: official-docs
    accessed: 2026-12-14
created: 2026-12-14
---

# SMTP TLS Reporting (TLS-RPT)

**SMTP TLS Reporting** (TLS-RPT) is an IETF Standards Track specification, published as RFC 8460 in September 2018 by authors from Google, Comcast, Oath and Microsoft, that gives a mail-receiving domain visibility into whether senders could reach it over encrypted, validated SMTP.[^s1] It is the feedback channel for the two transport-security policies, MTA-STS and DANE: those tell senders to require TLS, and TLS-RPT tells the receiving domain when that requirement failed and why.[^s1][^s2] It is an internet standard, not a Salesforce feature, but it matters to any organization whose mail flows through or into Salesforce.

## How it works

A domain opts in by publishing a single TXT record at `_smtp._tls.<domain>`. The record starts with `v=TLSRPTv1` and must contain a `rua` field listing one or more comma-separated destinations, each either a `mailto:` or an `https:` URI.[^s1] If more than one TXT record at that name starts with the version tag, senders treat the domain as having no TLS-RPT policy at all.[^s1] With several destinations, a sender may try each, and the report counts as delivered once any one accepts it.[^s1]

Sending systems aggregate what they saw and send one report per reporting period, which should be a full UTC day; the RFC suggests spreading delivery with a random delay of up to four hours.[^s1] Reports are JSON documents, optionally gzip-compressed, that name the policies the sender applied (`sts`, `tlsa`, or `no-policy-found`) and give a total successful session count and a total failure session count for each.[^s1] Failure details add the sending and receiving IPs, the receiving MX host name, a failed-session count and a result type.[^s1]

The RFC defines result types that separate attack symptoms from ordinary mistakes:[^s1]

- TLS negotiation: `starttls-not-supported`, `validation-failure`.[^s1]
- Certificates: `certificate-host-mismatch`, `certificate-expired`, `certificate-not-trusted`.[^s1]
- DANE: `tlsa-invalid`, `dnssec-invalid`, `dane-required`.[^s1]
- MTA-STS: `sts-policy-fetch-error`, `sts-policy-invalid`, `sts-webpki-invalid`.[^s1]

Transient problems such as TCP timeouts need not be reported.[^s1]

## Delivery rules and gotchas

- Emailed reports must be DKIM-signed by the reporting domain, and receivers must ignore reports that lack a valid signature.[^s1]
- A sending MTA must still deliver failure reports even when the TLS problems being reported affect the destination.[^s1]
- HTTPS destinations receive reports by POST, and submitters may ignore certificate errors when posting, so the endpoint should not trust content blindly.[^s1]
- Reports reveal details of the sender's TLS setup and can arrive in large volumes, so treat the `rua` mailbox as a data feed, not a person's inbox.[^s1]
- The UK government notes that reports start once senders see an MTA-STS policy in `testing` or `enforce` mode, roughly one aggregate per sending service per day.[^s2]

The UK guidance tells public bodies to publish the record with a TTL of 300 seconds and to point `rua` at the NCSC Mail Check service, which parses reports centrally.[^s2]

## Salesforce context

Salesforce's Email Relay setting controls TLS only for the hop from the org to the admin's relay host. Its options run from Off and Preferred (the default, opportunistic) through Required, Preferred Verify and Required Verify, where any certificate or name check failure ends the session undelivered.[^s3] Those settings protect one outbound connection, while TLS-RPT reports on inbound delivery to a domain from every sender; the Email Relay help page does not mention TLS-RPT.[^s3] A company that publishes an MTA-STS policy for the domain its Salesforce users send from and receive replies at should publish TLS-RPT first, so it learns about broken MX certificates in `testing` mode before switching to `enforce` drops mail.[^s1][^s2]

## Connections

`kt:smtp-tls-reporting` is **part of** `kt:email-security`, the reporting layer for encrypted mail transport.[^s1] It **depends on** `kt:transport-layer-security`, since every count it reports is a TLS session outcome.[^s1] It is **consumed by** `kt:mta-sts` and `kt:dane`, whose policy failures appear as dedicated result types and which are meant to be deployed with it.[^s1][^s2] It **contrasts with** `kt:dmarc`: both publish a `rua` address for aggregate reports, but DMARC reports on sender authentication, whereas TLS-RPT reports on transport encryption. It is **related** to `kt:email-authentication`, because emailed reports depend on DKIM signatures, and to `kt:email-relay`, where Salesforce admins set TLS strictness for outbound relay.[^s1][^s3]

## Sources

[^s1]: IETF / RFC Editor, "RFC 8460: SMTP TLS Reporting" (September 2018). https://rfc-editor.org/rfc/rfc8460.html (accessed 2026-12-14)
[^s2]: GOV.UK, "Using TLS Reporting (TLS-RPT) in your organisation" (updated 15 March 2021). https://www.gov.uk/government/publications/email-security-standards/using-tls-reporting-tls-rpt-in-your-organisation (accessed 2026-12-14)
[^s3]: Salesforce Help, "Set Up Email Relay". https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm (accessed 2026-12-14)
