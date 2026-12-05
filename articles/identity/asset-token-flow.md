---
id: kt:asset-token-flow
type: Feature
title: OAuth 2.0 Asset Token Flow
aliases: [asset token flow, asset tokens, OAuth 2.0 Asset Token Flow for Securing Connected Devices, Salesforce asset token, IoT asset token]
domain: identity
summary: >-
  Salesforce's OAuth flow for connected (IoT) devices: a client exchanges a Salesforce access token, plus an optional
  actor token describing the device, for a signed JWT asset token that identifies the device to backend services and
  registers it against an Asset record.
release: "Winter '27"
status: current
broader: [kt:oauth-2-flows-in-salesforce]
related: [kt:token-exchange-flow, kt:device-flow]
relations:
  - {predicate: implements, object: kt:oauth-2-0}
  - {predicate: dependsOn, object: kt:json-web-token}
  - {predicate: configuredVia, object: kt:external-client-apps}
  - {predicate: integratesWith, object: kt:platform-events}
sources:
  - id: s1
    title: "OAuth 2.0 Asset Token Flow for Securing Connected Devices"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.remoteaccess_oauth_asset_token_flow.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Using and Validating Asset Tokens"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.remoteaccess_asset_token_using_validating.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "AssetTokenEvent — Platform Events Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_assettokenevent.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "RFC 8693: OAuth 2.0 Token Exchange"
    publisher: IETF
    url: https://www.rfc-editor.org/rfc/rfc8693
    type: standards-body
    accessed: 2026-12-05
  - id: s5
    title: "OAuth Authorization Flows"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&amp=&id=remoteaccess_authenticate_overview.htm&type=5
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# OAuth 2.0 Asset Token Flow

The asset token flow is the Salesforce OAuth flow built for connected devices such as IoT hardware. Instead of
handing a device a general-purpose access token, Salesforce issues an **asset token**: a JWT, based on open standards,
that identifies the device to a backend service, records device data in Salesforce, and ties the device to the
customer's account, contact or asset records.[^s1] Salesforce lists it among its OAuth authorization flows and offers
a demo app, Asset Token Explorer, for trying the exchange end to end.[^s5]

## How it works

The flow is a token exchange layered on a normal OAuth login:[^s1]

1. An admin configures an external client app to issue asset tokens, including the token's validity period and any custom attributes.[^s1]
2. The client obtains an ordinary Salesforce access token, for example through the web server or JWT bearer flow.[^s1]
3. The client posts that access token to `/services/oauth2/token` with the RFC 8693 token-exchange grant, optionally adding an actor token.[^s1]
4. If the actor token is valid, Salesforce returns the asset token, registers the device, and publishes an `AssetTokenEvent`.[^s1]

The request uses `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, the access token as `subject_token`
with type `urn:ietf:params:oauth:token-type:access_token`, and, when present, an `actor_token` of type
`urn:ietf:params:oauth:token-type:jwt`.[^s1] Those parameter names and type URNs come straight from the IETF token
exchange standard, where the subject is the party being acted for and the actor is the party that will use the new
token.[^s4] The response's `issued_token_type` is the JWT type and its `token_type` is `Bearer`.[^s1]

### The actor token

The actor token is a JWT that carries device metadata, and every claim in it is optional:[^s1]

- `did` is the device ID; Salesforce stores it and echoes it back in the issued asset token.[^s1]
- `Name` sets the asset token's display name, and `exp` lets Salesforce reject an expired actor token.[^s1]
- `Asset` links to an existing Asset by ID or serial number, or names a new Asset to create.[^s1]
- `cnf` holds the device's RSA public key as a JWK; when it is present the actor token must be signed by the matching private key.[^s1]

Without any metadata Salesforce still issues a token, but it can't register the device.[^s1] Registration follows a
fixed order: link by asset ID; otherwise by serial number; otherwise create an Asset by name, which needs an
`AccountId` or `ContactId`; otherwise leave the token unlinked so the asset can be connected later through the API.[^s1]

## Using and validating asset tokens

The issued asset token is an RS256-signed JWT with a `kid` header identifying the signing key. Its payload carries the
issuer, audience, expiry and, where supplied, the device ID and confirmation key.[^s1] A device can send it on every
call as an `Authorization: Bearer` header. Or the backend can trade it once for an OAuth token under the JWT bearer
grant (RFC 7523) and reuse that for the session.[^s2] Backends validate the token with a standard JWT library. They
split it, read `kid`, fetch the public key from the org's My Domain or site URL at `/id/keys`, and verify the RSA
SHA-256 signature, issuer, audience and expiry.[^s2]

## Events and gotchas

Each successful exchange publishes `AssetTokenEvent` on the `/event/AssetTokenEvent` channel. It's available from
API version 39.0 and carries the device ID, device key, Asset, user, expiration and actor token payload.[^s3] The event
can be consumed by Apex triggers, Pub/Sub API and CometD, but not by flows or processes. It can't be queried with SOQL,
and its delivery counts against event allocations.[^s3]

Practical gotchas: send tokens in the POST body or headers rather than the query string.[^s1] The `cnf` claim is what
gives proof of possession, so omitting it means anyone holding the asset token can present it.[^s1] Some Salesforce
code samples are inconsistent: the AssetTokenEvent trigger sample reads a field named `AssetTokenName`, while the
documented field is `Name`.[^s3]

## Connections

The asset token flow is one of the **OAuth 2.0 flows in Salesforce** and an extension of **OAuth 2.0** using the
token exchange grant.[^s4] It shares that grant with **token exchange flow**. There, though, an external identity
provider's token is exchanged through an Apex handler; here a Salesforce access token is exchanged for a device-bound
asset token.[^s1] Both the actor token and the asset token are **JSON Web Token** values. The flow is set up on
**external client apps**.[^s1][^s5] Its registration events arrive as **platform events**.[^s3] For a device that
needs a human to approve sign-in on another screen, **device flow** is the companion flow; asset tokens instead
identify the device itself to backend services.[^s5]

## Sources
[^s1]: Salesforce Help, "OAuth 2.0 Asset Token Flow for Securing Connected Devices". https://help.salesforce.com/s/articleView?id=sf.remoteaccess_oauth_asset_token_flow.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s2]: Salesforce Help, "Using and Validating Asset Tokens". https://help.salesforce.com/s/articleView?id=platform.remoteaccess_asset_token_using_validating.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s3]: Salesforce Developers, "AssetTokenEvent — Platform Events Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_assettokenevent.htm (accessed 2026-12-05)
[^s4]: IETF, "RFC 8693: OAuth 2.0 Token Exchange". https://www.rfc-editor.org/rfc/rfc8693 (accessed 2026-12-05)
[^s5]: Salesforce Help, "OAuth Authorization Flows". https://help.salesforce.com/s/articleView?language=en_US&amp=&id=remoteaccess_authenticate_overview.htm&type=5 (accessed 2026-12-05)
