---
id: kt:dnssec
type: ExternalConcept
title: DNSSEC (DNS Security Extensions)
aliases: [DNSSEC, DNS Security Extensions, Domain Name System Security Extensions, signed DNS zones, RFC 4033, BCP 237]
domain: security-and-sharing
summary: >-
  A set of IETF extensions to the Domain Name System that add digital signatures to DNS data, so a validating
  resolver can confirm that an answer came from the zone owner and was not altered in transit; it authenticates
  DNS data but does not encrypt it or protect against denial of service.
release: "Winter '27"
status: concept
broader: [kt:domain-name-system]
related: [kt:dane, kt:dkim-keys, kt:email-security, kt:zero-trust-architecture, kt:transport-layer-security]
relations:
  - {predicate: enables, object: kt:dane}
  - {predicate: mitigates, object: kt:man-in-the-middle-attack}
  - {predicate: contrastsWith, object: kt:transport-layer-security}
sources:
  - id: s1
    title: "RFC 4033: DNS Security Introduction and Requirements"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc4033
    type: standards-body
    accessed: 2026-12-14
  - id: s2
    title: "RFC 9364: DNS Security Extensions (DNSSEC) (BCP 237)"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc9364.html
    type: standards-body
    accessed: 2026-12-14
  - id: s3
    title: "NIST SP 800-81 Rev. 3, Secure Domain Name System (DNS) Deployment Guide"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/pubs/sp/800/81/r3/final
    type: government
    accessed: 2026-12-14
  - id: s4
    title: "NIST Publishes SP 800-81r3: Secure Domain Name System (DNS) Deployment Guide final version"
    publisher: NIST
    url: https://www.nist.gov/news-events/news/2026/03/secure-domain-name-system-dns-deployment-guide-final-publication
    type: government
    accessed: 2026-12-14
  - id: s5
    title: "Deploying DNSSEC in a large enterprise"
    publisher: APNIC Blog (guest post by a Salesforce DNS engineer)
    url: https://blog.apnic.net/2020/02/26/deploying-dnssec-in-a-large-enterprise/
    type: community
    accessed: 2026-12-14
  - id: s6
    title: "Unable to Activate the DKIM Keys in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000391930
    type: official-docs
    accessed: 2026-12-14
created: 2026-12-14
---

# DNSSEC (DNS Security Extensions)

**DNSSEC** is the family of IETF specifications that lets the owner of a DNS zone sign its records so that resolvers can check them. The core definition is the trio RFC 4033, 4034 and 4035, published in March 2005; RFC 4033 is the introduction and requirements document.[^s1] In February 2023, RFC 9364 (BCP 237) declared DNSSEC the best current practice for origin authentication of DNS data and listed the documents that now make up the protocol, adding the omnibus update RFC 6840 as a core document.[^s2] DNSSEC is not a Salesforce feature. It matters to Salesforce practitioners because email authentication, DANE and domain-based trust all depend on DNS answers that can be forged if they are not signed.

## What it protects (and what it does not)

DNSSEC gives DNS data two guarantees: **origin authentication** (the answer really came from the zone) and **integrity** (it was not changed on the way). It also provides **authenticated denial of existence**, so a resolver can prove that a name or record type truly does not exist.[^s1] RFC 4033 is equally clear about the limits. DNSSEC offers no confidentiality and no access control, so anyone on the path can still read queries and answers. It also gives no protection against denial-of-service attacks and even adds a new kind of cryptographic denial-of-service risk.[^s1] Encrypting DNS queries is a separate job: NIST's 2026 deployment guide treats DNSSEC as the integrity and authenticity control for authoritative DNS, and handles confidentiality of client queries as a separate recursive-DNS topic.[^s4]

## How it works

DNSSEC adds four resource record types: **RRSIG** (a signature over a set of records), **DNSKEY** (a zone's public key), **DS** (delegation signer, a hash of a child zone's key held in the parent zone) and **NSEC** (which proves what does not exist). It also adds two header bits, CD and AD.[^s1] A validating resolver builds an **authentication chain** from a configured **trust anchor** down through DNSKEY and DS records to the signed answer. It then labels the result **Secure**, **Insecure** (provably unsigned), **Bogus** (signatures fail) or **Indeterminate**.[^s1] Later work made NSEC3, a hashed form of denial of existence, as much a part of DNSSEC as NSEC. Signing algorithms have also moved on: ECDSA and EdDSA are now widely used, RSA remains common and DSA can be ignored.[^s2]

## Adoption and operational gotchas

Adoption is still low. RFC 9364 cites an estimate that fewer than 10% of website domain names are signed, and it warns that several DNSSEC RFCs carry significant errata.[^s2] NIST SP 800-81 Revision 3, finalized in March 2026 and superseding SP 800-81-2, places DNSSEC within a wider DNS security program that also covers protective DNS, encrypted DNS and logging, as part of a zero trust or defense-in-depth approach.[^s3]

Salesforce's own DNS team described what signing large, fast-changing production zones involves. No single managed DNS provider met all of their needs. Multi-provider signing required each provider to import the others' zone-signing keys. Moving a live signed zone between providers took a careful sequence, with DS records published only after the new provider was signing.[^s5] The team also found NSEC3 hard to debug, and saw a public resolver fail to validate CNAMEs crossing zone boundaries and mixed secure and insecure delegations. They monitored correctness with tools such as DNSviz.[^s5] The lesson for architects is that DNSSEC is an operational commitment, not a checkbox: a mistake can make a zone **Bogus**, and validating resolvers will then refuse its answers.

## Connections

DNSSEC sits under the **Domain Name System** and **enables DANE**: RFC 9364 names DANE among the standards that depend on DNSSEC.[^s2] By letting resolvers reject forged answers, it **mitigates man-in-the-middle attacks** that rely on DNS spoofing.[^s1] It **contrasts with transport layer security**: TLS protects a connection's confidentiality, while DNSSEC authenticates DNS data and leaves it readable.[^s1] In Salesforce, **DKIM keys** are published through DNS: the domain owner adds CNAME records pointing to Salesforce-hosted keys, and receiving mail servers look them up to verify signatures, so the integrity of those DNS answers underpins **email security**.[^s6] NIST positions DNS, including DNSSEC, as a policy enforcement point and information source within **zero trust architecture**.[^s4]

## Sources

[^s1]: IETF / RFC Editor, "RFC 4033: DNS Security Introduction and Requirements" (March 2005). https://www.rfc-editor.org/rfc/rfc4033 (accessed 2026-12-14)
[^s2]: IETF / RFC Editor, "RFC 9364: DNS Security Extensions (DNSSEC)", BCP 237 (February 2023). https://www.rfc-editor.org/rfc/rfc9364.html (accessed 2026-12-14)
[^s3]: NIST CSRC, "SP 800-81 Rev. 3, Secure Domain Name System (DNS) Deployment Guide" (March 2026). https://csrc.nist.gov/pubs/sp/800/81/r3/final (accessed 2026-12-14)
[^s4]: NIST, "NIST Publishes SP 800-81r3: Secure Domain Name System (DNS) Deployment Guide final version" (March 19, 2026). https://www.nist.gov/news-events/news/2026/03/secure-domain-name-system-dns-deployment-guide-final-publication (accessed 2026-12-14)
[^s5]: Han Zhang et al., "Deploying DNSSEC in a large enterprise", APNIC Blog (February 26, 2020). https://blog.apnic.net/2020/02/26/deploying-dnssec-in-a-large-enterprise/ (accessed 2026-12-14)
[^s6]: Salesforce Help, "Unable to Activate the DKIM Keys in Salesforce". https://help.salesforce.com/apex/HTViewSolution?id=000391930 (accessed 2026-12-14)
