---
id: kt:kerberos
type: ExternalConcept
title: Kerberos
aliases: [Kerberos V5, krb5, Kerberos protocol, Kerberos authentication, Kerberos Network Authentication Service]
domain: identity
summary: >-
  The IETF standards-track network authentication protocol (Version 5, RFC 4120) in which a trusted key distribution
  center issues time-limited tickets; in the Salesforce ecosystem it signs users in silently on the corporate network
  ahead of SAML, and supports Tableau Server sign-in and delegation and MuleSoft proxy authentication.
release: "Winter '27"
status: concept
broader: [kt:integration-security]
related: [kt:ldap, kt:single-sign-on-saml, kt:my-domain, kt:delegated-authentication]
relations:
  - {predicate: consumedBy, object: kt:identity-connect}
  - {predicate: consumedBy, object: kt:tableau}
  - {predicate: consumedBy, object: kt:mule-runtime-engine}
  - {predicate: contrastsWith, object: kt:saml-2-0}
sources:
  - id: s1
    title: "RFC 4120: The Kerberos Network Authentication Service (V5)"
    publisher: IETF
    url: https://datatracker.ietf.org/doc/html/rfc4120
    type: standards-body
    accessed: 2026-12-17
  - id: s2
    title: "Kerberos Authentication Overview"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/windows-server/security/kerberos/kerberos-authentication-overview
    type: partner
    accessed: 2026-12-17
  - id: s3
    title: "Identity Connect: Consider Other Features"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/identity_connect/units/identity_connect_other
    type: official-learning
    accessed: 2026-12-17
  - id: s4
    title: "Identity Connect 7.1 Implementation Guide"
    publisher: ForgeRock
    url: https://backstage.forgerock.com/docs/identity-connect/7.1/implementation-guide
    type: partner
    accessed: 2026-12-17
  - id: s5
    title: "Kerberos Requirements (Tableau Server on Windows)"
    publisher: Tableau Help
    url: https://help.tableau.com/current/server/en-us/kerberos_requ.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Enable Kerberos Delegation (Tableau Server on Linux)"
    publisher: Tableau Help
    url: https://help.tableau.com/current/server-linux/en-us/kerberos_delegation.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s7
    title: "Kerberos Module 1.0"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/kerberos-module/latest
    type: official-docs
    accessed: 2026-12-17
  - id: s8
    title: "Kerberos Module Release Notes"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/release-notes/connector/kerberos-module
    type: official-docs
    accessed: 2026-12-17
  - id: s9
    title: "Detecting and Mitigating Active Directory Compromises (September 2024)"
    publisher: ASD, CISA, NSA and partner agencies
    url: https://media.defense.gov/2024/Sep/25/2003553985/-1/-1/0/CTR-Detecting-and-Mitigating-AD-Compromises.PDF
    type: government
    accessed: 2026-12-17
created: 2026-12-17
---

# Kerberos

Kerberos is a network authentication protocol built around a trusted third party. Version 5 is specified in RFC 4120, a standards-track document from July 2005 that replaced RFC 1510; the design draws on Needham and Schroeder's protocol and began at MIT's Project Athena.[^s1] Salesforce practitioners mostly meet it through Microsoft Active Directory, where every domain controller runs the Kerberos service and uses the directory as its account database.[^s2] It matters in three places: silent sign-in on the corporate network before a SAML login to Salesforce, Tableau Server, and Mule apps that sit behind an authenticating proxy.[^s3][^s5][^s7]

## How it works

A **key distribution center (KDC)** supplies tickets and temporary session keys.[^s1] The usual sequence is:

1. At sign-in, the client obtains a **ticket-granting ticket (TGT)**, which lets it ask for services without presenting the password again.[^s2]
2. To reach a service, the client presents the TGT to the KDC and receives a service ticket for that service.[^s2]
3. The client sends the service ticket directly to the service, together with a fresh **authenticator**.[^s1][^s2]

The ticket holds the client's identity and a session key, sealed with the service's own secret key. The authenticator is encrypted in the session key and carries a timestamp, which shows that the message is recent and not a replay.[^s1] The session key can optionally be used to authenticate the server to the client as well.[^s1]

Each organization runs its own **realm**, and realms can trust one another by sharing inter-realm keys.[^s1] Windows adds its own extensions for public key authentication, authorization data and delegation, where a front-end service acts for its client when it connects to a back-end service.[^s2]

## Where it appears in the Salesforce ecosystem

**Sign-in to Salesforce.** Identity Connect, now a deprecated product (see its own node), offers Integrated Windows Authentication, which is based on Kerberos. Users who have logged in to their computers with Active Directory credentials aren't prompted again for Salesforce.[^s3] Kerberos covers only the hop between the user and Identity Connect: Salesforce itself receives SAML, and a My Domain subdomain is required.[^s4] If a mobile device doesn't support Kerberos, the login page falls back to the Active Directory login form.[^s4]

**Tableau Server.** Kerberos can sign users in and pass their identity through to databases, so that data source logs show the actual viewer and the database's row-level security applies.[^s6] Tableau Server must use Active Directory for authentication, and a keytab must hold its service principal name.[^s5]

**MuleSoft.** The Kerberos Module adds Kerberos (SPNEGO) *proxy* authentication to the HTTP Connector in Mule 4. It doesn't perform Kerberos authentication for the HTTP request to the target API.[^s7]

## Limits and gotchas

- **Clocks:** hosts must be loosely synchronized. RFC 4120 describes the tolerance as typically about 5 minutes, configurable per server.[^s1]
- **Not authorization:** a ticket proves identity only, so a service still needs its own access decision.[^s1]
- **Weak passwords:** Kerberos doesn't solve password guessing, and weak passwords allow offline dictionary attacks.[^s1]
- **Service accounts:** joint guidance on Kerberoasting recommends group managed service accounts for service principal names or, failing that, unique passwords of at least 30 characters.[^s9]
- **Pre-authentication:** the same guidance says to require Kerberos pre-authentication on user objects, to counter AS-REP roasting.[^s9]
- **Tableau encryption:** the Windows documentation requires AES-128 or AES-256 keytabs in current releases and says RC4 and 3DES are no longer supported.[^s5]
- **Tableau delegation:** only constrained delegation is supported on Windows; on Linux, the host must be joined to the domain and an MIT Kerberos KDC isn't supported.[^s5][^s6]
- **MuleSoft versions:** Kerberos Module 1.0.1 (August 4, 2026) needs Mule 4.12.2 or later, HTTP Connector 1.11.0 or later and OpenJDK 17.[^s8]

## When to use it (and when not)

Kerberos fits users and services that share an Active Directory domain or trusted domains, because Windows can manage the credentials across the whole forest after one sign-on.[^s2] It isn't the protocol to configure between Salesforce and an identity provider. In the Identity Connect design, Kerberos authenticates the user locally and SAML carries the result to Salesforce.[^s4] Plan a non-Kerberos path for devices that can't obtain a ticket, as Identity Connect does with its login form.[^s4]

## Connections

Kerberos sits under **integration security** beside **LDAP**: in Active Directory, the domain controller's KDC relies on the directory as its account store.[^s2] It is consumed by **Identity Connect**, **Tableau** and the **Mule runtime engine**, each in the limited role described above.[^s3][^s5][^s7] It contrasts with **SAML 2.0**, which carries the sign-in result to Salesforce in that design; **SAML Single Sign-On** and **My Domain** are the Salesforce-side pieces.[^s4] **Delegated Authentication** is related by contrast: a Kerberos client presents a ticket to the service and doesn't hand over its password.[^s2]

## Sources

[^s1]: IETF, "RFC 4120: The Kerberos Network Authentication Service (V5)" (July 2005). https://datatracker.ietf.org/doc/html/rfc4120 (accessed 2026-12-17)
[^s2]: Microsoft Learn, "Kerberos Authentication Overview". https://learn.microsoft.com/windows-server/security/kerberos/kerberos-authentication-overview (accessed 2026-12-17)
[^s3]: Trailhead, "Identity Connect: Consider Other Features". https://trailhead.salesforce.com/modules/identity_connect/units/identity_connect_other (accessed 2026-12-17)
[^s4]: ForgeRock, "Identity Connect 7.1 Implementation Guide". https://backstage.forgerock.com/docs/identity-connect/7.1/implementation-guide (accessed 2026-12-17)
[^s5]: Tableau Help, "Kerberos Requirements (Tableau Server on Windows)". https://help.tableau.com/current/server/en-us/kerberos_requ.htm (accessed 2026-12-17)
[^s6]: Tableau Help, "Enable Kerberos Delegation (Tableau Server on Linux)". https://help.tableau.com/current/server-linux/en-us/kerberos_delegation.htm (accessed 2026-12-17)
[^s7]: MuleSoft Documentation, "Kerberos Module 1.0". https://docs.mulesoft.com/kerberos-module/latest (accessed 2026-12-17)
[^s8]: MuleSoft Documentation, "Kerberos Module Release Notes". https://docs.mulesoft.com/release-notes/connector/kerberos-module (accessed 2026-12-17)
[^s9]: ASD, CISA, NSA and partner agencies, "Detecting and Mitigating Active Directory Compromises" (September 2024). https://media.defense.gov/2024/Sep/25/2003553985/-1/-1/0/CTR-Detecting-and-Mitigating-AD-Compromises.PDF (accessed 2026-12-17)
