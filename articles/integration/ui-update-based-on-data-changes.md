---
id: kt:ui-update-based-on-data-changes
type: Pattern
title: UI Update Based on Data Changes
aliases: [UI update pattern, UI Update Based on Data Changes pattern, real-time UI update pattern]
domain: integration
summary: >-
  The asynchronous Salesforce integration pattern in which the Salesforce user interface updates itself when
  underlying data changes, by having a Lightning component subscribe to a streaming event channel instead of
  polling or waiting for the user to refresh.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:event-driven-architecture]
related: [kt:lightning-web-components, kt:lightning-emp-api, kt:change-data-capture, kt:pub-sub-api]
relations:
  - {predicate: partOf, object: kt:integration-patterns}
  - {predicate: dependsOn, object: kt:platform-events}
  - {predicate: dependsOn, object: kt:streaming-api}
  - {predicate: governedBy, object: kt:platform-event-allocations}
  - {predicate: contrastsWith, object: kt:polling-for-data-changes}
sources:
  - id: s1
    title: "UI Update Based on Data Changes (Integration Patterns and Practices)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_ui_updates_from_data_changes.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s2
    title: "Integration Patterns Overview"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/fundamentals/integration-patterns
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "Emp API (lightning/empApi) — Lightning Component Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-emp-api.html
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "Subscribe to Platform Event Notifications in a Lightning Component (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_lc.htm
    type: official-docs
    accessed: 2026-12-29
created: 2026-12-29
---

# UI Update Based on Data Changes

UI Update Based on Data Changes is the pattern in Salesforce's integration catalogue for one requirement: the Salesforce user interface must refresh automatically when Salesforce data changes.[^s2] The problem it answers is how to tell a user about an event without making them reload the screen and risk losing unsaved work.[^s1] The pattern selection guide files it as **data integration** with **asynchronous** timing, meaning near-real-time, message-based delivery rather than a blocking call.[^s2]

The catalogue's example is a service rep on the phone while a customer pays. The payment application updates Salesforce, and the rep's screen should show the order as paid at once.[^s1] A second scenario sends managers an alert whenever one of their reps closes a case as successful.[^s1]

## How it works

The pattern has three parts: something publishes an event when data changes, an event channel carries it, and a component in the page listens and redraws.[^s1][^s2]

- **Salesforce Architects (current guidance):** publish platform events from an Apex trigger or a flow, and subscribe from a Lightning component with a JavaScript library or through Pub/Sub API.[^s2] Platform events give near-real-time delivery with a 72-hour replay window.[^s2]
- **Integration Patterns and Practices guide (older wording):** use Streaming API, with a PushTopic whose query sets which record changes fire a notification and which fields it carries. A CometD client (Salesforce's Bayeux implementation) then runs in a Visualforce page or Lightning component.[^s1]

On the client side, Lightning components subscribe through the `lightning/empApi` module. It shares one CometD connection per browser session, so several streaming components can run at once.[^s3][^s4] `subscribe()` takes a channel, a replay ID and a callback that runs for each event. Replay ID `-1` receives only new events from the tip of the stream, while `-2` also replays saved events.[^s3] The module handles every streaming channel type: platform events, Change Data Capture events, PushTopic and generic events.[^s3] Aura components use `<lightning:empApi>`; Lightning web components import the module's functions.[^s4]

## Limits and gotchas

- **No delivery or order guarantee.** The catalogue says notifications can be lost or arrive out of order, so a design shouldn't rely on the UI as the only record of an event.[^s1][^s2]
- **Bulk API changes are silent.** Bulk API record changes don't generate these notifications.[^s1][^s2]
- **Concurrent-client cap.** Each logged-in user running empApi counts as one concurrent CometD client, and that cap is shared with every other CometD client. Delivery allocations count per channel and per browser session. Salesforce therefore advises against empApi for apps with many users, such as Experience Cloud sites.[^s4]
- **Runtime restrictions.** empApi runs only in Lightning Experience in desktop browsers, not in the Salesforce mobile app.[^s3] It also needs the main window: it fails in child windows, utility-bar pop-outs, Visualforce child iframes and buttons inside screen flows.[^s3]
- **Legacy transport.** The architect overview lists Streaming API as legacy but supported and points new event clients to Pub/Sub API.[^s2] Treat the PushTopic recipe in the older guide as a pattern for existing code rather than a new design.[^s1][^s2]
- **Security.** Org security still applies to the data in each notification, and the guide recommends HTTPS for Streaming API connections.[^s1]

## When to use it

Use it when users must see a change made elsewhere (by an integration, another user or automation) while the record is still open, and a missed update is tolerable or can be recovered by reloading.[^s1][^s2] The benefit is that it removes custom polling code and any user-driven refresh loop.[^s1] Because delivery isn't guaranteed, changes that must reach another system belong in a separate subscriber or data-integration pattern; this one serves the human-facing view.[^s1][^s2]

## Connections

The pattern is part of `kt:integration-patterns` and is a UI-level application of `kt:event-driven-architecture`.[^s2] It **depends on** `kt:platform-events` in Salesforce's current recommendation and on `kt:streaming-api` in the older PushTopic version.[^s1][^s2] On the client it is built with `kt:lightning-web-components` and `kt:lightning-emp-api`, which can also subscribe to `kt:change-data-capture` channels; `kt:pub-sub-api` is the recommended subscription route for new clients.[^s2][^s3] It is **governed by** `kt:platform-event-allocations`, whose concurrent-client and delivery caps limit how many users it can serve.[^s4] It **contrasts with** `kt:polling-for-data-changes`, the anti-pattern it replaces.[^s1]

## Sources
[^s1]: Salesforce Developers, "UI Update Based on Data Changes" (Integration Patterns and Practices). https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_ui_updates_from_data_changes.htm (accessed 2026-12-29)
[^s2]: Salesforce Architects, "Integration Patterns Overview". https://architect.salesforce.com/fundamentals/integration-patterns (accessed 2026-12-29)
[^s3]: Salesforce Developers, "Emp API (lightning/empApi)". https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-emp-api.html (accessed 2026-12-29)
[^s4]: Salesforce Developers, "Subscribe to Platform Event Notifications in a Lightning Component". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_lc.htm (accessed 2026-12-29)
