---
id: kt:transport-layer-security
type: ExternalConcept
title: Transport Layer Security
aliases: [TLS, TLS 1.2, TLS 1.3, SSL/TLS, encryption in transit]
domain: security-and-sharing
summary: >-
  The IETF protocol that authenticates the server (and optionally the client) and encrypts and integrity-protects
  traffic between two endpoints. Salesforce services accept TLS 1.2 and 1.3 only, negotiate the strongest version and
  cipher suite the client offers, and recommend moving off RSA key exchange toward TLS 1.3.
release: "Winter '27"
exam_checked: 2027-01-01
status: concept
broader: [kt:cryptography]
related: [kt:mutual-tls-authentication, kt:bearer-token-security, kt:login-history, kt:hyperforce, kt:certificate-and-key-management]
relations:
  - {predicate: consumedBy, object: kt:email-relay}
  - {predicate: consumedBy, object: kt:salesforce-edge-network}
  - {predicate: mitigates, object: kt:man-in-the-middle-attack}
sources:
  - id: s1
    title: "Salesforce Services and Marketing Cloud Supported TLS Cipher Suites (knowledge article 000380977)"
    publisher: Salesforce
    url: https://help.salesforce.com/HTViewSolution?id=000221207
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Salesforce Recommends Transitioning from RSA Key Exchanges to TLS 1.3"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/rsa-key-exchange/
    type: official-blog
    accessed: 2026-12-07
  - id: s3
    title: "Set Up Email Relay"
    publisher: Salesforce
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3"
    publisher: IETF
    url: https://www.rfc-editor.org/rfc/rfc8446
    type: standards-body
    accessed: 2026-12-07
  - id: s5
    title: "RFC 8996: Deprecating TLS 1.0 and TLS 1.1"
    publisher: IETF
    url: https://rfc-editor.org/rfc/rfc8996.html
    type: standards-body
    accessed: 2026-12-07
  - id: s6
    title: "NIST SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of TLS Implementations"
    publisher: NIST
    url: https://csrc.nist.gov/pubs/sp/800/52/r2/Final
    type: government
    accessed: 2026-12-07
created: 2026-12-07
---

# Transport Layer Security

Transport Layer Security (TLS) is the IETF protocol that lets a client and server talk over an untrusted network while getting three guarantees: the server is authenticated (the client can be too), the data is confidential, and tampering is detected, even when an attacker fully controls the network path.[^s4] It is the successor to SSL and is what puts the "S" in HTTPS. Every connection to a Salesforce org, whether a browser session, an API call or an integration, rides on TLS, so its version and cipher-suite choices are a baseline security control rather than a feature anyone switches on.[^s1]

## How it works

A TLS connection starts with a handshake in which the two sides agree on a protocol version and cipher suite, exchange key material, and the server proves its identity with an X.509 certificate.[^s4] TLS 1.3, published as RFC 8446 in August 2018, cut the full handshake to one round trip: the client sends its key share in the first message, and everything the server sends after its ServerHello is already encrypted. An optional 0-RTT mode lets a returning client send data in its first flight, but that early data gives up forward secrecy and replay protection.[^s4] TLS 1.3 also pruned legacy options: only AEAD ciphers remain, and static RSA and static Diffie-Hellman key exchange, compression and custom DHE groups are gone.[^s4] The RFC Editor now marks RFC 8446 as obsoleted by RFC 9846, the revised TLS 1.3 specification.[^s4]

Older versions are formally retired. RFC 8996 (March 2021, part of BCP 195) moved TLS 1.0 and 1.1 to Historic status and says implementations must not negotiate them; it also deprecates DTLS 1.0.[^s5] For US federal systems, NIST SP 800-52 Rev. 2 requires TLS 1.2 with FIPS-based cipher suites on all government servers and clients, and required TLS 1.3 support by January 1, 2024.[^s6] NIST's planning note of November 2026 says the guideline will be revised as SP 800-52r3, aligning with RFC 9846 and a 128-bit minimum security level.[^s6]

## TLS on Salesforce

Salesforce's help article on cipher suites states that Salesforce services and Marketing Cloud support TLS 1.2 and 1.3 and no longer support TLS 1.0 or 1.1.[^s1] Servers pick the newest version and strongest cipher suite the client can negotiate. For TLS 1.2 the preferred suites are four ECDHE-RSA suites with forward secrecy, followed by six RSA key-exchange suites kept for compatibility. For TLS 1.3, Hyperforce-hosted services offer AES-GCM, AES-CCM and ChaCha20-Poly1305 suites, the last one excluded in GovCloud.[^s1]

In a November 2024 post, Salesforce recommended that customers move away from RSA key exchange and adopt TLS 1.3, which it serves for incoming connections to Hyperforce and to orgs using the Salesforce Edge Network.[^s2] TLS 1.2 stays supported because its ECDHE suites meet perfect forward secrecy; Salesforce advises AES with 128- or 256-bit keys, ECDHE, and preferably GCM.[^s2] Admins can find clients still using RSA by looking in Login History for TLSv1.2 logins whose cipher suite lacks "ECDHE".[^s2]

For outbound mail, Email Relay exposes five TLS modes. Off sends in clear text. Preferred, the default, upgrades to TLS when possible. Required refuses delivery without TLS. Preferred Verify and Required Verify also check that the relay's certificate is CA-signed and matches the host name.[^s3]

## Limits and gotchas

- **Old clients break first.** Integrations on runtimes that cannot negotiate TLS 1.2 or later cannot connect at all, because TLS 1.0 and 1.1 are unsupported.[^s1][^s5]
- **RSA suites are the next to go.** Dropping RSA key exchange may disrupt clients that support only those suites, so check Login History before tightening policies.[^s2]
- **Encrypted is not verified.** Email Relay's Preferred and Required modes encrypt the session but do not validate the certificate; only the Verify modes guard against an impostor relay.[^s3]
- **0-RTT trades safety for speed.** Early data in TLS 1.3 can be replayed, so it suits only idempotent requests.[^s4]

## When it matters

TLS is not optional on Salesforce, but architects still make choices around it: which runtimes integration clients use, whether outbound mail must use verified TLS, whether to require client certificates through mutual TLS, and whether a regulated workload must follow NIST's TLS guidance.[^s1][^s3][^s6] Server-only TLS authenticates Salesforce to the caller; mutual TLS adds client authentication on top.[^s4]

## Connections

TLS sits under **cryptography** as its most widely deployed protocol and **mitigates man-in-the-middle attacks** by authenticating the server and protecting traffic in transit.[^s4] It is **consumed by Email Relay**, whose TLS modes decide how mail leaves Salesforce, and by the **Salesforce Edge Network** and **Hyperforce**, which serve TLS 1.3.[^s2][^s3] **Mutual TLS authentication** extends the handshake with client certificates managed in **Certificate and Key Management**, and **bearer token security** depends on TLS because a bearer token is only as safe as the channel carrying it.[^s4] **Login History** records the TLS protocol and cipher suite of each login, which is how admins find clients that need upgrading.[^s2]

## Sources

[^s1]: Salesforce Help, "Salesforce Services and Marketing Cloud Supported TLS Cipher Suites" (knowledge article 000380977, published Nov 16, 2026). https://help.salesforce.com/HTViewSolution?id=000221207 (accessed 2026-12-07)
[^s2]: Salesforce, "Salesforce Recommends Transitioning from RSA Key Exchanges to TLS 1.3" (2024-11-12). https://www.salesforce.com/blog/rsa-key-exchange/ (accessed 2026-12-07)
[^s3]: Salesforce Help, "Set Up Email Relay". https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm (accessed 2026-12-07)
[^s4]: IETF, "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3" (August 2018). https://www.rfc-editor.org/rfc/rfc8446 (accessed 2026-12-07)
[^s5]: IETF, "RFC 8996: Deprecating TLS 1.0 and TLS 1.1" (March 2021). https://rfc-editor.org/rfc/rfc8996.html (accessed 2026-12-07)
[^s6]: NIST, "SP 800-52 Rev. 2: Guidelines for the Selection, Configuration, and Use of Transport Layer Security (TLS) Implementations" (August 2019). https://csrc.nist.gov/pubs/sp/800/52/r2/Final (accessed 2026-12-07)
