---
id: kt:third-party-account-links
type: Feature
title: Third-Party Account Links
aliases: [ThirdPartyAccountLink, ThirdPartyAccountLink object, third-party account link, linked social accounts, auth provider account links]
domain: identity
summary: >-
  The records Salesforce keeps when a user signs in or connects through an external authentication provider, exposed
  as the read-only ThirdPartyAccountLink object, which admins query to see which external identities are linked to
  which users and revoke them with the Apex method Auth.AuthToken.revokeAccess().
release: "Winter '27"
status: current
broader: [kt:social-sign-on, kt:salesforce-identity]
related: [kt:openid-connect-authentication-providers, kt:custom-authentication-providers, kt:user-management, kt:oauth-token-revocation-and-introspection]
relations:
  - {predicate: dependsOn, object: kt:registration-handler}
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: configuredVia, object: kt:auth-token-class}
sources:
  - id: s1
    title: "ThirdPartyAccountLink | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_thirdpartyaccountlink.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s2
    title: "AuthToken Class | Apex Reference Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_class_Auth_AuthToken.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "RFC 7009: OAuth 2.0 Token Revocation"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc7009
    type: standards-body
    accessed: 2026-12-09
created: 2026-12-09
---

# Third-Party Account Links

A third-party account link is the record Salesforce stores when a user authenticates through an external authentication provider such as Facebook, Google or an OpenID Connect identity provider. Each link ties one Salesforce user to one remote identity at one provider. The links are exposed through the `ThirdPartyAccountLink` object, introduced in API version 32.0, which administrators use to list a user's social sign-on connections and to revoke them.[^s1]

## How it works

When a user logs in with an authentication provider, the provider returns an identity and, for OAuth-based providers, tokens. Salesforce maps that identity to a user through a registration handler and records the pairing as a `ThirdPartyAccountLink`.[^s1][^s2] The key fields are:

- **UserId** and **SsoProviderId**: the linked Salesforce user and the `AuthProvider` record the link came through.[^s1]
- **Provider** and **SsoProviderName**: the provider type, plus the provider's name for users who can't see the `SsoProvider` foreign key.[^s1]
- **RemoteIdentifier** and **Handle**: the user's unique ID in the external system and their username there.[^s1]
- **IsNotSsoUsable**: when true, the link can't be used for single sign-on, and only the stored OAuth access and refresh tokens are usable.[^s1]
- **ThirdPartyAccountLinkKey**: a composite key built from the org ID, provider ID, provider and remote identifier.[^s1]

The object supports only `describeSObjects()` and `query()`. Users with the Manage Users permission can query every user's links in the org; everyone else sees only their own links.[^s1] Salesforce Customer Support can make the object writable for admins, so links can be inserted or deleted through the API, but existing links still can't be updated.[^s1]

## Tokens and revocation

The Apex `Auth.AuthToken` class works alongside the links. `getAccessToken()` and `getAccessTokenMap()` return the current user's stored access token for a given provider. `refreshAccessToken()` swaps an expired token for a new one and returns a map with `AccessToken` and `RefreshError` keys.[^s2] To cut a link, call `Auth.AuthToken.revokeAccess(authProviderId, providerName, userId, remoteIdentifier)`. It takes the provider ID, the provider name in lowercase, the user's 15-character ID and the `RemoteIdentifier` from the link, and it returns true on success.[^s1][^s2] Revocation works only when the link's `IsNotSsoUsable` is false.[^s1][^s2]

Revocation in the wider OAuth ecosystem is standardized by RFC 7009, published in August 2013. Under RFC 7009, authorization servers must support revoking refresh tokens and should support revoking access tokens. Revoking a refresh token should also invalidate the access tokens from the same grant, if the server supports access-token revocation.[^s3] The Apex reference says `revokeAccess()` revokes the user's access token, so check the external provider's own behavior if its refresh tokens must also be invalidated.[^s2][^s3]

## Limits and gotchas

- From API 34.0, `query()` returns at most 500 rows and `queryMore()` at most 2,500 in total; later records aren't returned.[^s1]
- To read more, use `COUNT()` to size the set, then split by a filter such as `UserId` or page with OFFSET and LIMIT of 2,000.[^s1]
- OFFSET can't exceed 2,000; a larger value throws `NUMBER_OUTSIDE_VALID_RANGE`.[^s1]
- If an Apex transaction runs DML and then queries `ThirdPartyAccountLink`, it fails with an `UncommittedWork` error. Put the query in a separate, asynchronous call.[^s1]
- `revokeAccess()` expects a lowercase provider name such as `facebook` or `open id connect`. The `getAccessToken()` methods use the mixed-case provider name, and custom providers use their `FriendlyName`.[^s2]

## When to use it

Query links when auditing which external identities can log in as which users, for example before deactivating a user or retiring a provider. Call `revokeAccess()` when an external account is compromised or a customer asks to disconnect a social login.[^s1][^s2] Because the object is query-only by default, plan offboarding around `revokeAccess()` rather than record deletes.[^s1]

## Connections

Third-party account links are the data trail of **social sign-on** and of **OpenID Connect** and **custom authentication providers**, all part of **Salesforce Identity**.[^s1] Each link is created when a **registration handler** maps an external identity to a user, and its tokens follow the **OAuth 2.0** model.[^s2] Admins read links with **SOQL** and act on them through the **AuthToken class**, which matters for **user management** and offboarding. **OAuth token revocation**, per RFC 7009, is the standards counterpart to `revokeAccess()`.[^s2][^s3]

## Sources

[^s1]: Salesforce Developers, "ThirdPartyAccountLink | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_thirdpartyaccountlink.htm (accessed 2026-12-09)
[^s2]: Salesforce Developers, "AuthToken Class | Apex Reference Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_class_Auth_AuthToken.htm (accessed 2026-12-09)
[^s3]: IETF / RFC Editor, "RFC 7009: OAuth 2.0 Token Revocation". https://www.rfc-editor.org/rfc/rfc7009 (accessed 2026-12-09)
