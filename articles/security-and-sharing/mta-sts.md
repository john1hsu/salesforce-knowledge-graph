---
id: kt:mta-sts
type: ExternalConcept
title: MTA-STS
aliases: [SMTP MTA Strict Transport Security, RFC 8461, mail transfer agent strict transport security]
domain: security-and-sharing
summary: >-
  An IETF standard (RFC 8461) that lets a receiving mail domain publish, through a DNS TXT record and an HTTPS-hosted
  policy file, that sending servers must deliver its mail only over TLS to listed MX hosts with valid certificates,
  closing the downgrade gap left by opportunistic STARTTLS.
release: "Winter '27"
status: concept
broader: [kt:email-security]
related: [kt:email-relay, kt:dane, kt:smtp-tls-reporting, kt:email-authentication]
relations:
  - {predicate: partOf, object: kt:email-security}
  - {predicate: dependsOn, object: kt:transport-layer-security}
  - {predicate: mitigates, object: kt:man-in-the-middle-attack}
  - {predicate: contrastsWith, object: kt:dane}
sources:
  - id: s1
    title: "RFC 8461: SMTP MTA Strict Transport Security (MTA-STS)"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc8461.html
    type: standards-body
    accessed: 2026-12-12
  - id: s2
    title: "RFC 8460: SMTP TLS Reporting"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc8460.html
    type: standards-body
    accessed: 2026-12-12
  - id: s3
    title: "Using the Mail Transfer Agent Strict Transport Security (MTA-STS) protocol in your organisation"
    publisher: GOV.UK (Government Digital Service)
    url: https://www.gov.uk/government/publications/email-security-standards/using-the-mail-transfer-agent-strict-transport-security-mta-sts-protocol-in-your-organisation
    type: government
    accessed: 2026-12-12
  - id: s4
    title: "Enhance mail flow with MTA-STS"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/purview/enhancing-mail-flow-with-mta-sts
    type: partner
    accessed: 2026-12-12
  - id: s5
    title: "Set Up Email Relay"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# MTA-STS

**MTA-STS** (SMTP MTA Strict Transport Security) is an IETF Standards Track mechanism, published as RFC 8461 in September 2018, that lets a mail provider declare that it accepts TLS-protected SMTP and whether senders should refuse to deliver to MX hosts that do not offer TLS with a trusted certificate.[^s1] It exists because plain STARTTLS is opportunistic: an attacker who can strip the STARTTLS offer or redirect the SMTP session can force a downgrade to cleartext.[^s1] It is not a Salesforce feature but an internet standard that governs how mail sent to or from a Salesforce org is protected in transit.

## How it works

A domain advertises MTA-STS with a TXT record at `_mta-sts.<domain>` holding `v=STSv1` and an `id` of up to 32 letters and digits; changing the `id` tells senders the policy has changed.[^s1] The policy itself is a plain-text file fetched over HTTPS from `https://mta-sts.<domain>/.well-known/mta-sts.txt`. It carries a `version`, a `mode`, one or more `mx` patterns and a `max_age` in seconds, capped at 31,557,600 (about a year).[^s1] The policy host's certificate must be valid for `mta-sts.<domain>`, only an HTTP 200 counts, and redirects must not be followed.[^s1]

A sending server that finds a policy checks two things for each MX: that the host name matches an `mx` pattern (a wildcard covers only the left-most label), and that the host offers STARTTLS with an unexpired, CA-trusted certificate whose name matches.[^s1] The three modes set what happens on failure:[^s1]

- `enforce`: the sender must not deliver to a host that fails MX matching or certificate validation, or lacks STARTTLS.[^s1]
- `testing`: mail may still be delivered, but failures should be reported through TLS reporting.[^s1]
- `none`: the domain is treated as having no active policy, which is also the first step for opting out.[^s1]

Senders cache the policy for up to `max_age` and the RFC suggests refreshing it about once a day; if no fresh policy can be fetched, a non-expired cached copy still applies.[^s1] The UK government's guidance notes that the protection depends on the *sender* supporting MTA-STS for outbound mail, while the receiving domain only has to publish the record and policy.[^s3]

## Reporting with TLS-RPT

MTA-STS is meant to be paired with SMTP TLS Reporting (RFC 8460), published the same month.[^s1][^s2] A domain publishes `v=TLSRPTv1` with a `rua` address (mailto or https) in a TXT record at `_smtp._tls.<domain>`, and sending systems return JSON reports, normally covering a full UTC day, with counts of successful and failed sessions.[^s2] Failure types include `sts-policy-fetch-error`, `sts-policy-invalid` and `certificate-expired`, which helps a domain spot both attacks and its own misconfigurations.[^s2]

## Limits and gotchas

- Discovery is not DNSSEC-protected, so MTA-STS accepts some risk of malicious downgrade in exchange for not requiring DNSSEC.[^s1]
- When a sender also does DANE, a passing MTA-STS check must not override a failing DANE validation.[^s1]
- Because senders cache the policy, update the HTTPS policy before the TXT `id`; to retire MTA-STS, publish a `none` policy first.[^s1]
- Microsoft recommends starting in `testing` mode, checking reports, then switching to `enforce`, and warns that each provider's MX hosts must be listed when mail flows through several.[^s4]
- Exchange Online applies MTA-STS to all outbound mail automatically and bounces enforce-mode failures with NDR codes such as 5.4.8 or 5.7.5.[^s4]

## Salesforce context

For mail a Salesforce org sends through Email Relay, the admin chooses a TLS Setting for the session to the relay host; options run from Off and Preferred to Required Verify, which needs TLS plus a trusted, name-matching certificate.[^s5] Those settings fix TLS policy for one relay connection, whereas MTA-STS lets any receiving domain publish its own requirement; the Email Relay help page does not mention MTA-STS.[^s5] A company domain that publishes an enforce policy must keep every MX host it lists matched and validly certified, because compliant senders will refuse to deliver to any host that fails those checks.[^s1][^s3]

## Connections

`kt:mta-sts` is **part of** `kt:email-security`, its transport-security layer alongside the SPF, DKIM and DMARC checks in `kt:email-authentication`.[^s1] It **depends on** `kt:transport-layer-security`, since it only makes STARTTLS and certificate validation mandatory, and it **mitigates** `kt:man-in-the-middle-attack` by blocking STARTTLS stripping and MX redirection.[^s1] It **contrasts with** `kt:dane`, which pins certificates in DNSSEC rather than relying on public CAs.[^s1] It is **related** to `kt:smtp-tls-reporting`, its reporting companion, and to `kt:email-relay`, where Salesforce admins set TLS strictness per relay.[^s2][^s5]

## Sources

[^s1]: IETF / RFC Editor, "RFC 8461: SMTP MTA Strict Transport Security (MTA-STS)" (September 2018). https://rfc-editor.org/rfc/rfc8461.html (accessed 2026-12-12)
[^s2]: IETF / RFC Editor, "RFC 8460: SMTP TLS Reporting" (September 2018). https://rfc-editor.org/rfc/rfc8460.html (accessed 2026-12-12)
[^s3]: GOV.UK, "Using the Mail Transfer Agent Strict Transport Security (MTA-STS) protocol in your organisation" (updated 15 March 2021). https://www.gov.uk/government/publications/email-security-standards/using-the-mail-transfer-agent-strict-transport-security-mta-sts-protocol-in-your-organisation (accessed 2026-12-12)
[^s4]: Microsoft Learn, "Enhance mail flow with MTA-STS". https://learn.microsoft.com/en-us/purview/enhancing-mail-flow-with-mta-sts (accessed 2026-12-12)
[^s5]: Salesforce Help, "Set Up Email Relay". https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm (accessed 2026-12-12)
