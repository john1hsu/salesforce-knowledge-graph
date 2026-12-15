---
id: kt:domain-name-system
type: ExternalConcept
title: Domain Name System
aliases: [DNS, domain name resolution, DNS resolution, DNS records, RFC 1034, STD 13]
domain: platform-architecture
summary: >-
  The internet's distributed, hierarchical naming database, which resolvers query and cache to turn hostnames into
  addresses and other records; Salesforce relies on it for My Domain hostnames, custom domains, email authentication
  and for steering traffic to a new instance after a site switch or org migration.
release: "Winter '27"
status: concept
broader: [kt:distributed-computing]
related: [kt:my-domain, kt:instance-refresh-and-org-migration, kt:disaster-recovery-and-site-switching, kt:hyperforce, kt:amazon-route-53, kt:sender-policy-framework]
relations:
  - {predicate: consumedBy, object: kt:custom-domains}
  - {predicate: consumedBy, object: kt:dkim-keys}
  - {predicate: enables, object: kt:content-delivery-network}
sources:
  - id: s1
    title: "RFC 1034: Domain Names - Concepts and Facilities"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc1034.txt
    type: standards-body
    accessed: 2026-12-15
  - id: s2
    title: "RFC 9499: DNS Terminology (BCP 219)"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc9499.html
    type: standards-body
    accessed: 2026-12-15
  - id: s3
    title: "NIST SP 800-81 Rev. 3, Secure Domain Name System (DNS) Deployment Guide (PDF)"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-81r3.pdf
    type: government
    accessed: 2026-12-15
  - id: s4
    title: "DNS TTL Best Practice Before Salesforce Maintenance or Site Switch"
    publisher: Salesforce Help (Knowledge Article 000382920)
    url: https://help.salesforce.com/s/articleView?id=000382920&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Troubleshooting DNS Issues After Salesforce Infrastructure Maintenance"
    publisher: Salesforce Help (Knowledge Article 000384884)
    url: https://help.salesforce.com/s/articleView?id=000384884&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Point Your Custom Domain to Your Salesforce Org"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.domain_mgmt_update_dns.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# Domain Name System

The **Domain Name System (DNS)** is the distributed database that maps names such as `mycompany.my.salesforce.com` to IP addresses and other data. Its base concepts date from RFC 1034, published in November 1987, which set out to create one consistent name space, spread across many servers and cached locally.[^s1] It is not a Salesforce feature, but Salesforce admins and architects meet it whenever they brand a site, move an org or debug an integration that still connects to an old address.

## How it works

RFC 1034 describes three parts: the **name space and its resource records**, the **name servers** that hold them, and the **resolvers** that ask questions for client programs.[^s1] The name tree is cut into **zones**. A parent zone hands part of the tree to a child through name server (NS) records, and the administrators on both sides must keep those records consistent.[^s1] Every zone must be available on at least two servers.[^s1]

Current terminology, collected in RFC 9499, separates the roles:[^s2]

- **Authoritative server**: answers from its own knowledge of a zone and is named in that zone's NS records.[^s2]
- **Recursive resolver**: does the full lookup for a client and is generally expected to cache the answers.[^s2]
- **Stub resolver**: a simple client that can't complete a lookup alone and depends on a recursive resolver.[^s2]

A server that doesn't recurse returns a referral to another server and leaves the client to continue the query.[^s1] If the name doesn't exist, the response code is **NXDOMAIN**. "Split DNS" means giving different answers depending on where the query comes from.[^s2]

### Caching and TTL

Each record carries a **time to live (TTL)**, which limits how long a cache may keep it.[^s1] The source sets that value, although a cache may shorten it.[^s2] Caching is why a DNS change isn't visible everywhere at once: until the TTL runs out, resolvers can keep returning the old answer.

### CNAME records

A CNAME record makes one name an alias of another. A name that has a CNAME should hold no other data.[^s1] That rule explains why a root domain, which must hold its zone's own records, usually can't be a plain CNAME.[^s1][^s2]

## DNS in Salesforce

**Custom domains.** The customer points the domain at Salesforce with a CNAME whose target combines the full domain name, the 18-character org ID and `live.siteforce.com`. The Salesforce CDN option needs a second CNAME, on the `_acme-challenge` name. Root domains need a DNS provider that supports alias records or CNAME flattening, and the Salesforce CDN can't serve them.[^s6]

**Maintenance and migrations.** An org's IP address changes in an instance refresh or site switch. With a 24-hour TTL, a customer network may keep using the old address for up to 24 hours after the switch.[^s4] Salesforce uses a TTL of 300 seconds for its own records, so longer delays usually point to caches on the user's machine, the corporate network, a security proxy or the internet provider.[^s5]

## Limits and gotchas

- Admins can't set the TTL inside Salesforce; the customer's network team controls it on local DNS servers and upstream caches.[^s4]
- Lower the TTL at least 48 hours before the maintenance window, so the shorter value has time to spread.[^s4]
- After the switch, flush DNS caches and restart integrations and middleware that may have kept the old address.[^s4]
- Remove or parameterize hard-coded instance URLs and endpoints, because the instance URL can change; Salesforce also discourages IP allowlisting on Hyperforce.[^s5]
- For zones you run yourself, NIST recommends TTLs between 1,800 and 86,400 seconds and says never to use 0. Salesforce's 300-second advice concerns caching servers around a planned move.[^s3][^s4]
- Delete CNAMEs you no longer need. A **dangling CNAME** points to a name whose parent domain the organization no longer holds.[^s3]

## Security

Standard DNS needs added protection. NIST's March 2026 guide recommends protective DNS that blocks malicious names, encrypted DNS, and logging of query traffic. It also says an internet-facing server shouldn't act as both authoritative and recursive.[^s3] Signing the data itself is the job of DNSSEC, covered in its own article.

## Connections

DNS is a working example of **distributed computing**: it trades instant consistency for local caching.[^s1] **Custom domains** consume it through CNAME records, and it enables the **content delivery network** option in the same way.[^s6] **DKIM keys** and **Sender Policy Framework** also publish their data in DNS. **My Domain** gives each org a hostname that DNS resolves, which matters in an **instance refresh or org migration**, a **site switch** and a move to **Hyperforce**, when the address behind it changes.[^s4][^s5] **Amazon Route 53** is a managed DNS service. **DNSSEC** extends DNS with signatures and is the narrower topic under this node.

## Sources

[^s1]: IETF / RFC Editor, "RFC 1034: Domain Names - Concepts and Facilities" (November 1987). https://www.rfc-editor.org/rfc/rfc1034.txt (accessed 2026-12-15)
[^s2]: IETF / RFC Editor, "RFC 9499: DNS Terminology", BCP 219 (March 2024). https://www.rfc-editor.org/rfc/rfc9499.html (accessed 2026-12-15)
[^s3]: NIST, "SP 800-81 Rev. 3, Secure Domain Name System (DNS) Deployment Guide" (March 2026). https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-81r3.pdf (accessed 2026-12-15)
[^s4]: Salesforce Help, "DNS TTL Best Practice Before Salesforce Maintenance or Site Switch" (000382920). https://help.salesforce.com/s/articleView?id=000382920&language=en_US&type=1 (accessed 2026-12-15)
[^s5]: Salesforce Help, "Troubleshooting DNS Issues After Salesforce Infrastructure Maintenance" (000384884). https://help.salesforce.com/s/articleView?id=000384884&language=en_US&type=1 (accessed 2026-12-15)
[^s6]: Salesforce Help, "Point Your Custom Domain to Your Salesforce Org". https://help.salesforce.com/s/articleView?id=platform.domain_mgmt_update_dns.htm&language=en_US&type=5 (accessed 2026-12-15)
