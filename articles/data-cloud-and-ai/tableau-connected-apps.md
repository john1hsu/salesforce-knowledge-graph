---
id: kt:tableau-connected-apps
type: Feature
title: Tableau Connected Apps
aliases: [Tableau connected app, connected apps for Tableau, Tableau direct trust, Tableau OAuth 2.0 trust, Tableau EAS connected app]
domain: data-cloud-and-ai
summary: >-
  A Tableau Cloud and Tableau Server feature that sets up an explicit trust relationship between a Tableau site and
  an external application, which then signs short-lived JWTs (direct trust or OAuth 2.0 trust) to embed Tableau
  content with single sign-on and to authorize REST API, Metadata API and VizQL Data Service calls.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:connected-apps, kt:jwt-bearer-flow, kt:oauth-2-0, kt:principle-of-least-privilege]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: consumedBy, object: kt:tableau-rest-api}
  - {predicate: consumedBy, object: kt:tableau-metadata-api}
  - {predicate: integratesWith, object: kt:row-level-security}
  - {predicate: alternativeTo, object: kt:tableau-unified-access-tokens}
  - {predicate: configuredVia, object: kt:tableau-embedding-api}
sources:
  - id: s1
    title: "Use Tableau Connected Apps for Application Integration (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/connected_apps.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Configure Connected Apps with Direct Trust (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/connected_apps_direct.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Configure Connected Apps with OAuth 2.0 Trust (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/connected_apps_eas.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Authentication and Embedding (Tableau Embedding API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_auth.html
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Connected App Methods (Tableau REST API reference)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/rest_api/en-gb/REST/rest_api_ref_connected_app.htm
    type: official-docs
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau Connected Apps

A Tableau connected app is a trust relationship, registered on a Tableau Cloud site (or on Tableau Server), between
Tableau and an external application such as a portal or a custom web app. Once trust exists, the external app mints
a JSON Web Token (JWT) for a named user, and Tableau accepts that token to sign the user in, without a separate
identity-provider round trip or a stored Tableau password.[^s1] Despite the shared name, it is not the same thing as a
Salesforce connected app in a Salesforce org; the Tableau help page calls out that distinction itself.[^s1]

Connected apps arrived in Tableau 2021.4 for embedding.[^s4] Tableau Cloud then added REST API authorization in June
2022, Metadata API access in October 2023 and VizQL Data Service access in February 2025.[^s1]

## Two trust types

- **Direct trust.** Tableau generates a client ID and a secret; the external app signs JWTs with the secret using HS256, the only algorithm supported.[^s2]
- **OAuth 2.0 trust.** The site registers an external authorization server (EAS), usually your identity provider, by its HTTPS issuer URL, and the IdP signs the JWTs.[^s3]

Both types support the same extras: on-demand access (users provisioned at sign-in), dynamic group membership
asserted in the token, and user attribute claims that content can read with user attribute functions.[^s1][^s3]

## How it works

An admin creates the app under Settings > Connected Apps, then enables it, since new apps start disabled.[^s2][^s3]
For each request, the external app builds a JWT. Under direct trust, the header carries `kid` (the secret ID), `iss`
(the client ID) and `alg`; the claims carry `sub` (the user's email), `aud` set to `tableau`, a unique `jti`, an `exp`
and an `scp` list of scopes.[^s2] Under OAuth 2.0 trust, `aud` instead names the site as `tableau:<site_luid>`.[^s3]

For embedding, the token goes in the `token` attribute of the `<tableau-viz>`, `<tableau-authoring-viz>` or
`<tableau-pulse>` web component, and each element needs its own scope, such as `tableau:views:embed` for a viz.[^s4]
For APIs, the token is exchanged at REST sign-in; Metadata API flows accept only the `tableau:content:read` scope.[^s2]
Admins can also script the setup: the REST API can create direct-trust apps, add and delete secrets, and register an
EAS.[^s5]

## Limits and gotchas

- A JWT is valid for at most 10 minutes, and each `jti` can be used only once, so mint a fresh token per user and request.[^s2][^s3]
- From November 2026, a Tableau Cloud site can hold up to 1,000 connected apps, and each app can have at most two secrets.[^s2]
- Secrets never expire. Rotate by adding the second secret, switching the app to it, then deleting the old one.[^s2]
- Disabling or deleting an app, or replacing its secret, makes the external app's requests fail with 403 errors.[^s2]
- The domain allowlist and project access level apply to embedding only. Project access is all projects or one project, and nested projects are not included.[^s2]
- Both the app's host and Tableau must keep UTC time, or the token is not trusted.[^s2][^s3]
- Embedding still needs third-party cookies in the browser, and group sets cannot be passed in the token.[^s4]
- User attribute claims are case sensitive and need the site setting "Control User Access in Authentication Workflows".[^s2][^s4]

## When to use it (and when not)

Use direct trust when your own application already authenticates users and you want the simplest server-side
signing. Use OAuth 2.0 trust when an IdP already issues tokens for your app and you want key management and signing
to stay there.[^s1][^s3] For Tableau Cloud estates managed centrally, unified access tokens, added in Tableau 2025.3
and configured in Tableau Cloud Manager, are a newer JWT-based alternative.[^s4] Keep each app's scopes and project
access as narrow as the integration allows.[^s2]

## Connections

Connected apps are **part of** `kt:tableau`. They are **consumed by** `kt:tableau-rest-api` and
`kt:tableau-metadata-api`, which accept connected-app JWTs for sign-in.[^s1] They **integrate with**
`kt:row-level-security`, because user attribute claims in the JWT can drive per-user filtering in content.[^s2] They
are **configured via** `kt:tableau-embedding-api`, whose web components carry the token, and they are an **alternative
to** `kt:tableau-unified-access-tokens`.[^s4] The token model mirrors `kt:jwt-bearer-flow` and `kt:oauth-2-0`, while
`kt:connected-apps` is the separate Salesforce-org concept with a similar name.[^s1][^s3] Narrow scopes and single-project access apply
`kt:principle-of-least-privilege`.[^s2]

## Sources
[^s1]: Tableau, "Use Tableau Connected Apps for Application Integration". https://help.tableau.com/current/online/en-us/connected_apps.htm (accessed 2026-12-23)
[^s2]: Tableau, "Configure Connected Apps with Direct Trust". https://help.tableau.com/current/online/en-us/connected_apps_direct.htm (accessed 2026-12-23)
[^s3]: Tableau, "Configure Connected Apps with OAuth 2.0 Trust". https://help.tableau.com/current/online/en-us/connected_apps_eas.htm (accessed 2026-12-23)
[^s4]: Tableau, "Authentication and Embedding". https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_auth.html (accessed 2026-12-23)
[^s5]: Tableau, "Connected App Methods". https://help.tableau.com/current/api/rest_api/en-gb/REST/rest_api_ref_connected_app.htm (accessed 2026-12-23)
