---
id: kt:lookalike-domains
type: ExternalConcept
title: Lookalike Domains
aliases: [look-alike domains, cousin domains, doppelganger domains, typosquatting, typosquatted domains, IDN homograph domains, homoglyph domains]
domain: security-and-sharing
summary: >-
  Domain names that an attacker really registers to resemble a trusted brand's domain (misspellings, swapped
  characters, extra words or visually identical Unicode characters), used for phishing sites, fake login pages and
  business email compromise; because the attacker owns the domain, sender authentication such as DMARC cannot stop them.
release: "Winter '27"
status: concept
broader: [kt:phishing]
related: [kt:dmarc, kt:my-domain, kt:multi-factor-authentication, kt:security-keys]
relations:
  - {predicate: contrastsWith, object: kt:email-spoofing}
  - {predicate: causes, object: kt:account-takeover}
sources:
  - id: s1
    title: "RFC 9989: Domain-Based Message Authentication, Reporting, and Conformance (DMARC)"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc9989
    type: standards-body
    accessed: 2026-12-07
  - id: s2
    title: "Domain Doppelgänger"
    publisher: CISA
    url: https://www.cisa.gov/resources-tools/services/domain-doppelganger
    type: government
    accessed: 2026-12-07
  - id: s3
    title: "Keeping the Bad Actors Out: Attack Vectors and Mitigation"
    publisher: M3AAWG Brand SIG
    url: https://www.m3aawg.org/blog/keeping-the-bad-actors-out-attack-vectors-and-mitigation
    type: partner
    accessed: 2026-12-07
  - id: s4
    title: "ShamFinder: An Automated Framework for Detecting IDN Homographs (ACM IMC 2019)"
    publisher: Suzuki, Chiba, Yoneya, Mori, Goto (arXiv)
    url: https://arxiv.org/pdf/1909.07539
    type: academic
    accessed: 2026-12-07
  - id: s5
    title: "Protect Your Brand and Reputation (Cyber Hygiene)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cyber-hygiene/protect-your-brand
    type: official-learning
    accessed: 2026-12-07
  - id: s6
    title: "Protecting Salesforce Data After an Identity Compromise"
    publisher: Salesforce Security
    url: https://www.salesforce.com/blog/protecting-salesforce-data-after-an-identity-compromise/
    type: official-blog
    accessed: 2026-12-07
created: 2026-12-07
---

# Lookalike Domains

A **lookalike domain** (also called a cousin or doppelganger domain) is a real, registered domain name chosen to resemble a trusted one closely enough that a hurried reader mistakes it for the original. CISA describes these as "evil twin" domains and offers a service that searches for names similar to an organization's domain so it can spot potential phishing domains and typosquatters.[^s2] Unlike email spoofing, nothing is forged: the attacker owns the domain, can publish its own DNS records, obtain certificates and send authenticated mail from it.[^s1][^s3]

## Common forms

- **Typosquatting**: one-character misspellings or transpositions; Trailhead warns that a company name misspelled by one letter is easy to miss.[^s5]
- **Added words and subdomains**: the brand plus a word like "login" or "support", or a brand-shaped subdomain under an attacker-owned domain.[^s3]
- **Homograph (homoglyph) domains**: internationalized domain names that swap a Latin letter for a visually identical character from another script.[^s4]

Homographs are hard to catch by eye or by simple lists. The ShamFinder study (ACM IMC 2019) built a homoglyph database from glyph images and found 351 lookalikes for Latin letters, against 141 in Unicode's own confusables list, so detection that relies only on the Unicode list misses many candidates.[^s4]

## Why sender authentication doesn't help

DMARC stops exact-domain spoofing: a receiver checks that the visible From domain is aligned with a passing SPF or DKIM result.[^s1] RFC 9989, the May 2026 Standards Track revision that obsoletes RFC 7489, states plainly that DMARC does not address visually similar domain names and lists display-name attacks as out of scope.[^s1] A lookalike domain with its own valid SPF, DKIM and DMARC records therefore passes every check. Trailhead makes the same point from the defender's side: DMARC only protects your own domain and will not resolve every kind of spoofing or phishing.[^s5]

## Lookalike domains and Salesforce users

Salesforce's security team describes a current attack chain in which victims are steered to a fraudulent identity-provider login page, a phishing proxy relays their password and MFA prompt to the real SSO portal, and the attacker captures session cookies and tokens to export Salesforce data.[^s6] The fake page lives on a domain the attacker controls, which is why Salesforce recommends phishing-resistant MFA (FIDO2/WebAuthn security keys, platform authenticators or certificate-based authentication): those methods bind the login to the real site, so a kit on a fake domain cannot complete it, while push, SMS and TOTP codes can be relayed.[^s6] It also advises a call-back policy, since Salesforce IT support never asks users to log in during an unsolicited call.[^s6]

## Defending a brand

M3AAWG's brand-protection guidance recommends monitoring newly registered domains for lookalike names (for example through ICANN's zone-file service, certificate registrations or commercial feeds), triaging hits as benign, brand-infringing or malicious, and collecting evidence such as screenshots and lure emails before asking the registrar or hosting provider for a takedown.[^s3] Its suggested balance is to buy a limited number of the most suspect or useful variants defensively and monitor the rest, rather than trying to register every permutation.[^s3] The same guidance still recommends SPF, DKIM and DMARC on every owned domain, including non-sending ones, because they close off exact-domain spoofing even though they cannot stop lookalikes.[^s3][^s5]

## Connections

Lookalike domains are a delivery technique for `kt:phishing`, and a successful lure frequently leads to `kt:account-takeover` when stolen credentials or sessions are replayed against the org.[^s6] They **contrast with** `kt:email-spoofing`: spoofing forges a domain the attacker does not own and is countered by `kt:dmarc`, while a lookalike is genuinely owned and passes those checks.[^s1] The effective technical counter on the Salesforce side is `kt:multi-factor-authentication` with phishing-resistant `kt:security-keys`, which a fake domain cannot satisfy.[^s6] Teaching users to recognize the org's real `kt:my-domain` login address, and to confirm unexpected requests through a known channel, narrows the window a lookalike login page relies on.[^s5][^s6]

## Sources

[^s1]: IETF / RFC Editor, "RFC 9989: Domain-Based Message Authentication, Reporting, and Conformance (DMARC)". https://rfc-editor.org/rfc/rfc9989 (accessed 2026-12-07)
[^s2]: CISA, "Domain Doppelgänger". https://www.cisa.gov/resources-tools/services/domain-doppelganger (accessed 2026-12-07)
[^s3]: M3AAWG Brand SIG, "Keeping the Bad Actors Out: Attack Vectors and Mitigation". https://www.m3aawg.org/blog/keeping-the-bad-actors-out-attack-vectors-and-mitigation (accessed 2026-12-07)
[^s4]: Suzuki et al., "ShamFinder: An Automated Framework for Detecting IDN Homographs" (ACM IMC 2019). https://arxiv.org/pdf/1909.07539 (accessed 2026-12-07)
[^s5]: Trailhead, "Protect Your Brand and Reputation (Cyber Hygiene)". https://trailhead.salesforce.com/content/learn/modules/cyber-hygiene/protect-your-brand (accessed 2026-12-07)
[^s6]: Salesforce Security, "Protecting Salesforce Data After an Identity Compromise". https://www.salesforce.com/blog/protecting-salesforce-data-after-an-identity-compromise/ (accessed 2026-12-07)
