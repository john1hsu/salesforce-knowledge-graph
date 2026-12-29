---
id: kt:salesforce-platform-apis-postman-collection
type: Tool
title: Salesforce Platform APIs Postman Collection
aliases: [Salesforce APIs for Postman, Salesforce API Postman Collection, postman-salesforce-apis, Salesforce Postman collection]
domain: integration
summary: >-
  A free collection of 250+ ready-made Postman requests and example responses for Salesforce Platform APIs (REST,
  Bulk, Composite, Connect, GraphQL, Metadata, Tooling, UI and more), published in the Salesforce Developers public
  Postman workspace so developers can fork it, authorize against an org and explore the APIs without writing code.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:workbench, kt:trailhead-playground, kt:api-request-limits, kt:oauth-2-flows-in-salesforce]
relations:
  - {predicate: dependsOn, object: kt:rest-api}
  - {predicate: dependsOn, object: kt:external-client-apps}
  - {predicate: alternativeTo, object: kt:workbench}
  - {predicate: integratesWith, object: kt:graphql-api}
  - {predicate: integratesWith, object: kt:connect-api}
sources:
  - id: s1
    title: "Salesforce APIs for Postman (forcedotcom/postman-salesforce-apis README)"
    publisher: GitHub (forcedotcom)
    url: https://github.com/forcedotcom/postman-salesforce-apis
    type: community
    accessed: 2026-12-29
  - id: s2
    title: "Explore the Salesforce APIs with the Upgraded Postman Collection"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2021/01/explore-the-salesforce-apis-with-the-upgraded-postman-collection
    type: official-blog
    accessed: 2026-12-29
  - id: s3
    title: "Explore the Salesforce APIs with a Postman Collection"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/03/explore-the-salesforce-apis-with-a-postman-collection
    type: official-blog
    accessed: 2026-12-29
  - id: s4
    title: "Quick Start: Connect Postman to Salesforce — Set Up and Connect Postman"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/quick-start-connect-postman-to-salesforce/set-up-and-connect-postman
    type: official-learning
    accessed: 2026-12-29
  - id: s5
    title: "Postman API Client — Get Started with Postman"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/postman-api-client/get-started-with-postman
    type: official-learning
    accessed: 2026-12-29
  - id: s6
    title: "The Salesforce Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-12-29
created: 2026-12-29
---

# Salesforce Platform APIs Postman Collection

The Salesforce Platform APIs Postman collection is a library of pre-built HTTP requests, with example responses, that lets developers, admins and architects call Salesforce APIs from the Postman API client instead of writing code first.[^s1] Its README describes more than 250 requests spread across folders for Auth, Bulk (v1 and v2), Composite, Connect, CPQ, Einstein Prediction Service, Event Platform, GraphQL, Metadata, REST, Subscription Management, Tooling and UI API.[^s1] The Salesforce Developers Blog likened it to a richer clone of Workbench's legacy REST explorer.[^s2]

## History

The collection began as a community project: a March 2020 Salesforce Developers Blog post introduced close to 200 request templates for about ten APIs, grouped one folder per API, with a template environment to fill in.[^s3] In January 2021 it was upgraded and published on the Postman API Network, so it could be imported from inside Postman in a couple of clicks; that release added about 45 templates for Connect REST API (Chatter) and Salesforce CPQ, and moved contributions to Postman public workspaces, where users fork the collection, open pull requests and pull updates without re-importing.[^s2] The GitHub repository that hosted the source was archived on July 21, 2025 and is now read-only, while the collection itself remains available to fork from the Salesforce Developers public Postman workspace.[^s1][^s4] The README states plainly that it is not officially supported by Salesforce or covered by SLAs.[^s1]

## How it works

Trailhead's current setup flow is short. You create a Postman workspace, fork the **Salesforce Platform APIs** collection from the public Salesforce Developers workspace, and configure an **External Client App** in the org.[^s4] In the fork's Variables tab, `clientId` and `clientSecret` take the app's consumer key and secret; on the Authorization tab the grant type is **Authorization Code (With PKCE)**, and "Get new access token" opens the Salesforce login and consent screen.[^s4] After authorizing, you copy the returned `instance_url` into the `_endpoint` variable so every request targets your org.[^s4] A quick test is `REST > GET Limits`, which should return 200 OK, followed by `POST SObject Create` on Account, which should return 201 Created.[^s4]

Older setups relied on a template environment with variables such as `url`, `version`, `username`, `password` and the security token, and the 2020 post listed SOAP login, the OAuth username-password flow and the JWT bearer flow among the supported ways to authenticate.[^s3] The `version` variable picks the API version in request paths; Winter '27 ships API version 68.0.[^s6]

## Limits and gotchas

- Postman in a browser hits cross-origin (CORS) restrictions; Trailhead has you install the Postman desktop agent, which is separate from the desktop app, to get around them.[^s5]
- The README calls the desktop app the recommended install; the web route takes longer and needs CORS configured in the Salesforce org.[^s1]
- Trailhead warns to stay logged in to only one Trailhead Playground in the browser while authorizing, and to turn on "Follow Authorization header" if a redirect changes the hostname.[^s4]
- SOAP `login()` in API versions 31.0 through 64.0 retires in Summer '27, and from December 1, 2026 users calling it need the Use Any API Auth permission, so prefer the OAuth folders over SOAP login.[^s6]
- Requests run against a real org: Trailhead's project targets a Trailhead Playground, and its SObject Create call writes an actual Account record.[^s4]

## When to use it (and when not)

Use the collection to learn an API's shape, prototype an integration's calls, reproduce a support issue or check response payloads before building middleware or Apex.[^s2][^s4] It is a developer exploration tool rather than a supported product, so production integrations should run through proper clients, named credentials or middleware rather than shared Postman workspaces.[^s1] For quick queries and metadata tasks without OAuth setup, Workbench is the older browser-based alternative.[^s2]

## Connections

The collection sits under `kt:salesforce-apis` and **depends on** `kt:rest-api` for most of its requests and on `kt:external-client-apps` for OAuth credentials in the current Trailhead flow.[^s1][^s4] It **integrates with** `kt:graphql-api` and `kt:connect-api`, which have their own folders, and it is an **alternative to** `kt:workbench`, whose REST explorer it was compared to.[^s1][^s2] It relates to `kt:trailhead-playground`, the usual target org in Trailhead's project, to `kt:oauth-2-flows-in-salesforce` for the grant types it uses, and to `kt:api-request-limits`, which its `GET Limits` request reports on.[^s3][^s4]

## Sources

[^s1]: GitHub (forcedotcom), "Salesforce APIs for Postman". https://github.com/forcedotcom/postman-salesforce-apis (accessed 2026-12-29)
[^s2]: Salesforce Developers Blog, "Explore the Salesforce APIs with the Upgraded Postman Collection". https://developer.salesforce.com/blogs/2021/01/explore-the-salesforce-apis-with-the-upgraded-postman-collection (accessed 2026-12-29)
[^s3]: Salesforce Developers Blog, "Explore the Salesforce APIs with a Postman Collection". https://developer.salesforce.com/blogs/2020/03/explore-the-salesforce-apis-with-a-postman-collection (accessed 2026-12-29)
[^s4]: Trailhead, "Quick Start: Connect Postman to Salesforce — Set Up and Connect Postman". https://trailhead.salesforce.com/content/learn/projects/quick-start-connect-postman-to-salesforce/set-up-and-connect-postman (accessed 2026-12-29)
[^s5]: Trailhead, "Postman API Client — Get Started with Postman". https://trailhead.salesforce.com/content/learn/modules/postman-api-client/get-started-with-postman (accessed 2026-12-29)
[^s6]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Winter '27 Release". https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-12-29)
