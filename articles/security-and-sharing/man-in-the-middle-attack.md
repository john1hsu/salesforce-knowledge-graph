---
id: kt:man-in-the-middle-attack
type: Concept
title: Man-in-the-Middle Attack
aliases: [MitM attack, MITM, person-in-the-middle attack, adversary-in-the-middle, on-path attack]
domain: security-and-sharing
summary: >-
  An attack in which an adversary sits between two communicating parties to intercept and possibly alter the data
  passing between them. On Salesforce, it is the main reason the Secure Coding Guide requires HTTPS, TLS 1.2 or
  higher, and certificate validation on every channel.
release: "Winter '27"
status: concept
broader: [kt:secure-coding]
related: [kt:transport-layer-security, kt:cryptography, kt:named-credentials, kt:appexchange-security-review, kt:phishing]
relations:
  - {predicate: causes, object: kt:data-breach-risk}
  - {predicate: dependsOn, object: kt:certificate-and-key-management}
  - {predicate: contrastsWith, object: kt:clickjacking}
sources:
  - id: s1
    title: "man in the middle attack (MitM) — Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/man_in_the_middle_attack/
    type: standards-body
    accessed: 2026-12-11
  - id: s2
    title: "Secure Coding Secure Communications"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/secure-coding/guide/secure-coding-secure-communications.html
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "Secure Communication (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/secure-code-violation-communication.html
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "RFC 6797: HTTP Strict Transport Security (HSTS)"
    publisher: IETF
    url: https://www.rfc-editor.org/rfc/rfc6797
    type: standards-body
    accessed: 2026-12-11
created: 2026-12-11
---

# Man-in-the-Middle Attack

A **man-in-the-middle (MitM) attack** is one in which an adversary positions itself between two parties that believe they are talking directly, so that it can intercept, and often change, the data travelling between them.[^s1] NIST's glossary gives this definition in two publications and, in an identity context, places the attacker between a claimant and a verifier, or between a subscriber and a credential service provider.[^s1] NIST also files the term under the gender-neutral heading "person-in-the-middle".[^s1]

## How the attack works

A MitM attacker can be **passive**, simply reading traffic, or **active**, rewriting or redirecting it. RFC 6797 describes both: a passive attacker on a shared or wireless network can capture session cookies that lack the `Secure` attribute, while an active attacker can impersonate DNS, spoof network frames or run an "evil twin" access point.[^s4] Once in the path, the attacker can steal credentials or tokens, replay requests, inject content, or push the two ends into a weaker protocol, which is called a **downgrade attack**.[^s4][^s2]

Encryption alone does not stop an active attacker. The defense works only if the client also **authenticates** the server, which in practice means checking that the certificate is valid, trusted and issued for the expected host name.[^s2] RFC 6797 names the human side of this problem "click-through insecurity": users who dismiss certificate warnings hand the attacker the connection, so HSTS-compliant browsers must not let users click through such warnings.[^s4]

## The Salesforce angle

Salesforce's Secure Coding Guide lists MitM attacks first among the threats behind its secure communications rules, together with interception, tampering, replay, downgrade attacks and calls to untrusted endpoints.[^s2] The rules it sets are direct:[^s2]

- Use HTTPS for every communication; HTTP, FTP and Telnet are not permitted.[^s2]
- Require TLS 1.2 or higher and prefer TLS 1.3; SSL, TLS 1.0 and TLS 1.1 are not permitted.[^s2]
- Outbound HTTPS calls must present valid, trusted server certificates, and code must never disable certificate or host-name validation.[^s2]

The guide applies these per channel. Visualforce pages must be HTTPS only, and Visualforce cookies that carry sensitive data need the `Secure` attribute. Aura and LWC must load external resources over HTTPS and also register the domain as a CSP Trusted Site, because HTTPS alone doesn't grant access. Apex callouts must validate certificates on every connection and should use a Named Credential, falling back to Remote Site Settings only when a named credential doesn't apply.[^s2] The guide also tells teams to confirm that external systems support TLS 1.2 or higher and to fix legacy integrations that still use insecure protocols.[^s2]

For AppExchange partners, the ISVforce guide treats insecure transport as a security review violation. A solution must be reachable only over secure connections such as HTTPS and SFTP, must avoid plain HTTP and FTP, should use secure TLS versions with weak ciphers disabled and long keys, and should redirect HTTP to HTTPS.[^s3] To block MitM downgrade attacks it recommends HTTP Strict Transport Security (HSTS).[^s3]

## HSTS and its limit

HSTS, standardized in RFC 6797 (November 2012, Proposed Standard), lets a site declare through a `Strict-Transport-Security` response header that browsers must reach it only over secure connections.[^s4] The required `max-age` sets how many seconds the browser remembers the policy, and the optional `includeSubDomains` extends it to subdomains, which can break any subdomain that still serves only HTTP.[^s4] Its known gap is the very first visit: before a browser has seen the header, an attacker can still intercept the plain-HTTP request. The RFC calls this the bootstrap MitM vulnerability and discusses user-declared and preloaded HSTS host lists as ways to narrow it.[^s4] RFC 6797 also says HSTS does not address phishing or malware.[^s4]

## Gotchas

- A test-only setting that skips certificate checks in an integration is a MitM hole in production; Salesforce forbids turning off transport-security validation.[^s2]
- HTTPS for the page is not enough if an included script or stylesheet loads over HTTP; RFC 6797 cites such mixed content as a way an otherwise secure site gets compromised.[^s4]
- Supporting TLS 1.2 on the Salesforce side does not protect a callout if the external endpoint still negotiates older protocols, so endpoint configuration must be checked as well.[^s2]

## Connections

MitM sits under `kt:secure-coding` because the Secure Coding Guide frames its secure communications rules around it.[^s2] `kt:transport-layer-security` and, more broadly, `kt:cryptography` are the controls that mitigate it, and the protection **depends on** server certificates being valid and trusted, which ties it to `kt:certificate-and-key-management`.[^s2] `kt:named-credentials` is the recommended way to configure Apex callouts so that endpoints and authentication are managed centrally over HTTPS.[^s2] The `kt:appexchange-security-review` checks partner solutions for insecure communication, including HSTS.[^s3] It **contrasts with** `kt:clickjacking`, which deceives the user in the browser rather than sitting on the network path, and it is distinct from `kt:phishing`, which RFC 6797 explicitly leaves outside HSTS's threat model.[^s4] A successful attack can **cause** `kt:data-breach-risk` through stolen credentials or session cookies.[^s4]

## Sources

[^s1]: NIST Computer Security Resource Center, "man in the middle attack (MitM)", Glossary (definitions from NIST SP 1800-21B and NISTIR 7711). https://csrc.nist.gov/glossary/term/man_in_the_middle_attack/ (accessed 2026-12-11)
[^s2]: Salesforce Developers, "Secure Coding Secure Communications", Secure Coding Guide. https://developer.salesforce.com/docs/platform/secure-coding/guide/secure-coding-secure-communications.html (accessed 2026-12-11)
[^s3]: Salesforce Developers, "Secure Communication", ISVforce Guide. https://developer.salesforce.com/docs/platform/isvforce/guide/secure-code-violation-communication.html (accessed 2026-12-11)
[^s4]: IETF, "RFC 6797: HTTP Strict Transport Security (HSTS)". https://www.rfc-editor.org/rfc/rfc6797 (accessed 2026-12-11)
