---
id: kt:sender-policy-framework
type: ExternalConcept
title: Sender Policy Framework (SPF)
aliases: [SPF, SPF record, RFC 7208, Salesforce SPF record, _spf.salesforce.com, v=spf1]
domain: security-and-sharing
summary: >-
  The IETF email-authentication standard (RFC 7208) in which a domain publishes a DNS TXT policy listing the hosts
  allowed to use it in the SMTP HELO and MAIL FROM identities; Salesforce customers authorize Salesforce mail servers
  by adding include:_spf.salesforce.com to their domain's SPF record.
release: "Winter '27"
status: concept
broader: [kt:email-authentication, kt:email-administration]
related: [kt:dkim-keys, kt:email-domain-verification, kt:apex-email-services, kt:government-cloud]
relations:
  - {predicate: mitigates, object: kt:email-spoofing}
  - {predicate: contrastsWith, object: kt:dkim-keys}
  - {predicate: consumedBy, object: kt:dmarc}
  - {predicate: contrastsWith, object: kt:domainkeys-identified-mail}
sources:
  - id: s1
    title: "RFC 7208: Sender Policy Framework (SPF) for Authorizing Use of Domains in Email, Version 1"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc7208.txt
    type: standards-body
    accessed: 2026-12-04
  - id: s2
    title: "Sender Policy Framework and Salesforce SPF Records"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000382664
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Salesforce SPF and DKIM FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000389240
    type: official-docs
    accessed: 2026-12-04
  - id: s4
    title: "SPF (Sender Policy Framework) and DKIM (DomainKeys Identified Mail) Alignment Fails in Salesforce Email Delivery"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000381292
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Email Deliverability and DKIM Support"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005316950
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
---

# Sender Policy Framework (SPF)

**Sender Policy Framework (SPF)** is an IETF standard that lets the owner of a domain declare which hosts may send mail using that domain, so a receiving server can check the connecting IP address against the domain's published policy. The current version is RFC 7208 (April 2014, Standards Track), which obsoletes the earlier RFC 4408.[^s1] Salesforce describes SPF as a validation system for detecting spoofed email and encourages customers to publish SPF records for the domains they send from through Salesforce.[^s3][^s2]

## How it works

SPF checks two SMTP identities: the domain given in the `HELO` greeting and the domain in the `MAIL FROM` envelope sender (the return path), not the visible `From:` header.[^s1] The policy is a single DNS TXT record beginning with `v=spf1`; the dedicated SPF record type (code 99) from the experimental era is no longer to be used.[^s1]

A record is a list of directives evaluated left to right:

- **Mechanisms** match the sender's IP: `all`, `include`, `a`, `mx`, `ptr`, `ip4`, `ip6` and `exists`; `ptr` is marked "do not use" and should not be published.[^s1]
- **Qualifiers** set the result when a mechanism matches: `+` pass (the default), `-` fail, `~` softfail and `?` neutral.[^s1]
- **Modifiers** `redirect` and `exp` hand evaluation to another domain or supply an explanation string for failures.[^s1]
- **Results** are none, neutral, pass, fail, softfail, temperror and permerror; if nothing matches and there is no redirect, the result is neutral.[^s1]

## SPF for mail sent from Salesforce

Salesforce publishes a mail-sending SPF record at `_spf.salesforce.com`, and customers authorize Salesforce by adding `include:_spf.salesforce.com` to their own record, for example `v=spf1 mx include:_spf.salesforce.com ~all`.[^s2] Salesforce warns against using its other salesforce.com SPF records, which exist for purposes other than sending mail.[^s2] The include relies on an `exists` macro that authorizes every Salesforce mail server dynamically, so individual Salesforce IP ranges don't need listing; if the domain also sends through Google Workspace or Microsoft 365, those includes go before the Salesforce one.[^s2] Listing Salesforce IP addresses instead of the include is possible, but Salesforce does not recommend it.[^s3] Marketing Cloud and Account Engagement (Pardot) have their own SPF and DKIM guidance.[^s2]

## Limits and gotchas

- **Ten DNS-querying terms.** `include`, `a`, `mx`, `ptr`, `exists` and `redirect` count toward a cap of 10 per evaluation; `all`, `ip4`, `ip6` and `exp` don't. Exceeding the cap returns permerror.[^s1]
- **Void lookups.** Implementations should allow no more than two lookups that return no data, and exceeding that also yields permerror.[^s1]
- **One record per domain.** A domain must not publish multiple records that would each be selected as its SPF policy.[^s1]
- **Envelope sender rewrites break alignment.** With Bounce Management or Email Security Compliance enabled, Salesforce sends with a VERP return path under `bnc.salesforce.com`, so SPF can't align with the From domain for DMARC.[^s4]
- **Intermediaries.** The RFC notes that almost all mailing lists rewrite the MAIL FROM identity, which is one reason SPF checks only HELO and MAIL FROM rather than header addresses.[^s1]

## When to use it (and when not)

Salesforce recommends implementing both SPF and DKIM, because SPF vouches for the sending servers while DKIM lets receivers verify the message itself.[^s3] Where a domain has a DMARC policy, either SPF or DKIM must pass in alignment; Salesforce's preferred fix for alignment failures is a DKIM key, and the fallback is SPF plus turning off Bounce Management and Email Security Compliance under Deliverability.[^s4] When email logs show transient or permanent failures caused by a recipient's DMARC policy, Salesforce points to SPF and/or DKIM as the primary remedy.[^s5]

## Connections

SPF sits under `kt:email-authentication` and is configured alongside the deliverability switches in `kt:email-administration`.[^s4] It **mitigates** `kt:email-spoofing` by limiting which hosts may use a domain in the envelope, and it **contrasts with** both `kt:domainkeys-identified-mail` and Salesforce `kt:dkim-keys`, which sign message content instead of authorizing servers.[^s1][^s3] Its results are **consumed by** `kt:dmarc`, which adds a domain-alignment check on top of them.[^s3] Related Salesforce nodes are `kt:email-domain-verification`, the separate ownership check for sending domains; `kt:apex-email-services`, the inbound side of Salesforce email; and `kt:government-cloud`, the separately hosted Salesforce environment for public-sector orgs. Any of their sending domains needs the Salesforce include in its SPF record to authorize mail from Salesforce servers.[^s2]

## Sources

[^s1]: IETF / RFC Editor, "RFC 7208: Sender Policy Framework (SPF) for Authorizing Use of Domains in Email, Version 1". https://www.rfc-editor.org/rfc/rfc7208.txt (accessed 2026-12-04)
[^s2]: Salesforce Help, "Sender Policy Framework and Salesforce SPF Records". https://help.salesforce.com/apex/HTViewSolution?id=000382664 (accessed 2026-12-04)
[^s3]: Salesforce Help, "Salesforce SPF and DKIM FAQ". https://help.salesforce.com/apex/HTViewSolution?id=000389240 (accessed 2026-12-04)
[^s4]: Salesforce Help, "SPF (Sender Policy Framework) and DKIM (DomainKeys Identified Mail) Alignment Fails in Salesforce Email Delivery". https://help.salesforce.com/apex/HTViewSolution?id=000381292 (accessed 2026-12-04)
[^s5]: Salesforce Help, "Email Deliverability and DKIM Support". https://help.salesforce.com/apex/HTViewSolution?id=005316950 (accessed 2026-12-04)
