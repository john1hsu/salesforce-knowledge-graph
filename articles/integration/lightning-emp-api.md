---
id: kt:lightning-emp-api
type: API
title: lightning/empApi (Emp API)
aliases: [empApi, Emp API, lightning-emp-api, "lightning:empApi", EMP API module]
domain: integration
summary: >-
  The Lightning JavaScript module (lightning/empApi for Lightning web components, lightning:empApi for Aura) that
  lets a component in Lightning Experience subscribe to streaming event channels over the page's shared CometD
  connection, without writing CometD handshake code.
release: "Winter '27"
status: current
broader: [kt:streaming-api, kt:lightning-web-components]
related: [kt:aura-components, kt:ui-update-based-on-data-changes, kt:event-retention-and-replay, kt:lightning-message-service, kt:pub-sub-api]
relations:
  - {predicate: consumedBy, object: kt:ui-update-based-on-data-changes}
  - {predicate: integratesWith, object: kt:platform-events}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: governedBy, object: kt:platform-event-allocations}
  - {predicate: dependsOn, object: kt:lightning-experience}
sources:
  - id: s1
    title: "lightning/empApi — Lightning Component Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-emp-api.html
    type: official-docs
    accessed: 2026-12-29
  - id: s2
    title: "Example: Subscribe to and Replay Events Using a Lightning Component (Streaming API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-streaming/guide/code-sample-lightning-cmp.html
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "Building Real-Time Lightning Apps Gets Even Simpler"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2018/10/building-real-time-lightning-apps-gets-even-simpler.html
    type: official-blog
    accessed: 2026-12-29
  - id: s4
    title: "lightning:empApi (Aura) — Lightning Component Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/aura-emp-api.html
    type: official-docs
    accessed: 2026-12-29
created: 2026-12-29
---

# lightning/empApi (Emp API)

`lightning/empApi` is the client-side library that Lightning components use to receive streaming events inside Lightning Experience.[^s1] A Lightning web component imports its functions from the `lightning/empApi` module; an Aura component drops a `<lightning:empApi>` tag into its markup and calls the same methods on that component reference.[^s1][^s4] Both forms need API version 44.0 or later.[^s1][^s4]

Salesforce shipped it in Winter '19. Before that, a developer who wanted live events in a Lightning page had to load CometD from a static resource, write an Apex controller for the session, and code the handshake and authentication by hand.[^s3] The Developers Blog put that boilerplate at close to a hundred lines for a basic case.[^s3] A Lightning page already held a CometD connection in the background but kept it for internal use; empApi opened that connection to custom components.[^s3]

## How it works

The module exposes five functions.[^s1]

- **`subscribe(channel, replayId, onMessageCallback)`** returns a promise that resolves to a subscription object; the callback fires once per received event.[^s1]
- **`unsubscribe(subscription, callback)`** takes that subscription object; its callback receives a result whose `successful` flag reflects the CometD unsubscribe reply.[^s1]
- **`onError(callback)`** registers one listener for server errors on the handshake, connect, subscribe and unsubscribe meta channels.[^s1] Call it once per component lifespan, because each call replaces the previous handler.[^s3]
- **`setDebugFlag(flag)`** switches console logging on or off, and **`isEmpEnabled()`** resolves to a Boolean telling you whether the library works in the current context.[^s1]

The replay ID sets where a subscription starts: `-1` takes only new events, `-2` also replays saved events, and a specific event's replay ID delivers every saved and new event after it.[^s1] Channels follow the streaming naming scheme, such as `/event/<Name>` for platform events, `/data/ChangeEvents` or `/data/<Object>ChangeEvent` for Change Data Capture, `/topic/<Name>` for PushTopics and `/u/<Name>` for generic events.[^s3] The Streaming API guide now labels PushTopic and generic events as legacy channel types.[^s2]

All empApi subscribers in one browser session share a single CometD connection, so several streaming components can sit on the same page.[^s1][^s3] The connection is not shared across user sessions; one user per browser is assumed.[^s1][^s2] A typical LWC registers `onError` and subscribes in `connectedCallback`, stores the returned subscription, and later passes it to `unsubscribe`.[^s1]

## Limits and gotchas

- **Concurrent CometD clients.** Every logged-in user running empApi counts as one concurrent client against an org cap it shares with all other CometD clients.[^s2] Salesforce therefore does not recommend it for apps or sites with many users, such as Experience Cloud sites.[^s2]
- **Desktop Lightning only.** It works in desktop browsers and is not supported in the Salesforce mobile app.[^s1][^s4]
- **Main window only.** It fails in a child window, a screen flow button, the utility bar pop-out or a child iframe of a Visualforce page.[^s1][^s4]
- **Aura callbacks.** Aura examples wrap empApi callbacks in `$A.getCallback` and keep the subscription in a component attribute.[^s4]

## When to use it (and when not)

Use empApi when a human user, sitting in a Lightning record page or console, needs to see events as they arrive, for example a refreshed record after an integration updates it.[^s2][^s3] It removes the custom CometD plumbing that the pre-Winter '19 approach required.[^s3] For large user populations, the per-user client cap makes it a poor fit.[^s2] It is also strictly a browser-side tool: it runs only in the main Lightning window of a desktop browser.[^s1]

## Connections

empApi is the Lightning-side client of `kt:streaming-api` and a building block for `kt:lightning-web-components` and `kt:aura-components`.[^s1][^s4] It **integrates with** `kt:platform-events` and `kt:change-data-capture` channels, and its replay IDs apply the retention rules described in `kt:event-retention-and-replay`.[^s1][^s3] It is the subscription mechanism **consumed by** `kt:ui-update-based-on-data-changes` and is **governed by** `kt:platform-event-allocations`, which hold the concurrent-client cap.[^s2] It **depends on** `kt:lightning-experience`, since it is not available in the mobile app.[^s1] It is listed beside `kt:pub-sub-api` as a related subscription route; empApi itself shares the CometD client cap with every other CometD client.[^s2] Unlike `kt:lightning-message-service`, which passes messages between components on one page, empApi brings server-side events into the page.[^s1]

## Sources
[^s1]: Salesforce Developers, "lightning/empApi" (Lightning Component Reference). https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-emp-api.html (accessed 2026-12-29)
[^s2]: Salesforce Developers, "Example: Subscribe to and Replay Events Using a Lightning Component" (Streaming API Developer Guide). https://developer.salesforce.com/docs/platform/api-streaming/guide/code-sample-lightning-cmp.html (accessed 2026-12-29)
[^s3]: Philippe Ozil, Salesforce Developers Blog, "Building Real-Time Lightning Apps Gets Even Simpler" (2018-10-25). https://developer.salesforce.com/blogs/2018/10/building-real-time-lightning-apps-gets-even-simpler.html (accessed 2026-12-29)
[^s4]: Salesforce Developers, "lightning:empApi" (Aura, Lightning Component Reference). https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/aura-emp-api.html (accessed 2026-12-29)
