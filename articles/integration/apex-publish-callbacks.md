---
id: kt:apex-publish-callbacks
type: Feature
title: Apex Publish Callbacks
aliases: [publish callbacks, EventPublishFailureCallback, EventPublishSuccessCallback, platform event publish callback]
domain: integration
summary: >-
  Apex classes that implement EventBus.EventPublishFailureCallback and/or EventPublishSuccessCallback and are passed to
  EventBus.publish so code learns the final, asynchronous outcome of publishing high-volume platform events, for
  example to retry failed publishes.
release: "Winter '27"
status: current
broader: [kt:platform-events]
related: [kt:apex, kt:transactional-outbox-pattern, kt:apex-testing, kt:apex-logging-and-debug-logs]
relations:
  - {predicate: consumedBy, object: kt:integration-error-handling-and-retry}
sources:
  - id: s1
    title: "Get the Result of Asynchronous Platform Event Publishing with Apex Publish Callbacks (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_publish_callbacks.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s2
    title: "Apex Publish Callback Class (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_publish_callback_class.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s3
    title: "Apex Publish Callback Limits (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-publish-callback-limits.html
    type: official-docs
    accessed: 2027-01-02
  - id: s4
    title: "Test Apex Publish Callbacks (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-publish-callback-test.html
    type: official-docs
    accessed: 2027-01-02
  - id: s5
    title: "Get Asynchronous Publish Results with Apex Publish Callbacks (Platform Events Debugging module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/platform-events-debugging/get-asynchronous-publish-results-with-apex-publish-callbacks
    type: official-learning
    accessed: 2027-01-02
  - id: s6
    title: "Track Platform Event Publishing Using Apex Callbacks"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/08/track-platform-event-publishing-using-apex-callbacks.html
    type: official-blog
    accessed: 2027-01-02
created: 2027-01-02
---

# Apex Publish Callbacks

Apex publish callbacks let Apex code find out whether a platform event was actually published. Publishing with
`EventBus.publish()` is always asynchronous, so the `Database.SaveResult` it returns only reports whether the event
was queued, not the final outcome.[^s1][^s6] Immediate problems, such as a missing required field, still come back in
the save result; otherwise Salesforce publishes the event when resources allow and hands the final result to the
callback.[^s1] Callbacks work with high-volume platform events; legacy standard-volume events aren't supported.[^s1]

## How it works

A callback is an Apex class that implements one or both `EventBus` interfaces, and an instance of it is passed as the
second argument to `EventBus.publish`, for a single event or a list.[^s1][^s2]

- `EventBus.EventPublishFailureCallback` declares `onFailure(EventBus.FailureResult result)`, called when publishing fails.[^s2][^s5]
- `EventBus.EventPublishSuccessCallback` declares `onSuccess(EventBus.SuccessResult result)`, called when it succeeds.[^s2][^s5]
- Both result types expose `getEventUuids()`, which lists the affected events' UUIDs but not the event data itself.[^s2]

Because results carry only UUIDs, the usual pattern is to keep a map from each event's `EventUuid` to whatever the
callback needs, such as the data to rebuild and republish a failed event.[^s2][^s6] `EventUuid` is read-only and is
filled in before publishing only when the event is created with `sObjectType.newSObject(null, true)`; a plain
constructor such as `new Order_Event__e()` leaves it empty.[^s6] The callback runs later in its own asynchronous
transaction, and the instance's state is persisted between the publish call and the callback.[^s6]

Callbacks run as the Automated Process user, so records they create show that user as creator and owner unless code
sets `OwnerId` explicitly.[^s1][^s5] The blog recommends passing the original user's context in through the
callback's constructor, since the event itself doesn't record who published it.[^s6]

## Limits and gotchas

- **Size budget.** All publish callbacks in an org share a cumulative limit of 5 MB over a rolling 30 minutes.[^s3]
- **How size is counted.** A callback's size is its class variables plus class overhead, counted at publish time, even when the event later succeeds and the callback never runs.[^s3]
- **Monitoring.** The REST `limits` resource reports current usage as `PublishCallbackUsageInApex`.[^s3]
- **Recursion cap.** A callback can republish with a callback at most 10 times in a chain; Trailhead notes this cap applies if your code sets no retry limit of its own.[^s3][^s5]
- **Keep state small.** Publish lists rather than single events, keep the UUID map lean, avoid the generic `SObject` type, and query extra data instead of storing it.[^s5][^s6]
- **Success handling has a cost.** Processing every success in `onSuccess` can affect performance and Apex limits, so implement it only when needed.[^s2]
- **Debug logs.** Callbacks appear in logs only after you add a trace flag for the Automated Process user.[^s5]

## Testing

In tests, `Test.getEventBus().fail()` makes queued events fail immediately and invokes `onFailure`, while
`Test.getEventBus().deliver()` or `Test.stopTest()` delivers them and invokes `onSuccess`.[^s4][^s5] As with any Apex,
these tests are needed for code coverage before deployment or packaging.[^s4]

## When to use it (and when not)

Use a failure callback when losing an event matters, for example in an outbox-style integration where a failed
publish should be retried or logged. Trailhead's sample caps its own retries at two attempts, well under the platform
ceiling.[^s5] Add a success callback only when downstream logic truly needs confirmation, because every callback
consumes the shared size budget.[^s2][^s3] For fire-and-forget notifications, checking the save result is often
enough.[^s1]

## Connections

- **Broader:** `kt:platform-events`, the high-volume event product whose publishing the callbacks observe.[^s1]
- **Consumed by:** `kt:integration-error-handling-and-retry`, since failure callbacks are the in-Apex hook for retrying failed publishes.[^s5][^s6]
- **Related:** `kt:apex` (the interfaces live in the `EventBus` namespace), `kt:transactional-outbox-pattern` (reliable publishing), `kt:apex-testing` (test event bus methods) and `kt:apex-logging-and-debug-logs` (Automated Process trace flags).[^s2][^s4][^s5]

## Sources

[^s1]: Salesforce Developers, "Get the Result of Asynchronous Platform Event Publishing with Apex Publish Callbacks". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_publish_callbacks.htm (accessed 2027-01-02)
[^s2]: Salesforce Developers, "Apex Publish Callback Class". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_publish_callback_class.htm (accessed 2027-01-02)
[^s3]: Salesforce Developers, "Apex Publish Callback Limits". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-publish-callback-limits.html (accessed 2027-01-02)
[^s4]: Salesforce Developers, "Test Apex Publish Callbacks". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-publish-callback-test.html (accessed 2027-01-02)
[^s5]: Trailhead, "Get Asynchronous Publish Results with Apex Publish Callbacks". https://trailhead.salesforce.com/content/learn/modules/platform-events-debugging/get-asynchronous-publish-results-with-apex-publish-callbacks (accessed 2027-01-02)
[^s6]: Salesforce Developers Blog, "Track Platform Event Publishing Using Apex Callbacks". https://developer.salesforce.com/blogs/2024/08/track-platform-event-publishing-using-apex-callbacks.html (accessed 2027-01-02)
