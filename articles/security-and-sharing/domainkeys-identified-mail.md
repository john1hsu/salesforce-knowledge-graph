---
id: kt:domainkeys-identified-mail
type: ExternalConcept
title: DomainKeys Identified Mail (DKIM)
aliases: [DKIM, RFC 6376, DKIM-Signature, DKIM signature, DKIM standard]
domain: security-and-sharing
summary: >-
  The IETF email-authentication standard (RFC 6376, updated by RFC 8301) in which a signing domain attaches a
  DKIM-Signature header that receivers verify with a public key published in DNS under selector._domainkey,
  proving the domain took responsibility for the message and that the signed content was not altered in transit.
release: "Winter '27"
status: concept
broader: [kt:email-authentication, kt:email-administration]
related: [kt:dkim-keys, kt:email-domain-verification, kt:certificate-and-key-management]
relations:
  - {predicate: mitigates, object: kt:email-spoofing}
  - {predicate: contrastsWith, object: kt:sender-policy-framework}
  - {predicate: consumedBy, object: kt:dmarc}
sources:
  - id: s1
    title: "RFC 6376: DomainKeys Identified Mail (DKIM) Signatures"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc6376.txt
    type: standards-body
    accessed: 2026-12-05
  - id: s2
    title: "RFC 8301: Cryptographic Algorithm and Key Usage Update to DomainKeys Identified Mail (DKIM)"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc8301.html
    type: standards-body
    accessed: 2026-12-05
  - id: s3
    title: "Best practices to setup DKIM"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000381186
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Unable to Activate the DKIM Keys in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000391930
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Salesforce SPF and DKIM FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000389240
    type: official-docs
    accessed: 2026-12-05
  - id: s6
    title: "SPF (Sender Policy Framework) and DKIM (DomainKeys Identified Mail) Alignment Fails in Salesforce Email Delivery"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000381292
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# DomainKeys Identified Mail (DKIM)

**DomainKeys Identified Mail (DKIM)** is an IETF standard that lets the owner of a domain claim responsibility for an email message by signing it cryptographically, so that a receiver can check the signature against a public key the domain publishes in DNS.[^s1] The base specification is RFC 6376 (September 2011, Standards Track), which obsoletes RFCs 4871 and 5672; RFC 8301 (January 2018) updates its algorithm and key-size rules.[^s1][^s2] Salesforce describes DKIM as the mechanism that lets mailbox providers confirm the content they receive is what the original sender intended.[^s5]

## How it works

A signer hashes the body and a chosen set of header fields, signs the result with its private key and adds a `DKIM-Signature` header field.[^s1] The verifier reads the signing domain from the `d=` tag (the Signing Domain Identifier, or SDID) and the selector from `s=`, then fetches the public key from a DNS TXT record at `<selector>._domainkey.<domain>`.[^s1] Selectors let one domain publish several keys at once, which is what makes key rotation possible.[^s1]

Key parts of the signature header:

- **Required tags** are `v`, `a` (algorithm), `b` (signature), `bh` (body hash), `d`, `h` (signed header list) and `s`; `t` and `x` (timestamp and expiry) are recommended.[^s1]
- **Signed headers.** The `From` field must be listed in `h=`; if it isn't, the verifier ignores the signature and returns PERMFAIL.[^s1]
- **Canonicalization** (`c=`) is `simple` or `relaxed`, chosen separately for header and body, and defaults to `simple/simple`; relaxed tolerates whitespace and header-folding changes in transit.[^s1]
- **Key record tags** include `v=DKIM1`, `k` (key type, default `rsa`) and the required `p` (public key); an empty `p=` means the key has been revoked.[^s1]

Verification ends in one of three states: SUCCESS, PERMFAIL (for example, a bad signature or missing key) or TEMPFAIL (for example, a DNS timeout).[^s1] A message can carry several signatures, which verifiers evaluate independently; a message whose signatures all fail should be treated like an unsigned one.[^s1]

## What DKIM does not do

DKIM deliberately separates the signer's identity from the message's purported author: the `d=` domain need not match the `From` address or any other header.[^s1] A passing signature asserts only that the hashed content is unchanged since signing; deciding whether to trust that domain, and what to do with failing mail, is left to receivers and outside the specification.[^s1] Domain-owner policy and From-header alignment come from DMARC, which needs either SPF or DKIM to pass in alignment.[^s6]

## Algorithms and key sizes

RFC 6376 defined `rsa-sha1` and `rsa-sha256`.[^s1] RFC 8301 made `rsa-sha1` historic: it must not be used for signing or verifying, and signers must sign with `rsa-sha256`.[^s2] Signers must use RSA keys of at least 1024 bits and should use at least 2048; verifiers must handle 1024 to 4096 bits and must reject signatures made with keys under 1024 bits.[^s2]

## DKIM for mail sent from Salesforce

Salesforce implements DKIM through **DKIM Keys** in Setup. Creating a key makes Salesforce publish primary and alternate TXT records under `custdkim.salesforce.com`, and the domain owner publishes matching CNAME records at `<selector>._domainkey.<domain>`.[^s4] The key can't be activated until Salesforce confirms the CNAMEs resolve, and only one key is active at a time.[^s4][^s3] Salesforce signs with relaxed header and simple body canonicalization, which customers can't change.[^s3] Keys rotate every 30 days without customer action, with a secondary inactive key prepared for the next rotation.[^s5]

## Limits and gotchas

- **Alignment.** DMARC alignment fails when the DKIM key's Domain doesn't match the domain in the From header, so match the Domain to the Domain Match Pattern.[^s6]
- **DNS proxies.** Proxied CNAMEs (Salesforce names Cloudflare) or CNAMEs that clash with other records stop verification, leaving Activate greyed out.[^s4]
- **Unique selectors.** Two keys for the same domain can't share a selector; reusing one lets a key be created but never activated.[^s3]
- **Sandboxes.** Keys can't be imported between orgs, so a sandbox refresh means recreating DKIM keys and republishing CNAMEs.[^s3]
- **The `l=` tag.** Signing only part of the body lets others append content without breaking the signature, so the RFC urges signers to be extremely wary of it.[^s1]

## When to use it (and when not)

Salesforce recommends implementing both SPF and DKIM: SPF tells receivers which servers may send for a domain, while DKIM lets them verify the message itself.[^s5] For DMARC failures, Salesforce's preferred fix is a DKIM key, because aligned DKIM satisfies DMARC even when SPF can't align; SPF with Bounce Management and Email Security Compliance turned off is the fallback.[^s6]

## Connections

DKIM sits under `kt:email-authentication` and sits alongside the Deliverability settings in `kt:email-administration`.[^s6] Salesforce's `kt:dkim-keys` implements it, and `kt:certificate-and-key-management` covers the wider handling of Salesforce-managed keys.[^s4] It **mitigates** `kt:email-spoofing` by binding a message to a domain that signed it, and it **contrasts with** `kt:sender-policy-framework`, which authorizes sending hosts rather than signing content.[^s1][^s5] Its results are **consumed by** `kt:dmarc`, which adds the From-domain alignment check.[^s6] `kt:email-domain-verification` is the related Salesforce ownership check for sending domains.[^s3]

## Sources

[^s1]: IETF / RFC Editor, "RFC 6376: DomainKeys Identified Mail (DKIM) Signatures". https://www.rfc-editor.org/rfc/rfc6376.txt (accessed 2026-12-05)
[^s2]: IETF / RFC Editor, "RFC 8301: Cryptographic Algorithm and Key Usage Update to DomainKeys Identified Mail (DKIM)". https://rfc-editor.org/rfc/rfc8301.html (accessed 2026-12-05)
[^s3]: Salesforce Help, "Best practices to setup DKIM". https://help.salesforce.com/apex/HTViewSolution?id=000381186 (accessed 2026-12-05)
[^s4]: Salesforce Help, "Unable to Activate the DKIM Keys in Salesforce". https://help.salesforce.com/apex/HTViewSolution?id=000391930 (accessed 2026-12-05)
[^s5]: Salesforce Help, "Salesforce SPF and DKIM FAQ". https://help.salesforce.com/apex/HTViewSolution?id=000389240 (accessed 2026-12-05)
[^s6]: Salesforce Help, "SPF (Sender Policy Framework) and DKIM (DomainKeys Identified Mail) Alignment Fails in Salesforce Email Delivery". https://help.salesforce.com/apex/HTViewSolution?id=000381292 (accessed 2026-12-05)
