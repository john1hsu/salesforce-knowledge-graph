---
id: kt:dynamic-client-registration
type: Feature
title: Dynamic Client Registration
aliases: [DCR, OAuth dynamic client registration, OpenID Connect Dynamic Client Registration, OpenID Connect Dynamic Client Registration for External API Gateways, RFC 7591, /services/oauth2/register, initial access token]
domain: identity
summary: >-
  The OAuth and OpenID Connect protocol for registering a client app by API call instead of by hand. Salesforce supports
  it at /services/oauth2/register so an external API gateway, such as MuleSoft Anypoint Platform, can create connected
  apps and use Salesforce as its authorization server.
release: "Winter '27"
status: current
broader: [kt:oauth-2-flows-in-salesforce, kt:openid-connect]
related: [kt:mulesoft-anypoint-platform, kt:oauth-scopes, kt:external-client-apps]
relations:
  - {predicate: implements, object: kt:oauth-2-0}
  - {predicate: configuredVia, object: kt:connected-apps}
  - {predicate: dependsOn, object: kt:oauth-token-revocation-and-introspection}
  - {predicate: consumedBy, object: kt:anypoint-api-manager}
  - {predicate: contrastsWith, object: kt:salesforce-hosted-mcp-servers}
sources:
  - id: s1
    title: "OpenID Connect Dynamic Client Registration for External API Gateways"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.remoteaccess_oidc_dynamic_client_reg_flow.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Generate an Initial Access Token"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.remoteaccess_oidc_initial_access_token.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Connected App Use Cases"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.connected_app_about.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Configuring OpenID Connect Client Management"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/access-management/configure-client-management-openid-task
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc7591.html
    type: standards-body
    accessed: 2026-12-16
  - id: s6
    title: "Security Best Practices (Salesforce Hosted MCP Servers)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/security-best-practices.html
    type: official-docs
    accessed: 2026-12-16
created: 2026-12-16
---

# Dynamic Client Registration

Every OAuth client needs an identity at the authorization server before it can ask for a token. Usually an admin creates it by hand. Dynamic client registration (DCR) lets software do it: the caller posts the client's metadata to a registration endpoint and gets back a client ID and, where one is issued, a client secret.[^s5] In Salesforce, the feature is aimed at one job. A resource server such as an external API gateway registers client apps as **connected apps**, and Salesforce acts as the independent authorization server protecting that gateway's APIs.[^s1]

## How it works in Salesforce

Salesforce says this is not a typical authorization flow. It chains registration, an ordinary OAuth grant and token introspection.[^s1]

1. An admin creates a connected app for the gateway and generates an **initial access token** for it.[^s1]
2. The gateway is set up with an OpenID token enforcement policy and Salesforce as its client management provider.[^s1]
3. When a developer requests API access, the gateway sends a POST to `/services/oauth2/register` with the initial access token as a bearer token and a JSON body.[^s1]
4. Salesforce creates a connected app for that client and returns its client ID and secret.[^s1]
5. The client runs an OAuth flow and presents its access token to the gateway. The gateway checks the token at Salesforce's introspection endpoint before it releases data.[^s1]

The response uses HTTP 201. Besides the credentials, it includes a registration access token, a registration client URI and the secret's expiry, which is 0 in Salesforce's example.[^s1] Under RFC 7591, 0 means the secret does not expire.[^s5]

## The initial access token

RFC 7591 makes an initial access token necessary when the server limits who may register clients.[^s5] Salesforce requires one. To get it, open the connected app from App Manager with **View**, then click **Generate** under *Initial Access Token for Dynamic Client Registration*. This takes the Manage Connected Apps permission.[^s2] Clicking **Regenerate** invalidates the previous token, so every gateway that uses it must be updated.[^s2]

## Using it with Anypoint Platform

MuleSoft names Salesforce, Okta and OpenAM as example DCR providers for client management. Its API portals then register client applications with the provider when developers request access.[^s4] For Salesforce, the main settings are:

- **Client Registration URL**: the org's OAuth base URL followed by `/register`.[^s4]
- **Authorization Header**: the word `Bearer` followed by the initial access token.[^s4][^s2]
- **Token Introspection Client**: the ID and secret of a confidential client that is able to introspect all tokens from all clients, not just its own.[^s4]

## Limits and gotchas

- **Cap of 100.** At most 100 OAuth 2.0 connected apps can be registered through the endpoint, so it does not suit a portal with an open-ended number of clients.[^s1]
- **Scopes are bounded by the parent app.** Requested scopes must be a subset of the gateway connected app's scopes. Name them explicitly rather than relying on defaults, which can be broader than the client needs.[^s1]
- **Grant and response types are not enforced.** Salesforce accepts these fields but neither stores nor restricts them, so they are not a security control.[^s1]
- **It produces connected apps.** Creating connected apps has been restricted since Spring '26, and Salesforce recommends external client apps instead.[^s3] The DCR article describes only connected apps and does not say how the restriction affects the endpoint, so test it in your org before designing around it.[^s1]
- **Do not assume full lifecycle management.** MuleSoft warns that its update and delete calls do not work directly against an identity provider; they need a hook you control.[^s4]

## When to use it (and when not)

Use DCR when a gateway outside Salesforce must trust Salesforce-issued tokens and developers request API access through a portal.[^s1][^s4] For a handful of known integrations, register each client by hand as an external client app, which is Salesforce's recommended app type.[^s3]

**It is not a way to connect AI agents to Salesforce-hosted MCP servers.** Those servers do not support DCR; an administrator must create an external client app, which keeps control central.[^s6]

## Connections

DCR sits under the **OAuth 2.0 flows in Salesforce** and extends **OpenID Connect**, with **connected apps** as both its starting point and its output.[^s1] It **depends on token introspection**, because the gateway validates each token that way.[^s1] **Anypoint Platform** is the main consumer: access requested for an API there triggers the registration.[^s4] **OAuth scopes** on the parent app cap what registered clients can ask for.[^s1] It **contrasts with Salesforce Hosted MCP Servers**, which rule it out.[^s6]

## Sources

[^s1]: Salesforce Help, "OpenID Connect Dynamic Client Registration for External API Gateways". https://help.salesforce.com/s/articleView?language=en_US&id=sf.remoteaccess_oidc_dynamic_client_reg_flow.htm&type=5 (accessed 2026-12-16)
[^s2]: Salesforce Help, "Generate an Initial Access Token". https://help.salesforce.com/s/articleView?language=en_US&id=sf.remoteaccess_oidc_initial_access_token.htm&amp=&type=5 (accessed 2026-12-16)
[^s3]: Salesforce Help, "Connected App Use Cases". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.connected_app_about.htm&type=5 (accessed 2026-12-16)
[^s4]: MuleSoft Documentation, "Configuring OpenID Connect Client Management". https://docs.mulesoft.com/access-management/configure-client-management-openid-task (accessed 2026-12-16)
[^s5]: IETF, "RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol". https://rfc-editor.org/rfc/rfc7591.html (accessed 2026-12-16)
[^s6]: Salesforce Developers, "Security Best Practices" (Hosted MCP Servers). https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/security-best-practices.html (accessed 2026-12-16)
