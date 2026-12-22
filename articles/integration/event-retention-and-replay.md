---
id: kt:event-retention-and-replay
type: Feature
title: Event Retention and Replay
aliases: [event bus retention, event replay, replay ID, ReplayId, message durability, durable streaming, replay preset]
domain: integration
summary: >-
  The Salesforce event bus keeps platform events and change events for a fixed retention window and stamps each with
  an opaque replay ID, so subscribers can reconnect and resume from a stored position instead of losing events.
release: "Winter '27"
status: current
broader: [kt:event-driven-architecture, kt:platform-events]
related: [kt:change-data-capture, kt:streaming-api, kt:integration-error-handling-and-retry, kt:idempotent-integration-design, kt:apex-triggers]
relations:
  - {predicate: queriedWith, object: kt:pub-sub-api}
  - {predicate: configuredVia, object: kt:managed-event-subscriptions}
  - {predicate: enables, object: kt:integration-error-handling-and-retry}
sources:
  - id: s1
    title: "Event Message Durability (Pub/Sub API)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pub-sub-api/guide/event-message-durability.html
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "Message Durability (Streaming API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_streaming.meta/api_streaming/using_streaming_api_durability.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Subscribe RPC Method (Pub/Sub API Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pub-sub-api/references/methods/subscribe-rpc.html
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Retry Long-Lived RPC Calls After an Error Occurs (Pub/Sub API)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pub-sub-api/guide/retry-rpc-calls.html
    type: official-docs
    accessed: 2026-12-22
  - id: s5
    title: "Comparing setResumeCheckpoint() and EventBus.RetryableException (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_compare_checkpoint_retryable.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s6
    title: "Best Practices for Writing Platform Event Triggers"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/platform-events-debugging/apply-best-practices-writing-platform-triggers
    type: official-learning
    accessed: 2026-12-22
created: 2026-12-22
---

# Event Retention and Replay

The Salesforce event bus is durable: instead of delivering an event once and forgetting it, it stores platform events and change data capture (CDC) events for a retention window, and every stored event carries a **replay ID** marking its position in the stream.[^s1] A subscriber that disconnects can come back, ask for everything after the last replay ID it processed, and catch up without data loss, as long as it returns inside the window.[^s1][^s2]

## How it works

**Retention.** High-volume platform events and change events are kept for 72 hours. Legacy standard-volume events (only those defined before Spring '19), PushTopic and generic streaming events are kept for 24 hours.[^s2] Purging can lag, so older events sometimes still come back, but Salesforce guarantees nothing beyond 72 hours.[^s1]

**Replay IDs.** The system sets the replay ID on delivery. It is opaque and not guaranteed to be contiguous, so a client must never compute the next ID from a stored one.[^s1] The Subscribe reference advises storing it as bytes, since it is not guaranteed to be a number.[^s3] Replay IDs may also stop being unique after maintenance such as an org migration; to identify a specific event, use the event's own ID field (`EventUuid` in Streaming API).[^s1][^s2]

**Choosing a start point.** In Pub/Sub API the first `FetchRequest` sets a `replay_preset`:[^s3]

- `LATEST` (the default) starts at the tip of the stream, so the client gets only new events.[^s3]
- `CUSTOM` plus a stored `replay_id` resumes after that event; the reference says to save the newer of the last processed event's ID and the latest keepalive's ID.[^s3]
- `EARLIEST` replays everything still retained; use it sparingly because it can slow performance.[^s3]

The older CometD-based Streaming API expresses the same choices as a stored replay ID, `-1` (new events only, the default) or `-2` (all retained events), and needs API version 37.0 or later.[^s2]

**Server-side tracking.** With managed event subscriptions (beta), the server keeps the committed replay ID, and an `errorRecoveryReplay` setting picks `LATEST` or `EARLIEST` when that ID turns out to be invalid.[^s4]

## Replay inside the org: Apex trigger checkpoints

Platform event triggers use the same positions. `setResumeCheckpoint()` records the replay ID of the last event processed, so after an uncaught or limit exception the trigger refires starting with the next event; DML already done is committed and there is no limit on checkpoints.[^s5] Throwing `EventBus.RetryableException` instead rolls back the batch's DML and resends the whole batch, up to nine retries after the first run.[^s5] When retries run out, Trailhead says the trigger moves to an error state and stops processing new events.[^s6] Without a checkpoint, a limit exception loses the unprocessed rest of the batch.[^s6]

## Limits and gotchas (Winter '27)

- A stored replay ID older than the window fails with `INVALID_ARGUMENT` ("The Replay ID validation failed"); resubscribe with `LATEST` or `EARLIEST`.[^s4]
- Salesforce's recovery pattern for transient server errors is to retry Subscribe with `CUSTOM` and the stored ID, with capped retries and exponential backoff.[^s4]
- On rare occasions an org move can reset the retained stream, making stored events inaccessible, so the bus is not an archive.[^s1]
- Replaying from a checkpoint or after a reconnect can redeliver events a consumer already handled, so consumers should deduplicate by event ID.[^s1][^s5]

## When to use it (and when not)

Use replay for short outages and redeploys of an external subscriber, and checkpoints for Apex triggers that may hit governor limits mid-batch.[^s3][^s5] A consumer that may be offline longer than three days needs another catch-up path, such as a bulk resync, because `EARLIEST` only returns what is still retained.[^s3] Retained events are a delivery buffer, not a system of record.[^s1]

## Connections

Retention and replay are a property of **platform events** and **change data capture**, the two event types on the bus, and underpin Salesforce's **event-driven architecture**.[^s1] External clients reach them through **Pub/Sub API** (presets) or the legacy **Streaming API** (`-1`/`-2`).[^s2][^s3] **Managed event subscriptions** move replay tracking to the server.[^s4] Replay is what makes **integration error handling and retry** possible for subscribers, and because redelivery happens, it pairs with **idempotent integration design**.[^s4][^s1] Inside the org, **Apex triggers** on platform events use resume checkpoints and retryable exceptions.[^s5]

## Sources

[^s1]: Salesforce Developers, "Event Message Durability" (Pub/Sub API). https://developer.salesforce.com/docs/platform/pub-sub-api/guide/event-message-durability.html (accessed 2026-12-22)
[^s2]: Salesforce Developers, "Message Durability" (Streaming API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_streaming.meta/api_streaming/using_streaming_api_durability.htm (accessed 2026-12-22)
[^s3]: Salesforce Developers, "Subscribe RPC Method" (Pub/Sub API Reference). https://developer.salesforce.com/docs/platform/pub-sub-api/references/methods/subscribe-rpc.html (accessed 2026-12-22)
[^s4]: Salesforce Developers, "Retry Long-Lived RPC Calls After an Error Occurs" (Pub/Sub API). https://developer.salesforce.com/docs/platform/pub-sub-api/guide/retry-rpc-calls.html (accessed 2026-12-22)
[^s5]: Salesforce Developers, "Comparing setResumeCheckpoint() and EventBus.RetryableException" (Platform Events Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_compare_checkpoint_retryable.htm (accessed 2026-12-22)
[^s6]: Trailhead, "Best Practices for Writing Platform Event Triggers". https://trailhead.salesforce.com/content/learn/modules/platform-events-debugging/apply-best-practices-writing-platform-triggers (accessed 2026-12-22)
