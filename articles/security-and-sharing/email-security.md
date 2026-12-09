---
id: kt:email-security
type: ExternalConcept
title: Email Security
aliases: [trustworthy email, email protection, securing email]
domain: security-and-sharing
summary: >-
  The set of controls that protect email's integrity, confidentiality and availability: sending-domain authentication
  (SPF, DKIM, DMARC), transport encryption between mail servers (STARTTLS, DANE, MTA-STS) and message-level signing or
  encryption (S/MIME, OpenPGP); in Salesforce it shows up in sender authentication and in the TLS settings of email relay.
release: "Winter '27"
status: concept
broader: [kt:information-security]
related: [kt:email-relay, kt:transport-layer-security]
relations:
  - {predicate: hasPart, object: kt:email-authentication}
  - {predicate: hasPart, object: kt:mta-sts}
  - {predicate: mitigates, object: kt:phishing}
  - {predicate: mitigates, object: kt:email-spoofing}
sources:
  - id: s1
    title: "NIST SP 800-177 Rev. 1: Trustworthy Email"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-177r1.pdf
    type: standards-body
    accessed: 2026-12-09
  - id: s2
    title: "RFC 8461: SMTP MTA Strict Transport Security (MTA-STS)"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc8461.html
    type: standards-body
    accessed: 2026-12-09
  - id: s3
    title: "BOD 18-01: Enhance Email and Web Security"
    publisher: CISA
    url: https://cisa.gov/binding-operational-directive-18-01
    type: government
    accessed: 2026-12-09
  - id: s4
    title: "Set Up Email Relay"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm
    type: official-docs
    accessed: 2026-12-09
created: 2026-12-09
---

# Email Security

**Email security** is the practice of protecting email against forgery, tampering, eavesdropping and abuse. NIST's *Trustworthy Email* guidance (SP 800-177 Rev. 1, February 2019) organizes the field into three groups of controls: authenticating the sending domain (SPF, DKIM and DMARC), securing the transmission between servers (TLS and related certificate protocols), and securing the message content itself (S/MIME).[^s1]

## Threats

NIST groups email threats by the security property they attack.[^s1] Integrity threats include spoofed sender addresses, tampering with messages in transit, DNS cache poisoning and phishing or spear phishing. Confidentiality threats are about mail being read in transit or at rest. Availability threats include email bombing and unsolicited bulk email (spam).[^s1]

## Domain authentication

SPF lets a domain publish which hosts may send its mail, DKIM attaches a signature verifiable with a key published in DNS, and DMARC ties both results to the visible From domain and lets the owner publish a policy for failures.[^s1] Government mandates show how these are rolled out in practice: CISA's Binding Operational Directive 18-01 required US federal agencies to publish valid SPF and DMARC records within 90 days, starting with a monitoring policy of `p=none` plus a report recipient, and to move every second-level domain to a DMARC policy of `reject` within one year.[^s3]

## Transport security: hop by hop

STARTTLS upgrades an SMTP connection to TLS. NIST recommends that TLS-capable servers offer STARTTLS and that clients attempt to use it, and that only TLS versions approved in NIST SP 800-52 be used.[^s1] The weakness is that STARTTLS is usually opportunistic: an attacker in the path can strip the server's offer, and many mail servers fall back to cleartext when certificate validation fails.[^s1] BOD 18-01 also required agencies to offer STARTTLS on internet-facing mail servers and to disable SSLv2, SSLv3, 3DES and RC4.[^s3]

Two mechanisms let a receiving domain signal that TLS must be used. DANE publishes certificate information in DNSSEC-signed records, while MTA-STS (RFC 8461, September 2018) publishes a policy over HTTPS instead, which avoids the DNSSEC dependency at the cost of some exposure to malicious downgrades.[^s2] An MTA-STS domain advertises a TXT record at `_mta-sts.<domain>` and serves its policy at a well-known path on an `mta-sts` host; the policy mode is `enforce`, `testing` or `none`, and in enforce mode a sender must not deliver to a server that fails MX matching, certificate validation or STARTTLS.[^s2] NIST recommends that receiving domains deploy DANE, MTA-STS or both for every server in their MX set.[^s1]

## Message-level protection: end to end

TLS between servers protects each hop but not the message once it is stored. Senders who need mailbox-to-mailbox assurance can sign or encrypt the message itself; NIST names S/MIME as its recommended protocol for end-to-end email authentication and confidentiality, and it also covers OpenPGP.[^s1]

## Email security in Salesforce

Salesforce orgs send a large volume of system and user email, so the same layers apply. Domain authentication is handled through SPF records and DKIM keys for each sending domain (see `kt:email-authentication`). Transport security becomes an explicit choice when an org routes its mail through the company's own SMTP server with email relay.[^s4] The relay's TLS Setting has five values: Off, Preferred (the default, which upgrades to TLS when the remote server supports it and otherwise continues unencrypted), Required, Preferred Verify and Required Verify.[^s4] The two Verify options also check that a valid certificate authority signed the server certificate and that its common name matches; with Required Verify, Salesforce drops the session without delivering if any check fails.[^s4]

Gotchas from the relay documentation: TLS verification needs an MX or A record for the relay hostname in public DNS, because CNAME records cannot be used for relays with TLS verification; enabling SMTP authentication switches the TLS Setting to Required Verify; and relaying is supported only on ports 25, 587, 10025 and 11025.[^s4] Salesforce also recommends sending a test message after every relay configuration change.[^s4]

## Connections

`kt:email-security` sits under the broader discipline `kt:information-security`. It **has part** `kt:email-authentication`, the SPF/DKIM/DMARC layer, and `kt:mta-sts`, the policy mechanism that makes server-to-server TLS mandatory.[^s1][^s2] Together these controls **mitigate** `kt:email-spoofing` and `kt:phishing`, the integrity threats NIST highlights.[^s1] It is related to `kt:transport-layer-security`, the protocol that STARTTLS, DANE and MTA-STS all build on, and to `kt:email-relay`, the Salesforce feature where admins choose how strictly TLS is enforced for outbound mail.[^s1][^s4]

## Sources

[^s1]: NIST, "NIST SP 800-177 Rev. 1: Trustworthy Email". https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-177r1.pdf (accessed 2026-12-09)
[^s2]: IETF / RFC Editor, "RFC 8461: SMTP MTA Strict Transport Security (MTA-STS)". https://www.rfc-editor.org/rfc/rfc8461.html (accessed 2026-12-09)
[^s3]: CISA, "BOD 18-01: Enhance Email and Web Security". https://cisa.gov/binding-operational-directive-18-01 (accessed 2026-12-09)
[^s4]: Salesforce Help, "Set Up Email Relay". https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm (accessed 2026-12-09)
