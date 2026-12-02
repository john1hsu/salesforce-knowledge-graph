---
id: kt:account-manager
type: Tool
title: Account Manager
aliases: [B2C Commerce Account Manager, Commerce Cloud Account Manager, Account Manager API, account.demandware.com]
domain: identity
summary: >-
  The central identity and access console of B2C Commerce, hosted at account.demandware.com, where account
  administrators manage users, roles, organizations and instances and register the API clients that authenticate
  to the Admin APIs of the Salesforce Commerce API, OCAPI and the On-Demand Sandbox API.
release: "Winter '27"
status: current
broader: [kt:b2c-commerce, kt:oauth-2-0]
related: [kt:business-manager, kt:client-credentials-flow, kt:json-web-token, kt:openid-connect, kt:principle-of-least-privilege]
relations:
  - {predicate: partOf, object: kt:b2c-commerce}
  - {predicate: implements, object: kt:oauth-2-0}
  - {predicate: implements, object: kt:client-credentials-flow}
  - {predicate: dependsOn, object: kt:role-based-access-control}
  - {predicate: consumedBy, object: kt:salesforce-commerce-api}
  - {predicate: consumedBy, object: kt:open-commerce-api}
sources:
  - id: s1
    title: "Account Manager API Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/account-manager/references/about-account-manager-api/about.html
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Get Started with the Account Manager API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfra/guide/account-manager-get-started.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Authorization for SCAPI Admin APIs"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization-for-admin-apis.html
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Use the API Clients API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfra/guide/api-clients.html
    type: official-docs
    accessed: 2026-12-02
  - id: s5
    title: "Control Center Roles for B2C Commerce"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/b2c_cc_roles.html
    type: official-docs
    accessed: 2026-12-02
created: 2026-12-02
---

# Account Manager

**Account Manager** is the identity and access hub that sits above every B2C Commerce realm. Account administrators use it to control the lifecycle of two kinds of principals: human **users** and machine **API clients**. It also holds the **organizations**, **instances** and **roles** that decide which principal can reach which environment.[^s1] Its web console lives at account.demandware.com, and it also acts as the OAuth 2.0 authorization server for back-office (admin) APIs.[^s3] Shopper identity is a separate concern, handled by `kt:shopper-login-and-api-access-service` (SLAS).[^s3]

## How it works

Every principal is scoped through **organizations** and **roles**. An API client must belong to at least one organization, and its roles are granted per instance: for example, the "Salesforce Commerce API" role is added and then bound to each realm instance the client may call.[^s3][^s4] The same pattern governs people. Tools such as Control Center require an Account Manager account, and an account administrator assigns the predefined *Control Center Administrator* or *Control Center User* role, or a fine-grained custom role that bundles instance-level permissions.[^s5] Salesforce's own example shows why roles matter: 10 users across 3 sandboxes take 30 individual permission entries without a role, but only 3 with one.[^s5]

API clients are **service accounts** for the Salesforce Commerce API (SCAPI), OCAPI and the On-Demand Sandbox API. They authenticate with either a client secret or a JWT.[^s4] A typical SCAPI Admin client is configured with a display name, a secret, its organizations and roles, and an OpenID Connect section. That section sets default scopes (mail, roles, tenantFilter, profile, openId), the allowed scopes, `client_secret_post` as the token endpoint auth method, and JWT as the access-token format.[^s3]

Tokens come from the Account Manager endpoint `/dwsso/oauth2/access_token`. For SCAPI Admin APIs only the client-credentials grant is supported, and the scope names a single tenant in the form `SALESFORCE_COMMERCE_API:{realm}_{instance}` plus the API scopes needed.[^s3] A token is good for one instance per request, even when the client holds roles on several.[^s3] Salesforce's example response shows a bearer token lasting about 30 minutes (`expires_in` 1799) with no refresh token.[^s3]

## The Account Manager API

Administrators can also automate Account Manager through its REST API. It covers user management, API client management, and lookups of instances and roles, and organization details can be pulled with the `expand` parameter.[^s1] Calls use OAuth 2.0 bearer tokens obtained through either the client-credentials flow (service to service) or the authorization-code flow (user-authorized apps), and the caller needs account administrator privileges.[^s2] The API clients resource supports create, read, partial update, password change, disable and delete operations under `/dw/rest/v1/apiclients`.[^s4]

## Limits and gotchas

- New API clients are created **inactive** and must be activated before they can get tokens.[^s2][^s4]
- Partial updates use `PUT`, not `PATCH`, which departs from common REST conventions.[^s1]
- A client can be deleted only after it has been disabled for at least 7 days; earlier deletes return 412 Precondition Failed.[^s4]
- One client ID cannot serve both SCAPI and OCAPI, and an OCAPI client must not hold the "Salesforce Commerce API" role.[^s3][^s4]
- Keep scopes apart: shopper scopes never go on Account Manager clients, and admin or data scopes never go on SLAS clients.[^s3]
- Salesforce advises alphanumeric-only client secrets, and calling the SLAS Admin API needs the "Sandbox API User" role.[^s3]
- The invite workflow is not available through the API, and only documented response fields should be relied on.[^s1]

## When to use it (and when not)

Use Account Manager for anything back-office: onboarding developers and merchandisers, granting instance access, and registering integrations that call Admin APIs, run CI/CD jobs or manage sandboxes.[^s3][^s4] Use SLAS, not Account Manager, for storefront shopper login and Shopper API tokens.[^s3] Model access with roles rather than per-user grants, and keep each API client limited to the instances and scopes it needs.[^s3][^s5]

## Connections

Account Manager is **part of** `kt:b2c-commerce`, and it governs who can reach each instance, including through tools such as Control Center.[^s5] It complements `kt:business-manager`, the administration console hosted on each instance itself. It **implements** `kt:oauth-2-0`, notably the `kt:client-credentials-flow`, and issues `kt:json-web-token` access tokens configured through `kt:openid-connect` settings.[^s3] Its access model **depends on** `kt:role-based-access-control`, and its guidance to limit each client to the instances and scopes it needs reflects the `kt:principle-of-least-privilege`.[^s3][^s5] Its clients and tokens are **consumed by** the Admin APIs of `kt:salesforce-commerce-api` and by `kt:open-commerce-api`, while `kt:shopper-login-and-api-access-service` relies on it for administrative roles.[^s3][^s4]

## Sources
[^s1]: Salesforce Developers, "Account Manager API Reference". https://developer.salesforce.com/docs/commerce/account-manager/references/about-account-manager-api/about.html (accessed 2026-12-02)
[^s2]: Salesforce Developers, "Get Started with the Account Manager API". https://developer.salesforce.com/docs/commerce/sfra/guide/account-manager-get-started.html (accessed 2026-12-02)
[^s3]: Salesforce Developers, "Authorization for SCAPI Admin APIs". https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization-for-admin-apis.html (accessed 2026-12-02)
[^s4]: Salesforce Developers, "Use the API Clients API". https://developer.salesforce.com/docs/commerce/sfra/guide/api-clients.html (accessed 2026-12-02)
[^s5]: Salesforce Developers, "Control Center Roles for B2C Commerce". https://developer.salesforce.com/docs/commerce/commerce-api/guide/b2c_cc_roles.html (accessed 2026-12-02)
