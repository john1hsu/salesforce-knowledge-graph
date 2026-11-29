---
id: kt:custom-notifications
type: Feature
title: Custom Notifications
aliases: [custom notification, Custom Notification Types, CustomNotificationType, Send Custom Notification action, customNotificationAction, Messaging.CustomNotification, Notification Builder custom notifications]
domain: automation
summary: >-
  Admin-defined notification types that flows, Apex and the REST Actions API use to send short in-app desktop
  and Salesforce mobile (push) alerts to users, groups, queues or record teams, with a tap-through target record or page.
release: "Winter '27"
status: current
broader: [kt:process-automation]
related: [kt:email-alerts, kt:record-triggered-flow, kt:salesforce-mobile-app, kt:process-builder]
relations:
  - {predicate: consumedBy, object: kt:flow-builder}
  - {predicate: integratesWith, object: kt:invocable-actions-api}
  - {predicate: consumedBy, object: kt:apex}
  - {predicate: configuredVia, object: kt:tooling-api}
  - {predicate: governedBy, object: kt:push-notification-limits}
sources:
  - id: s1
    title: "Custom Notification Actions (Actions Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_custom_notification.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "CustomNotification Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_Messaging_CustomNotification.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "CustomNotificationType (Salesforce Mobile Notifications Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.pushImplGuide.meta/pushImplGuide/tooling_api_objects_customnotificationtype.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "Push Notification Limits (Salesforce Mobile Notifications Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.pushImplGuide.meta/pushImplGuide/pns_limits.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "Automate This! — Migrate Processes to Flow and Use Custom Notifications"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2022/automate-this-migrate-processes-to-flow-and-use-custom-notifications
    type: official-blog
    accessed: 2026-11-29
created: 2026-11-29
---

# Custom Notifications

**Custom notifications** let automation tap a person on the shoulder inside Salesforce. An admin defines a **custom notification type**, and a flow, Apex code or a REST call then sends a short message with a title, a body and a target record or page. The message shows in the notification tray on desktop, as a push notification in the Salesforce mobile app, or both, depending on the channels enabled on the type.[^s1][^s3] The Send Custom Notification action has been available since API version 46.0.[^s1]

## How it works

**1. Define the type.** In Setup, Notification Builder > Custom Notifications holds the types.[^s5] Under the hood each type is a `CustomNotificationType` record with a unique name of up to 80 characters, an optional description, and two boolean channel flags, `Desktop` and `Mobile`, which both default to false. Types can ship in managed packages, so they carry a namespace and manageable state. Creating or editing a type needs the Customize Application permission.[^s3]

**2. Send it.** The same payload is available from three entry points:

- **Flow:** the *Send Custom Notification* core action, typically from a record-triggered flow. It takes the type ID, title, body, recipient IDs, an optional sender and a target.[^s5]
- **REST Actions API:** a POST to `/services/data/vXX.X/actions/standard/customNotificationAction` with an `inputs` array. The response returns `isSuccess` and any errors.[^s1]
- **Apex:** `Messaging.CustomNotification`, built with setters or a six-argument constructor, then delivered with `send(Set<String> recipients)`.[^s2]

**Inputs.** `customNotifTypeId`, `recipientIds`, `title` and `body` are required. The title can be up to 250 characters and the body up to 750. `recipientIds` takes up to 500 values. Each value can be a user, group or queue, an account (when account teams are on) or an opportunity (when team selling is on). You must supply either `targetId` (a record) or `targetPageRef` (a PageReference in JSON form). An optional `actionGroup` makes mobile pushes actionable.[^s1]

## Limits and gotchas

- **Permission:** in orgs created in Winter '21 or later, the sender needs the *Send Custom Notifications* user permission for user-context flows, REST and Apex. Processes and system-context flows don't need it.[^s1]
- **Apex runs in user mode by default,** so `send()` fails if the running user lacks that permission.[^s2]
- **A target is mandatory.** If neither target is set, Apex throws an exception. A dummy ID such as `000000000000000AAA` avoids the error, but then tapping the notification no longer opens anything. If both targets are set, the client app picks one.[^s2]
- **Mobile push caps:** an org can deliver up to 20,000 iOS and 10,000 Android pushes per hour. Only deliverable pushes count, such as recipients who have the app installed. Once the cap is reached, notifications are still created for in-app display and REST retrieval.[^s4]
- Clients may truncate long titles and bodies.[^s2]
- **Don't hard-code IDs.** Salesforce's admin team recommends keeping the type ID and group IDs in custom labels rather than typing them into the flow. Look up the type ID with a query on `CustomNotificationType`.[^s5]
- **Send asynchronously when you can.** Put the action on an asynchronous path of a record-triggered flow, so a failed notification doesn't roll back the record save that triggered it.[^s5]

## When to use it (and when not)

Use custom notifications for timely in-app nudges, such as a new inbound email on a case, an approval waiting, or a high-value deal changing stage. They are a good fit when the recipient works in Lightning Experience or the mobile app and one tap should take them to the record.[^s5][^s1] Use **email alerts** when the message must reach someone outside Salesforce, or needs a formatted, templated body. Custom notification text is short plain text, capped at 750 characters for the body.[^s1] For high-volume system-to-system signalling, use platform events instead. Custom notifications are meant for people, and mobile delivery is rate-limited per hour.[^s4]

## Connections

Custom notifications sit under **process automation** as one of the action types that automation calls. Most often a **record-triggered flow** built in **Flow Builder** sends them. They are also a common target when migrating actions off **Process Builder**.[^s5] The flow action is a standard action in the **Invocable Actions API**, and **Apex** can send the same message through `Messaging.CustomNotification`.[^s1][^s2] Types are metadata that the **Tooling API** exposes.[^s3] Mobile delivery goes through the **Salesforce mobile app** and is subject to the **push notification limits**.[^s4] **Email alerts** are the email-based sibling for recipients outside the app.[^s1]

## Sources

[^s1]: Salesforce Developers, "Custom Notification Actions (Actions Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_custom_notification.htm (accessed 2026-11-29)
[^s2]: Salesforce Developers, "CustomNotification Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_Messaging_CustomNotification.htm (accessed 2026-11-29)
[^s3]: Salesforce Developers, "CustomNotificationType (Salesforce Mobile Notifications Implementation Guide)". https://developer.salesforce.com/docs/atlas.en-us.pushImplGuide.meta/pushImplGuide/tooling_api_objects_customnotificationtype.htm (accessed 2026-11-29)
[^s4]: Salesforce Developers, "Push Notification Limits (Salesforce Mobile Notifications Implementation Guide)". https://developer.salesforce.com/docs/atlas.en-us.pushImplGuide.meta/pushImplGuide/pns_limits.htm (accessed 2026-11-29)
[^s5]: Salesforce Admins, "Automate This! — Migrate Processes to Flow and Use Custom Notifications". https://admin.salesforce.com/blog/2022/automate-this-migrate-processes-to-flow-and-use-custom-notifications (accessed 2026-11-29)
