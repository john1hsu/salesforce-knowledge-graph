---
id: kt:push-notification-limits
type: Limit
title: Push Notification Limits
aliases: [mobile push notification limits, hourly push notification limit, Salesforce mobile push limits]
domain: platform-architecture
summary: >-
  The org-wide hourly caps on mobile push notifications that Salesforce delivers to iOS and Android apps (20,000 iOS
  and 10,000 Android per hour), counting only deliverable pushes, plus the per-transaction metering of Apex push calls;
  once the cap is hit, notifications are still created in-app but no longer pushed.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:custom-notifications, kt:salesforce-mobile-app, kt:mobile-sdk, kt:external-client-apps, kt:connected-apps]
relations:
  - {predicate: queriedWith, object: kt:limits-class}
  - {predicate: dependsOn, object: kt:multitenancy}
sources:
  - id: s1
    title: "Push Notification Limits (Salesforce Mobile Notifications Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-push-notifications/guide/pns-limits.html
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Custom Notification Actions (Actions Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_custom_notification.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Apex Limits Functions for Push Notifications (Salesforce Mobile Notifications Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-push-notifications/guide/pns-apex-limits-functions.html
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "Sending Push Notifications (Salesforce Mobile Notifications Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-push-notifications/guide/pns-sending-notifications.html
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Step 1. Developer Registration with Mobile OS Vendors (Salesforce Mobile Notifications Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.pushImplGuide.meta/pushImplGuide/pns_dev_registration.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s6
    title: "Configure a Connected App or External Client App for FCM (Android) (Mobile SDK Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/push-android-conn-app.html
    type: official-docs
    accessed: 2026-12-13
created: 2026-12-13
---

# Push Notification Limits

**Push notification limits** are the org-wide caps on how many mobile push notifications Salesforce hands to Apple and Google for delivery to its own mobile app and to custom apps built with the Mobile SDK. They are an hourly allocation shared by everything in the org that sends pushes, which makes them a capacity-planning concern rather than a per-transaction one.[^s1]

## The limits (Winter '27)

The Salesforce Mobile Notifications Implementation Guide sets the following caps:[^s1]

- **Hourly org cap:** up to 20,000 iOS and 10,000 Android push notifications per hour, metered by clock hour (for example 4:00 to 4:59 UTC).[^s1]
- **Only deliverable pushes count.** A notification to 1,000 employees, 100 of whom haven't installed the app, counts as 900.[^s1]
- **Tests count too.** The limits apply to test and production notifications alike, and each push from the Test Push Notification page goes to one recipient and consumes the hourly allowance.[^s1]
- **Over the cap, push stops but the record stays:** extra notifications are still created for in-app display and REST retrieval; only the device push is skipped.[^s1]
- **Scope:** the caps don't apply to Marketing Cloud MobilePush, which has its own sending model. Flow Builder's custom notification action has separately documented limits.[^s1]

Apex code that calls `Messaging.PushNotification` is also metered per transaction. The `Limits` class exposes `getLimitMobilePushApexCalls()` for the allowance and `getMobilePushApexCalls()` for usage, so code can check headroom before sending.[^s3]

## How sends consume the allowance

Pushes can originate from Apex (the `Messaging.PushNotification` methods, often in triggers), from the push notification REST resource, or from custom notification types sent by flows, Process Builder or the `customNotificationAction` REST action.[^s4] A single custom notification call takes up to 500 recipient values, including users, groups, queues, accounts and opportunities, so one flow run fanned out to a large queue can consume a large slice of the hourly cap.[^s2] Because group and queue recipients expand to individual devices, the count that matters is deliverable devices, not API calls.[^s1][^s2]

## Gotchas

- Delivery depends on vendor setup: a mobile external client app or connected app must have push messaging enabled and carry the FCM server key or Apple certificate before anything is sent.[^s6][^s5]
- Push registration happens at the end of OAuth login, so a user gets no pushes until they have logged in to the app.[^s5]
- Apple doesn't guarantee delivery even after APNs accepts a message, so a push is a hint, not a guaranteed channel.[^s5]
- iOS and FCM testing need physical devices; FCM testing needs Google Play services rather than an emulator.[^s5]

## Design guidance

Treat push as best effort. Because over-limit notifications still land in the notification tray, critical information is never lost, only delayed until the user opens the app.[^s1] For high-volume alerts, prefer targeted recipients over whole queues, batch related events into one notification, and avoid flows that push on every record change during data loads, since test and bulk activity draw on the same hourly pool as real alerts.[^s1][^s2]

## Connections

Push notification limits are one family within Salesforce's **governor limits**, enforced because the platform's **multitenancy** shares delivery capacity.[^s1] They govern **custom notifications**, whose mobile channel draws on this allowance, and pushes to the **Salesforce mobile app** and **Mobile SDK** apps.[^s1][^s4] Apex headroom is read with the **Limits class**.[^s3] Delivery to custom apps is set up on an **external client app** or a legacy **connected app**.[^s6]

## Sources

[^s1]: Salesforce Developers, "Push Notification Limits" (Salesforce Mobile Notifications Implementation Guide). https://developer.salesforce.com/docs/platform/mobile-push-notifications/guide/pns-limits.html (accessed 2026-12-13)
[^s2]: Salesforce Developers, "Custom Notification Actions" (Actions Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_custom_notification.htm (accessed 2026-12-13)
[^s3]: Salesforce Developers, "Apex Limits Functions for Push Notifications". https://developer.salesforce.com/docs/platform/mobile-push-notifications/guide/pns-apex-limits-functions.html (accessed 2026-12-13)
[^s4]: Salesforce Developers, "Sending Push Notifications". https://developer.salesforce.com/docs/platform/mobile-push-notifications/guide/pns-sending-notifications.html (accessed 2026-12-13)
[^s5]: Salesforce Developers, "Step 1. Developer Registration with Mobile OS Vendors". https://developer.salesforce.com/docs/atlas.en-us.pushImplGuide.meta/pushImplGuide/pns_dev_registration.htm (accessed 2026-12-13)
[^s6]: Salesforce Developers, "Configure a Connected App or External Client App for FCM (Android)" (Mobile SDK Developer Guide). https://developer.salesforce.com/docs/platform/mobile-sdk/guide/push-android-conn-app.html (accessed 2026-12-13)
