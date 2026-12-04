---
id: kt:email-spoofing
type: ExternalConcept
title: Email Spoofing
aliases: [spoofed email, sender spoofing, address spoofing, forged sender, From header spoofing]
domain: security-and-sharing
summary: >-
  The forging of an email's sender identity so a message appears to come from a domain or person it did not come
  from, usually to support phishing; SPF, DKIM and DMARC are the standard DNS-based countermeasures, and Salesforce
  enforces sending-domain verification so orgs cannot send as domains they have not proven they control.
release: "Winter '27"
status: concept
broader: [kt:phishing]
related: [kt:sender-policy-framework, kt:dkim-keys, kt:email-domain-verification, kt:email-administration, kt:account-takeover, kt:dmarc]
relations:
  - {predicate: contrastsWith, object: kt:lookalike-domains}
sources:
  - id: s1
    title: "RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc7489.txt
    type: standards-body
    accessed: 2026-12-04
  - id: s2
    title: "NIST SP 800-177 Rev. 1: Trustworthy Email"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-177r1.pdf
    type: government
    accessed: 2026-12-04
  - id: s3
    title: "Spring '26 Email-Sending Domain Verification Requirement"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005316090
    type: official-docs
    accessed: 2026-12-04
  - id: s4
    title: "Why Emails Sent from Salesforce Are Rejected or Marked as Spam and How SPF and DKIM Fix It"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=005224850
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Remove noreply@salesforce.com or 'Sent on Behalf of' from Salesforce Outgoing Emails"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000383125
    type: official-docs
    accessed: 2026-12-04
  - id: s6
    title: "Protect Your Brand and Reputation (Cyber Hygiene)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cyber-hygiene/protect-your-brand
    type: official-learning
    accessed: 2026-12-04
created: 2026-12-04
---

# Email Spoofing

**Email spoofing** is sending a message that claims to come from an address or domain the sender does not control. NIST's *Trustworthy Email* guidance (SP 800-177 Rev. 1, February 2019) treats unauthorized mail from a valid domain, which it calls address spoofing, as a distinct threat, and states that its recommendations aim to reduce the risk of spoofed email being used as an attack vector.[^s2] The DMARC specification names reducing the volume of successfully delivered spoofed email as a core goal and says its main target is spoofed transactional mail used for phishing.[^s1]

## How it works

Internet mail carries two sender identities. The SMTP envelope sender (`RFC5321.MailFrom`, the return path) and the `HELO` name are used between servers, while the `RFC5322.From` header is what the recipient's mail client shows.[^s1] RFC 7489 notes that these may be different domains and are typically not visible to the end user, which is what makes forging the visible From address effective.[^s1] NIST illustrates the same split between the SMTP envelope and the message header when introducing SPF.[^s2]

Spoofing comes in several forms, and the standard defences cover only some of them:

- **Exact-domain spoofing** forges the real domain in the From header; this is the case DMARC is designed to stop.[^s1][^s6]
- **Display-name attacks** put a trusted name in front of an unrelated address; DMARC lists them as out of scope.[^s1]
- **Lookalike or cousin domains** register visually similar names; DMARC explicitly does not address them.[^s1]

## Countermeasures

NIST describes SPF, DKIM and DMARC as the sender-authentication mechanisms: SPF lets a domain assert its authorized sending hosts, DKIM lets a domain sign messages, and DMARC lets the domain owner state how failing mail should be handled.[^s2] DMARC policy is published as a DNS TXT record at `_dmarc` under the From domain.[^s1] A receiver then compares the From domain with the SPF and DKIM results; a message passes only if at least one passing identifier is aligned with it.[^s1] Alignment is relaxed by default (same organizational domain) or strict (exact domain match), and a valid DKIM signature from an unrelated domain is not enough.[^s1]

Trailhead's cyber-hygiene module stresses that DMARC only protects against spoofing of your own domain, needs both sender and receiver to take part, and should be set for every domain an organization owns.[^s6]

## Spoofing and mail sent from Salesforce

When Salesforce sends mail as a user, its servers are sending on behalf of the customer's domain, so receivers apply the same anti-spoofing checks. Salesforce says recipient servers such as Gmail now expect SPF and DKIM on the sending domain, and mail without them is more likely to be filtered or rejected.[^s4] Its older workaround, the Email Security Compliance settings, rewrites the envelope sender to a `bnc.salesforce.com` address and, with Sender ID compliance, adds a `no-reply@salesforce.com` Sender value that some clients display as "sent on behalf of".[^s4][^s5] Once SPF and DKIM are in place, Salesforce recommends turning off bounce management and the standard-security-mechanisms compliance setting.[^s4]

Since Spring '26, Salesforce also blocks sends from unverified domains: the domain after the `@` must have an active DKIM key or be listed and verified under Authorized Email Domains, including for system-generated mail.[^s3] Blocked sends show an unauthorized-domain error in the composer, while Apex, flows and alerts can fail silently, so admins check email logs for the "Delivery not authorized" bounce.[^s3] For users on public domains or Experience Cloud sites, a substitute-address setting sends from a Salesforce-owned `sfcustomeremail.com` address instead.[^s3]

## Connections

Email spoofing sits under `kt:phishing`, the attack it most often supports.[^s1] It is the threat mitigated by `kt:sender-policy-framework`, `kt:dkim-keys` and `kt:email-domain-verification`, and by the `kt:dmarc` alignment check that builds on SPF and DKIM.[^s2][^s3] The related settings live in `kt:email-administration` under Deliverability.[^s4][^s5] Successful phishing is a common route to `kt:account-takeover`, since Trailhead notes that most cyberattacks begin with phishing.[^s6] It **contrasts with** `kt:lookalike-domains`, a neighbouring impersonation technique that sender authentication cannot catch because the attacker really owns the lookalike domain.[^s1]

## Sources

[^s1]: IETF / RFC Editor, "RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)". https://www.rfc-editor.org/rfc/rfc7489.txt (accessed 2026-12-04)
[^s2]: NIST, "NIST SP 800-177 Rev. 1: Trustworthy Email". https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-177r1.pdf (accessed 2026-12-04)
[^s3]: Salesforce Help, "Spring '26 Email-Sending Domain Verification Requirement". https://help.salesforce.com/apex/HTViewSolution?id=005316090 (accessed 2026-12-04)
[^s4]: Salesforce Help, "Why Emails Sent from Salesforce Are Rejected or Marked as Spam and How SPF and DKIM Fix It". https://help.salesforce.com/apex/HTViewSolution?id=005224850 (accessed 2026-12-04)
[^s5]: Salesforce Help, "Remove noreply@salesforce.com or 'Sent on Behalf of' from Salesforce Outgoing Emails". https://help.salesforce.com/apex/HTViewSolution?id=000383125 (accessed 2026-12-04)
[^s6]: Trailhead, "Protect Your Brand and Reputation (Cyber Hygiene)". https://trailhead.salesforce.com/content/learn/modules/cyber-hygiene/protect-your-brand (accessed 2026-12-04)
