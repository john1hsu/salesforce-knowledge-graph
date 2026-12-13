---
id: kt:dane
type: ExternalConcept
title: DANE (DNS-Based Authentication of Named Entities)
aliases: [DANE, DNS-Based Authentication of Named Entities, TLSA records, SMTP DANE, RFC 6698, RFC 7672]
domain: security-and-sharing
summary: >-
  A family of IETF standards that lets a domain publish, in DNSSEC-signed TLSA records, which certificate or public
  key its TLS servers must present; applied to SMTP (RFC 7672) it gives mail transfer agents downgrade-resistant,
  authenticated TLS without relying on public certificate authorities.
release: "Winter '27"
status: concept
broader: [kt:email-security, kt:transport-layer-security]
related: [kt:mta-sts, kt:smtp-tls-reporting, kt:email-relay, kt:dnssec, kt:certificate-and-key-management]
relations:
  - {predicate: partOf, object: kt:email-security}
  - {predicate: dependsOn, object: kt:transport-layer-security}
  - {predicate: dependsOn, object: kt:dnssec}
  - {predicate: mitigates, object: kt:man-in-the-middle-attack}
  - {predicate: contrastsWith, object: kt:mta-sts}
sources:
  - id: s1
    title: "RFC 6698: The DNS-Based Authentication of Named Entities (DANE) Transport Layer Security (TLS) Protocol: TLSA"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc6698
    type: standards-body
    accessed: 2026-12-13
  - id: s2
    title: "RFC 7671: The DNS-Based Authentication of Named Entities (DANE) Protocol: Updates and Operational Guidance"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc7671
    type: standards-body
    accessed: 2026-12-13
  - id: s3
    title: "RFC 7672: SMTP Security via Opportunistic DANE Transport Layer Security (TLS)"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc7672.html
    type: standards-body
    accessed: 2026-12-13
  - id: s4
    title: "How SMTP DNS-based Authentication of Named Entities (DANE) works"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/purview/how-smtp-dane-works
    type: partner
    accessed: 2026-12-13
  - id: s5
    title: "Set Up Email Relay"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm
    type: official-docs
    accessed: 2026-12-13
created: 2026-12-13
---

# DANE (DNS-Based Authentication of Named Entities)

**DANE** is a set of IETF Standards Track specifications that bind a TLS server's certificate or public key to a domain name through DNS. The core document, RFC 6698 (August 2012), defines the **TLSA** resource record, which associates a server certificate or key with the name where the record is published.[^s1] RFC 7671 (October 2015) updates it with operational guidance, and RFC 7672, published the same month, applies it to server-to-server SMTP.[^s2][^s3] DANE is not a Salesforce feature. It matters to Salesforce practitioners because it is one of the two standards, alongside MTA-STS, that decide whether mail exchanged with an org's domains travels over authenticated TLS.

## How TLSA records work

A TLSA record lives at a name built from the port, the transport and the host, for example `_25._tcp.mail.example.com` for SMTP on port 25.[^s1] Its data has four fields:[^s1]

- **Certificate usage**: 0 (PKIX-TA, a CA constraint), 1 (PKIX-EE, a service certificate constraint), 2 (DANE-TA, a trust anchor assertion) or 3 (DANE-EE, a domain-issued certificate).[^s1]
- **Selector**: 0 matches the full certificate; 1 matches only the SubjectPublicKeyInfo (the public key).[^s1]
- **Matching type**: 0 is an exact match, 1 a SHA-256 hash and 2 a SHA-512 hash.[^s1]
- **Certificate association data**: the bytes or hash that the presented certificate must match.[^s1]

Trust comes from DNSSEC, not from a certificate authority. A client must use only TLSA records whose DNSSEC validation is secure; a bogus result must stop or abort TLS, and insecure or indeterminate records count as unusable.[^s1] With usage 3, the server counts as authenticated even if no name in its certificate matches, and the certificate's expiry date is ignored, because validity is carried by the DNSSEC signatures on the record.[^s2] RFC 7671 recommends that most sites publish `3 1 1` records (DANE-EE, SPKI, SHA-256) and that clients support only usages 2 and 3.[^s2]

## DANE for SMTP

Ordinary STARTTLS is opportunistic: an attacker on the path can strip the TLS offer or redirect the session. Under RFC 7672, a sending server looks up the destination's MX records and then the TLSA records at `_25._tcp` on each MX host, with both lookups validated by a security-aware resolver.[^s3] If usable TLSA records exist, the sender must use TLS and must authenticate the server against them; when that fails it moves to the next MX host or delays delivery rather than falling back to cleartext.[^s3] The RFC describes the result as resistant to downgrade and man-in-the-middle attacks.[^s3] When a domain publishes no TLSA records, senders keep using pre-DANE opportunistic TLS, and RFC 7672 says port-25 records should not use the PKIX usages 0 or 1.[^s3]

## Gotchas

- Without DNSSEC on both the MX zone and the TLSA records, DANE gives no protection, since forged MX answers could point senders elsewhere.[^s3][^s4]
- Never publish validated TLSA records for a mail server that does not support TLS; senders will refuse to deliver to it.[^s3]
- Key rotation needs care: publish the new key's record alongside the old one and let caches expire before switching certificates, or mail will defer.[^s2]
- Microsoft's Exchange Online, for example, treats usage 0 or 1 records as unusable and retries failed DANE deliveries for 24 hours before bouncing.[^s4]

## DANE and Salesforce

Salesforce's email relay settings control how an org's outbound mail negotiates TLS with a relay host. The Set Up Email Relay page offers modes from Off through Preferred and Required to Preferred Verify and Required Verify. The two Verify modes check that the relay's certificate is signed by a valid certificate authority and that its common name matches; the page does not mention DANE or DNSSEC.[^s5] In practice, DANE enters a Salesforce design through the mail systems on either side of the org: the corporate relay or the recipient's mail provider. Major providers such as Exchange Online validate DANE on outbound mail by default and let customers enable it for inbound mail.[^s4] Architects who route Salesforce mail through their own relay can apply DANE there.

## Connections

`kt:dane` is **part of** `kt:email-security`, covering how mail servers protect SMTP between themselves.[^s3] It **depends on** `kt:transport-layer-security` for the encrypted session and on `kt:dnssec` for trust in the records, and it **mitigates** `kt:man-in-the-middle-attack` by preventing STARTTLS downgrade and MX redirection.[^s1][^s3] It **contrasts with** `kt:mta-sts`, which reaches a similar goal with an HTTPS-hosted policy and public CA certificates instead of DNSSEC.[^s4] It is **related** to `kt:smtp-tls-reporting`, the reporting companion of transport-security policies, and it meets Salesforce at `kt:email-relay`, whose TLS verification relies on CA-signed certificates.[^s5] Rolling TLSA records with certificates is a `kt:certificate-and-key-management` task.[^s2]

## Sources

[^s1]: IETF / RFC Editor, "RFC 6698: The DNS-Based Authentication of Named Entities (DANE) Transport Layer Security (TLS) Protocol: TLSA". https://www.rfc-editor.org/rfc/rfc6698 (accessed 2026-12-13)
[^s2]: IETF / RFC Editor, "RFC 7671: The DNS-Based Authentication of Named Entities (DANE) Protocol: Updates and Operational Guidance". https://rfc-editor.org/rfc/rfc7671 (accessed 2026-12-13)
[^s3]: IETF / RFC Editor, "RFC 7672: SMTP Security via Opportunistic DANE Transport Layer Security (TLS)". https://www.rfc-editor.org/rfc/rfc7672.html (accessed 2026-12-13)
[^s4]: Microsoft Learn, "How SMTP DNS-based Authentication of Named Entities (DANE) works". https://learn.microsoft.com/en-us/purview/how-smtp-dane-works (accessed 2026-12-13)
[^s5]: Salesforce Help, "Set Up Email Relay". https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm (accessed 2026-12-13)
