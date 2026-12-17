---
id: kt:ldap
type: ExternalConcept
title: Lightweight Directory Access Protocol (LDAP)
aliases: [LDAP, LDAPv3, Lightweight Directory Access Protocol, LDAP directory]
domain: identity
summary: >-
  The IETF standards-track protocol (LDAPv3, RFC 4510–4519, June 2006) that clients use to bind to, search and
  update X.500-style directory services such as Active Directory; in the Salesforce ecosystem it is the language of
  the corporate directory that Identity Connect reads users and groups from and that custom password-validation
  services may consult.
release: "Winter '27"
status: concept
broader: [kt:integration-security]
related: [kt:salesforce-identity, kt:user-management, kt:kerberos]
relations:
  - {predicate: consumedBy, object: kt:identity-connect}
  - {predicate: consumedBy, object: kt:delegated-authentication}
  - {predicate: contrastsWith, object: kt:scim}
  - {predicate: contrastsWith, object: kt:saml-2-0}
sources:
  - id: s1
    title: "RFC 4510: Lightweight Directory Access Protocol (LDAP): Technical Specification Road Map"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc4510.html
    type: standards-body
    accessed: 2026-12-03
  - id: s2
    title: "RFC 4511: Lightweight Directory Access Protocol (LDAP): The Protocol"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc4511.html
    type: standards-body
    accessed: 2026-12-03
  - id: s3
    title: "RFC 4513: LDAP: Authentication Methods and Security Mechanisms"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc4513
    type: standards-body
    accessed: 2026-12-03
  - id: s4
    title: "Identity Connect: Get to Know Identity Connect"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/identity_connect/units/identity_connect_intro
    type: official-learning
    accessed: 2026-12-03
  - id: s5
    title: "Identity Connect: Map Your Data"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/identity_connect/units/identity_connect_mapping
    type: official-learning
    accessed: 2026-12-03
created: 2026-12-03
---

# Lightweight Directory Access Protocol (LDAP)

The Lightweight Directory Access Protocol is an Internet protocol for reading and maintaining distributed directory services that follow the X.500 data and service models.[^s1] The current version, informally called LDAPv3, is defined by a family of standards-track RFCs published in June 2006: RFC 4510 is the road map, and RFCs 4511–4519 cover the protocol itself, the directory information models, authentication and security, string forms of distinguished names and search filters, LDAP URLs, syntaxes and matching rules, string preparation and a schema for user applications.[^s1] That set replaced the older specification in RFCs 2251–2256, 2829, 2830, 3377 and 3771.[^s1] Salesforce does not expose an LDAP endpoint itself; LDAP matters to Salesforce practitioners because it is how most corporate directories, above all Microsoft Active Directory, are queried when users and groups are pushed into an org.[^s4]

## How it works

LDAP is a client–server protocol: a client opens a session with a directory server and performs operations against it, each of which the server processes atomically so the directory stays consistent.[^s2] Messages are described in ASN.1 and carried using a subset of the Basic Encoding Rules over a TCP byte stream, with TCP port 389 as the IANA-assigned default.[^s2] Every request carries a message ID so a client can have several operations in flight at once.[^s2]

The operation set is small: Bind (authenticate), Unbind, Search, Compare, Add, Delete, Modify, Modify DN (rename or move an entry), Abandon, and an Extended operation for additions such as StartTLS.[^s2] Entries are named by distinguished names (DNs) built from relative distinguished names, and a search names a base DN, a scope (just the base entry, one level below it, or the whole subtree) and a filter.[^s2] When a server cannot handle a request it may return a referral that points the client to another server holding that part of the directory.[^s2]

## Authentication and security

RFC 4513 defines the simple Bind method, covering anonymous, unauthenticated and name/password binds, alongside SASL mechanisms.[^s3] Its central warning is that some mechanisms send credentials as clear text, so implementations should refuse name/password binds by default unless the session is protected; TLS, established with the StartTLS operation, is the mandatory-to-implement protection.[^s3] Clients must verify the server's identity during TLS setup to prevent man-in-the-middle attacks, and when a client intends both StartTLS and a Bind it should negotiate TLS first.[^s3] RFC 4513 also notes that LDAP defines no standard access-control model, so who can read or change which entries is left to each directory product.[^s3]

## LDAP in Salesforce identity projects

Identity Connect is the clearest example. It provisions and updates Salesforce users from Active Directory, which stays the one-way source of truth, and it needs only read-only access to the AD users and groups being synchronized.[^s4] Changes can flow in near real time, on a schedule, or both.[^s4] Admins define which users are in scope with an LDAP-style base context, such as a whole domain or a single organizational unit, plus user and group filters written in LDAP filter syntax.[^s5] AD attributes are then mapped to Salesforce user fields, optionally reshaped by transform scripts, and AD groups are mapped to Salesforce profiles, roles, permission sets and public groups.[^s5]

Practical gotchas follow from the RFCs: a bind account's password should never cross the network without TLS, an empty-password bind may succeed as an unauthenticated bind rather than a real login, and a scope set too wide (whole subtree from the domain root) can pull in service accounts or computers unless filters exclude them.[^s3][^s5]

## Connections

LDAP sits under **integration security** as one of the external standards an architect has to reason about when Salesforce trusts an enterprise directory.[^s3] It is consumed by **Identity Connect**, which reads AD over LDAP-style scoping and filtering to drive **user management** in **Salesforce Identity**.[^s4][^s5] **Delegated Authentication** links here because the customer-hosted service it calls may check passwords against a directory, which makes the RFC 4513 rules on TLS-protected binds directly relevant to that design.[^s3] LDAP contrasts with **SCIM** and **SAML 2.0**, the provisioning and federation standards described in their own nodes: with LDAP, an application binds to the directory itself and may handle passwords directly, which is exactly why RFC 4513 surrounds name/password binds with TLS requirements.[^s3]

## Sources

[^s1]: IETF, "RFC 4510: Lightweight Directory Access Protocol (LDAP): Technical Specification Road Map" (June 2006). https://www.rfc-editor.org/rfc/rfc4510.html (accessed 2026-12-03)
[^s2]: IETF, "RFC 4511: Lightweight Directory Access Protocol (LDAP): The Protocol" (June 2006). https://www.rfc-editor.org/rfc/rfc4511.html (accessed 2026-12-03)
[^s3]: IETF, "RFC 4513: Lightweight Directory Access Protocol (LDAP): Authentication Methods and Security Mechanisms" (June 2006). https://www.rfc-editor.org/rfc/rfc4513 (accessed 2026-12-03)
[^s4]: Trailhead, "Identity Connect: Get to Know Identity Connect". https://trailhead.salesforce.com/modules/identity_connect/units/identity_connect_intro (accessed 2026-12-03)
[^s5]: Trailhead, "Identity Connect: Map Your Data". https://trailhead.salesforce.com/modules/identity_connect/units/identity_connect_mapping (accessed 2026-12-03)
