---
id: kt:saml-bearer-assertion-flow
type: Feature
title: OAuth 2.0 SAML Bearer Assertion Flow
aliases: [SAML bearer flow, SAML bearer assertion flow, SAML 2.0 bearer grant, RFC 7522 bearer grant, OAuth 2.0 SAML Bearer Assertion Flow for Previously Authorized Apps]
domain: identity
summary: >-
  Salesforce's implementation of the RFC 7522 SAML 2.0 bearer authorization grant: a client signs a SAML 2.0
  assertion with the private key behind a certificate registered on a connected app and exchanges it at the token
  endpoint for an access token for a user who has already authorized the app, with no login prompt and no refresh
  token.
release: "Winter '27"
status: current
broader: [kt:oauth-2-flows-in-salesforce]
related: [kt:single-sign-on-saml, kt:experience-cloud-identity, kt:my-domain, kt:certificate-and-key-management, kt:apex-callouts]
relations:
  - {predicate: implements, object: kt:oauth-2-0}
  - {predicate: dependsOn, object: kt:saml-2-0}
  - {predicate: configuredVia, object: kt:connected-apps}
  - {predicate: alternativeTo, object: kt:jwt-bearer-flow}
sources:
  - id: s1
    title: "OAuth 2.0 SAML Bearer Assertion Flow for Previously Authorized Apps"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=remoteaccess_oauth_SAML_bearer_flow.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "RFC 7522: Security Assertion Markup Language (SAML) 2.0 Profile for OAuth 2.0 Client Authentication and Authorization Grants"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc7522
    type: standards-body
    accessed: 2026-12-01
  - id: s3
    title: "OAuth Authorization Flows"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=remoteaccess_oauth_flows.htm&type=5
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Integrating Multiple Orgs using the OAuth 2.0 SAML Bearer Assertion Flow"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/isv/2015/04/integrating-multi-orgs-using-oauth
    type: official-blog
    accessed: 2026-12-01
created: 2026-12-01
---

# OAuth 2.0 SAML Bearer Assertion Flow

The **SAML bearer assertion flow** lets a client obtain a Salesforce access token by presenting a signed SAML 2.0 assertion instead of a password or an interactive login. Salesforce Help files it under "previously authorized apps": the client reuses an authorization that a user or admin already granted to a connected app, and the assertion's signature is what authenticates the app.[^s1][^s3] It is the SAML sibling of the JWT bearer flow and implements RFC 7522, a May 2015 IETF Standards Track profile co-authored by engineers from Ping Identity, Salesforce and Microsoft.[^s2]

## The standard underneath

RFC 7522 defines two uses of a SAML 2.0 assertion at an OAuth token endpoint: as an **authorization grant**, sent in `assertion` with grant type `urn:ietf:params:oauth:grant-type:saml2-bearer`, and as a **client authentication** credential, sent in `client_assertion`.[^s2] The grant carries exactly one assertion, base64url-encoded without line wrapping or padding. The authorization server must check the issuer, require its own identity in the audience restriction, require a subject, enforce a `NotOnOrAfter` expiry, verify a bearer subject confirmation whose `Recipient` is the token endpoint, and reject assertions with an invalid signature or MAC; a bad grant returns `invalid_grant`.[^s2] Replay protection is optional in the RFC, and transport should be TLS because assertions can carry personal data.[^s2]

## How it works in Salesforce

Setup starts with a connected app that has a registered X.509 certificate matching the client's private key; saving it produces the consumer key. The client then builds and signs an assertion, POSTs it to `/services/oauth2/token`, and Salesforce validates the signature against the certificate before checking audience, issuer, subject and validity period.[^s1] The request is form-encoded with the RFC 7522 grant type and the base64url-encoded assertion; an optional `format` parameter selects URL-encoded, JSON or XML output.[^s1]

The assertion's fields map to Salesforce concepts. The `Issuer` is the connected app's consumer key; the `Audience` is `https://login.salesforce.com` or `https://test.salesforce.com`; the `Recipient` is the token endpoint on login, test, the org's My Domain login URL or an Experience Cloud site URL; and the subject `NameID` is the user's Salesforce username.[^s1] The XML signature uses RSA with SHA-1 or SHA-256, and Salesforce's sample assertion is valid for five minutes.[^s1]

## Limits and gotchas

- **No refresh token.** The response looks like an authorization-code response but never includes a refresh token; the client repeats the flow for each new access token.[^s1]
- **Prior authorization required.** The flow cannot perform a first-time authorization; the user or an admin must already have authorized the connected app.[^s1]
- **Scopes can't be requested.** Salesforce combines scopes from the user's earlier approvals that issued a refresh token; with no such approval the request fails as unauthorized.[^s1]
- **Not the "SAML assertion flow".** Salesforce documents a separate SAML assertion flow that lets orgs already using SAML SSO federate with the API without a connected app.[^s3]
- **Key custody is on you.** An org-to-org integration must store the signing key securely; one Salesforce blog example kept it encrypted and decrypted it with the Apex Crypto class.[^s4]

## Common uses

The classic case is **org-to-org integration**: a spoke org signs an assertion in Apex and calls a hub org's APIs on behalf of a pre-authorized user, with no stored password and with access governed and revocable from the hub's connected app.[^s4] In that setup the hub admin sets Permitted Users to admin-approved pre-authorization and approves the integration user's profile, and the spoke caches the returned session until it is invalidated.[^s4] It also suits back-end services that already hold SAML signing infrastructure from an identity provider.[^s1][^s2]

## When to use it (and when not)

Pick it when the client already issues SAML assertions or the integration must act as a specific named user without a browser step. If the tooling speaks JWT more readily, the JWT bearer flow gives the same headless, refresh-token-free pattern with a smaller token format; for interactive users, choose a flow with a login step.[^s1][^s3]

## Connections

It is one of the **OAuth 2.0 flows in Salesforce** and **implements** the **OAuth 2.0** framework's SAML profile, so it **depends on** the **SAML 2.0** assertion format also used by **SAML single sign-on**.[^s2][^s3] It is **configured via** **connected apps**, whose certificate can be managed alongside **certificate and key management**, and an **alternative to** the **JWT bearer flow**.[^s1] Its recipient URLs tie it to **My Domain** and **Experience Cloud identity**, and org-to-org use runs through **Apex callouts**.[^s1][^s4]

## Sources

[^s1]: Salesforce Help, "OAuth 2.0 SAML Bearer Assertion Flow for Previously Authorized Apps". https://help.salesforce.com/s/articleView?id=remoteaccess_oauth_SAML_bearer_flow.htm&language=en_US&type=5 (accessed 2026-12-01)
[^s2]: IETF / RFC Editor, "RFC 7522: Security Assertion Markup Language (SAML) 2.0 Profile for OAuth 2.0 Client Authentication and Authorization Grants". https://www.rfc-editor.org/rfc/rfc7522 (accessed 2026-12-01)
[^s3]: Salesforce Help, "OAuth Authorization Flows". https://help.salesforce.com/s/articleView?language=en_US&id=remoteaccess_oauth_flows.htm&type=5 (accessed 2026-12-01)
[^s4]: Salesforce Developers Blog, "Integrating Multiple Orgs using the OAuth 2.0 SAML Bearer Assertion Flow". https://developer.salesforce.com/blogs/isv/2015/04/integrating-multi-orgs-using-oauth (accessed 2026-12-01)
