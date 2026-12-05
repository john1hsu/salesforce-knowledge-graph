---
id: kt:registration-handler
type: Feature
title: Registration Handler
aliases: [Auth.RegistrationHandler, RegistrationHandler interface, auth provider registration handler, Apex registration handler]
domain: identity
summary: >-
  The Apex class, implementing the Auth.RegistrationHandler interface, that an authentication provider calls on
  every external single sign-on login to create a new Salesforce user or update an existing one from the identity
  data the third-party provider returns.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity, kt:apex-interfaces]
related: [kt:headless-identity, kt:experience-cloud-identity, kt:just-in-time-provisioning, kt:user-management, kt:social-sign-on]
relations:
  - {predicate: consumedBy, object: kt:openid-connect-authentication-providers}
  - {predicate: consumedBy, object: kt:custom-authentication-providers}
  - {predicate: dependsOn, object: kt:apex}
  - {predicate: contrastsWith, object: kt:just-in-time-provisioning}
  - {predicate: integratesWith, object: kt:json-web-token}
sources:
  - id: s1
    title: "RegistrationHandler Interface | Apex Reference Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_auth_plugin.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Create an Authentication Provider Registration Handler | Headless Identity Implementation Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/headless-identity-impl-guide/guide/headless-identity-auth-provider-registration-handler.html
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Create a Headless Registration Handler | Headless Identity Implementation Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/headless-identity-impl-guide/guide/headless-identity-create-headless-registration-handler.html
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Set Up Social Sign-On | External Identity Basics"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/identity/identity_external/identity_external_social
    type: official-learning
    accessed: 2026-12-05
created: 2026-12-05
---

# Registration Handler

A **registration handler** is the Apex class behind every Salesforce authentication provider (Auth. Provider). When a person signs in through a third party such as Facebook, Google or any OpenID Connect provider, Salesforce hands the provider's identity data to this class, which must return the Salesforce user that the login maps to, creating or updating the user and any related account and contact records along the way.[^s1] Trailhead describes it as the piece that creates and updates users on the fly from the provider's identity information, and notes it can also pull extra data such as a profile picture.[^s4]

## How it works

The class implements the `Auth.RegistrationHandler` interface and is selected in the **Registration Handler** field of the auth provider definition.[^s1] The interface has two methods:

- `createUser(Id portalId, Auth.UserData userData)` returns a `User`; it may be an uninserted new record, which Salesforce inserts, or an existing user.[^s1]
- `updateUser(Id userId, Id portalId, Auth.UserData userData)` runs when someone who has already logged in with that provider logs in again, so profile data can be refreshed.[^s1]

In both methods `portalId` can be null when no portal or site is involved.[^s1] For predefined provider types, Salesforce converts the provider's response into the common `Auth.UserData` format; its `attributeMap` holds every raw value the provider sent, with non-string values converted to strings.[^s1] For OpenID Connect providers the object also carries the encoded ID token and its decoded payload, but Salesforce does not validate that token itself, so a handler that relies on its claims should verify it with `Auth.JWTUtil` and `Auth.JWT`.[^s1] A companion interface, `Auth.ConfirmUserRegistrationHandler`, adds a `confirmUser()` step during updates to check that the external identity is still mapped to the right user.[^s1]

When you create an auth provider in Setup, you can let Salesforce generate a registration handler template automatically, and you choose a user in **Execute Registration As** for the handler to run as.[^s4]

## A typical implementation

Salesforce's headless identity guide shows the common pattern for a Google login handler, available in Enterprise, Unlimited and Developer editions.[^s2]

- `createUser` looks up a user whose username equals the provider's email; if none exists it builds one, with an account, a contact and a named profile.[^s2]
- If a matching user already exists, the sample only refreshes first name, last name and email rather than creating a duplicate.[^s2]
- A helper fills required User fields, caps the alias at 8 characters, and sets time zone, email encoding and locale defaults.[^s2]

Salesforce labels this sample as for demonstration only and asks you to test it before production use.[^s2] Headless self-registration on Experience Cloud sites uses a different interface, `Auth.HeadlessSelfRegistrationHandler`, whose `createUser` receives a profile ID, the user data, a JSON string of custom fields, an experience ID and a password.[^s3]

## Limits and gotchas

- The generated template is only a starting point: in Trailhead's Facebook exercise the autogenerated handler fails and must be replaced with a working class.[^s4]
- Don't set Execute Registration As to your own admin account in production; Trailhead recommends a dedicated service account instead.[^s4]
- Inserting the User together with other records in one transaction is restricted in some cases, so plan account and contact creation carefully.[^s1]
- The demo matches users on email alone; decide deliberately which provider attribute is stable enough to link accounts.[^s2]

## When to use it (and when not)

Use a registration handler whenever an auth provider brings users in, whether for employee social sign-on or customer and partner logins on Experience Cloud sites.[^s1][^s4] For headless, API-driven sign-up without an external provider, use the headless self-registration handler.[^s3]

## Connections

The registration handler is part of `kt:salesforce-identity` and is one of the platform's `kt:apex-interfaces`, so it `dependsOn` `kt:apex`.[^s1] It is `consumedBy` `kt:openid-connect-authentication-providers` and `kt:custom-authentication-providers`, which both delegate user mapping to it, and it powers `kt:social-sign-on`.[^s1][^s4] It reads ID tokens that are `kt:json-web-token` values.[^s1] It `contrastsWith` `kt:just-in-time-provisioning`, the SAML-side way of creating users at login. It relates to `kt:headless-identity` and `kt:experience-cloud-identity`, where external users are created, and to `kt:user-management`.[^s2][^s3]

## Sources
[^s1]: Salesforce Developers, "RegistrationHandler Interface | Apex Reference Guide". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_auth_plugin.htm (accessed 2026-12-05)
[^s2]: Salesforce Developers, "Create an Authentication Provider Registration Handler | Headless Identity Implementation Guide". https://developer.salesforce.com/docs/platform/headless-identity-impl-guide/guide/headless-identity-auth-provider-registration-handler.html (accessed 2026-12-05)
[^s3]: Salesforce Developers, "Create a Headless Registration Handler | Headless Identity Implementation Guide". https://developer.salesforce.com/docs/platform/headless-identity-impl-guide/guide/headless-identity-create-headless-registration-handler.html (accessed 2026-12-05)
[^s4]: Trailhead, "Set Up Social Sign-On | External Identity Basics". https://trailhead.salesforce.com/identity/identity_external/identity_external_social (accessed 2026-12-05)
