---
id: kt:dmarc
type: ExternalConcept
title: DMARC (Domain-Based Message Authentication, Reporting, and Conformance)
aliases: [DMARC, RFC 9989, RFC 7489, DMARCbis, DMARC policy, DMARC record, _dmarc record]
domain: security-and-sharing
summary: >-
  The IETF email-authentication standard (RFC 9989, May 2026, which obsoletes RFC 7489) that lets the owner of
  the domain in a message's From header publish a policy in DNS at _dmarc.<domain>, telling receivers how to treat
  mail that lacks an SPF or DKIM pass aligned with that domain, and where to send reports.
release: "Winter '27"
status: concept
broader: [kt:email-authentication]
related: [kt:dkim-keys, kt:email-administration, kt:email-domain-verification]
relations:
  - {predicate: dependsOn, object: kt:sender-policy-framework}
  - {predicate: dependsOn, object: kt:domainkeys-identified-mail}
  - {predicate: mitigates, object: kt:email-spoofing}
sources:
  - id: s1
    title: "RFC 9989: Domain-Based Message Authentication, Reporting, and Conformance (DMARC)"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc9989.html
    type: standards-body
    accessed: 2026-12-05
  - id: s2
    title: "SPF (Sender Policy Framework) and DKIM (DomainKeys Identified Mail) Alignment Fails in Salesforce Email Delivery"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000381292
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Salesforce SPF and DKIM FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000389240
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Salesforce Email Delivery: Emails to Gmail and Outlook Fail When the Sending Domain Doesn't Meet the Required Authentication Level (SPF, DKIM, DMARC)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005131276
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Email Deliverability and DKIM Support"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005316950
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# DMARC (Domain-Based Message Authentication, Reporting, and Conformance)

**DMARC** is the email-authentication protocol that ties SPF and DKIM results back to the domain a reader actually sees: the domain in the RFC5322.From header, which the standard calls the **Author Domain**.[^s1] The owner of that domain publishes a policy saying how receivers should handle mail that fails validation and can ask for reports; receivers may honor the policy but are not obliged to.[^s1] A DMARC pass only proves that use of the Author Domain was validated, not that the message is safe.[^s1]

The current specification is RFC 9989, published in May 2026 on the IETF Standards Track. It obsoletes RFC 7489 (an Informational document) and RFC 9091, and moves reporting into two companions: RFC 9990 for aggregate reports and RFC 9991 for failure reports.[^s1]

## How it works

A message passes DMARC when at least one authenticated identifier **aligns** with the Author Domain.[^s1] For DKIM the identifier is the `d=` domain of a validated signature, and any one aligned signature is enough; for SPF, DMARC uses only the MAIL FROM (envelope) identity, never HELO.[^s1] Alignment is either **strict**, where the two domains are identical, or **relaxed**, where they only share an Organizational Domain; comparisons ignore case.[^s1] The standard recommends deploying both SPF and DKIM.[^s1]

The policy is a DNS TXT record at `_dmarc.<domain>`, such as `_dmarc.example.com`. Its main tags are:[^s1]

- `v=DMARC1` is required and must come first; without it the whole record is ignored.[^s1]
- `p` sets the policy (`none`, `quarantine` or `reject`); a record without a valid `p` is treated as `p=none`.[^s1]
- `sp` covers existing subdomains and `np` covers non-existent ones; each falls back to the next broader policy when absent.[^s1]
- `adkim` and `aspf` choose strict (`s`) or relaxed (`r`) alignment for DKIM and SPF, and both default to relaxed.[^s1]
- `rua` and `ruf` list where aggregate and failure reports go, `fo` sets failure-report options, and `t=y` applies a policy one step weaker.[^s1]
- `psd` marks a public suffix domain (`y`), an Organizational Domain (`n`), or unknown (`u`, the default).[^s1]

The three policy values range from no stated preference (`none`), through treating failing mail as suspicious (`quarantine`), to declaring a failure a clear sign the domain was used without authority (`reject`).[^s1]

## What changed from RFC 7489

RFC 9989 drops the `pct`, `rf` and `ri` tags and adds `np`, `psd` and `t`; the test flag `t` takes over part of what `pct` did.[^s1] It also stops relying on the Public Suffix List. Receivers instead find policy and Organizational Domains with a DNS **tree walk**: they query `_dmarc` at successively shorter names, capped at eight queries, and stop at a record carrying `psd=y` or `psd=n`.[^s1] If no record turns up, DMARC simply doesn't apply.[^s1]

## Limits and gotchas

- **Indirect mail.** RFC 9989 says general-purpose email domains should not publish `p=reject`, because forwarders and mailing lists break authentication.[^s1]
- **Salesforce bounce handling.** With Bounce Management or Email Security Compliance on, Salesforce rewrites the envelope sender to a VERP address under bnc.salesforce.com, so SPF can't align.[^s2]
- **DKIM domain mismatch.** DKIM alignment fails when the DKIM key's Domain doesn't match the From domain, so it must match the Domain Match Pattern.[^s2]
- **Bulk senders.** Gmail and Outlook require bulk senders to use SPF, DKIM and DMARC, while other senders need only SPF or DKIM.[^s4]

## DMARC for mail sent from Salesforce

Salesforce frames DMARC as building on SPF results while adding the domain-alignment check.[^s3] Its preferred fix for DMARC failures is a DKIM key whose Domain matches the From domain: an aligned DKIM pass satisfies DMARC even when SPF can't align, so Bounce Management can stay on.[^s2] Only when a DKIM key isn't possible does Salesforce suggest the fallback: include Salesforce in the SPF record and clear both "Activate bounce management" and "Enable compliance with standard email security mechanisms" under Setup > Deliverability.[^s2] When a recipient server defers or rejects mail for DMARC reasons, Salesforce Support's first remedy is to implement SPF and/or DKIM through Setup > DKIM Keys.[^s5] The `_dmarc` record itself is published at the sending domain's DNS provider, not in Salesforce.[^s4]

## Connections

DMARC sits under `kt:email-authentication` and **depends on** `kt:sender-policy-framework` and `kt:domainkeys-identified-mail`, since it has no authentication mechanism of its own and only evaluates their aligned results.[^s1] It **mitigates** `kt:email-spoofing` by letting domain owners tell receivers to quarantine or reject unauthenticated use of their From domain.[^s4] In Salesforce, `kt:dkim-keys` is the recommended way to pass DMARC, the Deliverability settings in `kt:email-administration` decide whether SPF can align, and `kt:email-domain-verification` is the separate Salesforce check that an org owns its sending domains.[^s2][^s5]

## Sources

[^s1]: IETF / RFC Editor, "RFC 9989: Domain-Based Message Authentication, Reporting, and Conformance (DMARC)". https://www.rfc-editor.org/rfc/rfc9989.html (accessed 2026-12-05)
[^s2]: Salesforce Help, "SPF (Sender Policy Framework) and DKIM (DomainKeys Identified Mail) Alignment Fails in Salesforce Email Delivery". https://help.salesforce.com/apex/HTViewSolution?id=000381292 (accessed 2026-12-05)
[^s3]: Salesforce Help, "Salesforce SPF and DKIM FAQ". https://help.salesforce.com/apex/HTViewSolution?id=000389240 (accessed 2026-12-05)
[^s4]: Salesforce Help, "Salesforce Email Delivery: Emails to Gmail and Outlook Fail When the Sending Domain Doesn't Meet the Required Authentication Level (SPF, DKIM, DMARC)". https://help.salesforce.com/apex/HTViewSolution?id=005131276 (accessed 2026-12-05)
[^s5]: Salesforce Help, "Email Deliverability and DKIM Support". https://help.salesforce.com/apex/HTViewSolution?id=005316950 (accessed 2026-12-05)
