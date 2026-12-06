---
id: kt:email-authentication
type: ExternalConcept
title: Email Authentication
aliases: [sender authentication, sending domain authentication, domain-based email authentication, SPF DKIM DMARC]
domain: security-and-sharing
summary: >-
  The family of DNS-based mechanisms (SPF, DKIM and DMARC, plus ARC for forwarded mail) that let a receiving mail
  server check whether a message really comes from the domain it claims and was not altered in transit; Salesforce
  orgs and Marketing Cloud Next rely on it for deliverability.
release: "Winter '27"
status: concept
broader: [kt:email-security]
related: [kt:dkim-keys, kt:email-domain-verification, kt:email-administration, kt:marketing-cloud-next]
relations:
  - {predicate: hasPart, object: kt:sender-policy-framework}
  - {predicate: hasPart, object: kt:domainkeys-identified-mail}
  - {predicate: hasPart, object: kt:dmarc}
  - {predicate: hasPart, object: kt:authenticated-received-chain}
  - {predicate: mitigates, object: kt:email-spoofing}
sources:
  - id: s1
    title: "NIST SP 800-177 Rev. 1: Trustworthy Email"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-177r1.pdf
    type: government
    accessed: 2026-12-06
  - id: s2
    title: "RFC 8617: The Authenticated Received Chain (ARC) Protocol"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc8617.html
    type: standards-body
    accessed: 2026-12-06
  - id: s3
    title: "Salesforce SPF and DKIM FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000389240
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "Salesforce Email Delivery: Why Emails Sent from Salesforce Are Rejected or Marked as Spam and How SPF and DKIM Fix It"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005224850
    type: official-docs
    accessed: 2026-12-06
  - id: s5
    title: "Configure Trusted and Compliant Email Sending (Marketing Cloud Next Email Sending Essentials)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/ko/content/learn/modules/marketing-cloud-next-email-sending-essentials/configure-trusted-and-compliant-email-sending
    type: official-learning
    accessed: 2026-12-06
created: 2026-12-06
---

# Email Authentication

**Email authentication** is the umbrella term for the mechanisms a receiving mail server uses to decide whether a message genuinely comes from the domain it names. NIST's *Trustworthy Email* guidance (SP 800-177 Rev. 1, February 2019) groups SPF, DKIM and DMARC as the protocols for authenticating a sending domain, and treats them separately from confidentiality controls such as TLS, STARTTLS, DANE, MTA-STS and S/MIME.[^s1] Its stated goal is to stop one party from spoofing another's domain and to detect messages modified in transit.[^s1]

## The layers

Each mechanism authenticates a different identifier, which is why they are deployed together rather than as alternatives:[^s1]

- **SPF** is the standard way for a domain to declare which hosts may send its mail; receivers check the connecting host against that DNS list.[^s1]
- **DKIM** has the sending server attach a cryptographic signature that receivers verify with a public key the signing domain publishes in DNS.[^s1]
- **DMARC** lets the owner of the visible From domain publish a policy and request reports, and receivers compare that From address with the SPF and DKIM outcomes.[^s1]
- **ARC** (RFC 8617, July 2019) records a chain of custody so results survive forwarders and mailing lists.[^s2]

SPF and DKIM alone say nothing about the From address that people actually read; DMARC is the layer that binds their results to it.[^s1][^s3] Salesforce's own guidance describes DMARC as using the SPF result plus a domain-alignment check, and recommends deploying both SPF and DKIM.[^s3]

## Indirect mail and ARC

Mailing lists and forwarders often rewrite messages or relay them from new hosts, which can break SPF and DKIM and, with them, DMARC.[^s2] NIST devotes separate sections to mailing-list and forwarding problems for this reason.[^s1] ARC addresses the gap by having each intermediary add an ARC Set: an ARC-Authentication-Results header (its authentication verdict on arrival, in the RFC 8601 Authentication-Results format), an ARC-Message-Signature (a DKIM-style signature) and an ARC-Seal that binds the sets together and carries a chain-validation status of none, fail or pass.[^s2] A chain can hold up to 50 instances.[^s2] ARC is an Experimental RFC, not Standards Track, and a receiver may use a valid chain in its local policy but is not obliged to trust the intermediaries that sealed it.[^s2]

## Email authentication in Salesforce

For mail sent from a Salesforce org, the sending domain's SPF record and DKIM keys are what receiving servers evaluate. Salesforce notes that providers such as Gmail now expect proper SPF and DKIM, and that mail without them is more likely to be filtered as spam or rejected; it recommends both records for every sending domain.[^s4] Salesforce-managed DKIM keys rotate automatically every 30 days: activating a key creates an inactive secondary key for the next rotation, and the Activate button only becomes available once the CNAME records are correctly published.[^s3]

A legacy gotcha is the envelope sender. The older "Enable compliance with standard email security mechanisms" setting rewrites the envelope sender to a VERP address under bnc.salesforce.com; once SPF and DKIM are in place, Salesforce advises turning off both "Activate bounce management" and that compliance setting.[^s4] Salesforce also advises against adding bare IP addresses to SPF records.[^s3]

Marketing Cloud Next handles sender authentication per domain: under Setup > Authenticated Domains an admin adds a subdomain, Salesforce generates DNS records including CNAME, DKIM and DMARC entries, and the customer's IT team publishes them at the registrar, which can take up to 48 hours to propagate.[^s5] Branded tracking domains require the sending domain to be fully authenticated first.[^s5]

## Connections

`kt:email-authentication` **has parts** `kt:sender-policy-framework`, `kt:domainkeys-identified-mail`, `kt:dmarc` and `kt:authenticated-received-chain`, the four mechanisms described above, and as a whole it **mitigates** `kt:email-spoofing` by letting receivers reject or quarantine mail that misuses a domain.[^s1][^s2] It sits under the broader `kt:email-security` alongside confidentiality controls such as TLS.[^s1] In Salesforce it is put into practice through `kt:dkim-keys` and the Deliverability settings in `kt:email-administration`, with `kt:email-domain-verification` as the separate proof that an org owns its sending domain, and through authenticated domains in `kt:marketing-cloud-next`.[^s3][^s4][^s5]

## Sources

[^s1]: NIST, "NIST SP 800-177 Rev. 1: Trustworthy Email". https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-177r1.pdf (accessed 2026-12-06)
[^s2]: IETF / RFC Editor, "RFC 8617: The Authenticated Received Chain (ARC) Protocol". https://www.rfc-editor.org/rfc/rfc8617.html (accessed 2026-12-06)
[^s3]: Salesforce Help, "Salesforce SPF and DKIM FAQ". https://help.salesforce.com/apex/HTViewSolution?id=000389240 (accessed 2026-12-06)
[^s4]: Salesforce Help, "Salesforce Email Delivery: Why Emails Sent from Salesforce Are Rejected or Marked as Spam and How SPF and DKIM Fix It". https://help.salesforce.com/apex/HTViewSolution?id=005224850 (accessed 2026-12-06)
[^s5]: Trailhead, "Configure Trusted and Compliant Email Sending (Marketing Cloud Next Email Sending Essentials)". https://trailhead.salesforce.com/ko/content/learn/modules/marketing-cloud-next-email-sending-essentials/configure-trusted-and-compliant-email-sending (accessed 2026-12-06)
