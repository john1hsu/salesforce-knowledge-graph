---
id: kt:authenticated-received-chain
type: ExternalConcept
title: Authenticated Received Chain (ARC)
aliases: [ARC, ARC protocol, RFC 8617, ARC sealing, ARC-Seal]
domain: security-and-sharing
summary: >-
  An experimental IETF protocol (RFC 8617) that lets each mail intermediary, such as a forwarder or mailing list,
  record and sign the authentication results it saw on arrival, so a later receiver can still judge a message whose
  SPF, DKIM or DMARC checks broke in transit.
release: "Winter '27"
status: concept
broader: [kt:email-authentication]
related: [kt:dmarc, kt:email-to-case, kt:email-relay]
relations:
  - {predicate: partOf, object: kt:email-authentication}
  - {predicate: dependsOn, object: kt:domainkeys-identified-mail}
sources:
  - id: s1
    title: "RFC 8617: The Authenticated Received Chain (ARC) Protocol"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc8617
    type: standards-body
    accessed: 2026-12-09
  - id: s2
    title: "RFC 7960: Interoperability Issues between DMARC and Indirect Email Flows"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc7960.html
    type: standards-body
    accessed: 2026-12-09
  - id: s3
    title: "Closing a critical gap in email authentication"
    publisher: IETF Blog
    url: https://www.ietf.org/blog/arc/
    type: standards-body
    accessed: 2026-12-09
  - id: s4
    title: "Configure trusted ARC sealers (Microsoft Defender for Office 365)"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/defender-office-365/email-authentication-arc-configure
    type: partner
    accessed: 2026-12-09
  - id: s5
    title: "Replay Resistant Authenticated Receiver Chain (draft-chuang-replay-resistant-arc-11)"
    publisher: IETF Internet-Draft archive
    url: https://www.ietf.org/archive/id/draft-chuang-replay-resistant-arc-11.html
    type: standards-body
    accessed: 2026-12-09
created: 2026-12-09
---

# Authenticated Received Chain (ARC)

**Authenticated Received Chain (ARC)** is a mail protocol that gives every intermediary handling a message a way to write down, and cryptographically vouch for, what the sender-authentication checks looked like when the message reached it. It was published in July 2019 as RFC 8617 in the IETF's **Experimental** category, meaning it was released for trial implementation and evaluation rather than as a full standard.[^s1]

## The problem it solves

RFC 7960 describes "indirect" mail flows — aliases and forwarders, mailing lists, gateways and filtering boundaries — where a message does not travel straight from the author's domain to the final recipient.[^s2] Those hops break the checks that DMARC relies on: a forwarder sending from its own IP address makes SPF fail or lose alignment, and a mailing list that tags the Subject line or appends a footer invalidates the original DKIM signature.[^s2] With neither check aligned to the From domain, DMARC fails, and the IETF's announcement of ARC notes that legitimate mail could then be junked or rejected outright.[^s3] RFC 7960 sketched an idea of carrying authentication results across hops as a chain of custody, which is the gap ARC later filled.[^s2]

## How it works

Each participating intermediary (a "sealer") adds one **ARC Set**, numbered by an instance tag `i=` that starts at 1 and increments per hop, up to a maximum of 50.[^s1] A set always has exactly three header fields:[^s1]

- **ARC-Authentication-Results** — the sealer's verdict on SPF, DKIM, DMARC and so on at arrival, modelled on the RFC 8601 Authentication-Results field.[^s1]
- **ARC-Message-Signature** — a DKIM-style signature over the message as the sealer forwards it.[^s1]
- **ARC-Seal** — a signature over all the ARC sets so far, carrying a chain-validation value `cv=` of `none`, `pass` or `fail`.[^s1]

The first set records `cv=none` because no chain existed before it, and a sealer that finds a chain already marked failed adds nothing further.[^s1] Because the signatures derive from DKIM, ARC inherits DKIM's key-in-DNS model and its security considerations.[^s1]

## What a valid chain does (and doesn't) mean

A passing chain proves which domains sealed the message and that the recorded results were not tampered with; it does not prove those domains are honest. RFC 8617 says the evidence is useful only if the custodians supplying it can be trusted, and frames ARC as an input that may inform local policy, for example letting a DMARC receiver deliver a failing message and report the override as local policy.[^s1] It also flags costs: more DNS lookups per sealed hop, bigger headers, exposure of relay IP addresses and domain names, and the risk that an intact chain is replayed to many recipients.[^s1]

That replay risk produced follow-on work. An individual Internet-Draft from Google and Fastmail authors (revision 11, February 2024, since expired) proposed having senders declare and sign all intended recipients so receivers can detect a replayed ARC-sealed message.[^s5]

## Adoption and configuration

At publication, Google and Fastmail were already using ARC publicly, the Sympa and Mailman 3 list servers had support, and open-source libraries existed in C, Python and Perl.[^s3] Microsoft 365 lets administrators list **trusted ARC sealers** — the signing domain (`d=`) of a third-party service, such as a security gateway, that modifies inbound mail — in the Defender portal or with `Set-ArcConfig`.[^s4] Microsoft then honours that sealer's original results for DMARC, while spam filtering and mail-flow rules still apply; it warns admins to list only required, legitimate services and notes changes can take up to 30 minutes.[^s4] Note that `-ArcTrustedSealers` replaces the whole list, so existing entries must be repeated.[^s4]

## When it matters for Salesforce practitioners

ARC is a receiver-side and intermediary-side mechanism: a sender, including a Salesforce org, still passes DMARC through SPF or DKIM results aligned with its From domain, not through ARC.[^s2] ARC becomes relevant when mail passes through hops the sender doesn't control — forwarding rules, list servers or gateway filters — which is exactly the indirect flow RFC 7960 describes.[^s2] Teams troubleshooting why forwarded customer mail fails DMARC should look for ARC headers and, on Microsoft 365, the trusted-sealer list before loosening a DMARC policy.[^s4]

## Connections

ARC is one **part of email authentication**, the umbrella node, and sits beside **DMARC**, whose local-policy decisions it is designed to inform.[^s1] It **depends on DKIM**: both the message signature and the seal reuse DKIM's signing approach.[^s1] It is related to **Email-to-Case** and **Email Relay** because both put Salesforce on an indirect path — forwarded inbound mail in one case, relayed outbound mail in the other — where intermediaries can break SPF and DKIM as RFC 7960 explains.[^s2]

## Sources

[^s1]: IETF / RFC Editor, "RFC 8617: The Authenticated Received Chain (ARC) Protocol" (July 2019). https://www.rfc-editor.org/rfc/rfc8617 (accessed 2026-12-09)
[^s2]: IETF / RFC Editor, "RFC 7960: Interoperability Issues between DMARC and Indirect Email Flows" (September 2016). https://www.rfc-editor.org/rfc/rfc7960.html (accessed 2026-12-09)
[^s3]: Seth Blank, "Closing a critical gap in email authentication", IETF Blog (11 July 2019). https://www.ietf.org/blog/arc/ (accessed 2026-12-09)
[^s4]: Microsoft Learn, "Configure trusted ARC sealers". https://learn.microsoft.com/en-us/defender-office-365/email-authentication-arc-configure (accessed 2026-12-09)
[^s5]: W. Chuang and B. Gondwana, "Replay Resistant Authenticated Receiver Chain", Internet-Draft draft-chuang-replay-resistant-arc-11 (February 2024). https://www.ietf.org/archive/id/draft-chuang-replay-resistant-arc-11.html (accessed 2026-12-09)
