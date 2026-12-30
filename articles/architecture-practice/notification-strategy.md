---
id: kt:notification-strategy
type: Concept
title: Notification Strategy
aliases: [Salesforce notification strategy, user notification design, alerting strategy for users, notification channel strategy]
domain: architecture-practice
summary: >-
  The architect's plan for how a Salesforce solution tells people that something needs their attention: which
  events deserve a notification, which channel carries each one (email alerts, custom in-app and push notifications,
  Chatter posts, Slack messages), who receives it, and how channel limits and notification fatigue shape the design.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs]
related: [kt:custom-notifications, kt:email-alerts, kt:post-to-chatter-action, kt:slack-actions-in-flow, kt:salesforce-mobile-app, kt:change-management-and-adoption]
relations:
  - {predicate: governedBy, object: kt:email-limits}
  - {predicate: governedBy, object: kt:push-notification-limits}
  - {predicate: dependsOn, object: kt:flow-builder}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Mobile Notifications Overview (Salesforce Mobile Notifications Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-push-notifications/guide/pns-overview.html
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "Communicate Using the Action Element (Data and Actions in Flows)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/communicate-with-users-flow
    type: official-learning
    accessed: 2026-12-30
  - id: s3
    title: "Automate This! — Migrate Processes to Flow and Use Custom Notifications"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2022/automate-this-migrate-processes-to-flow-and-use-custom-notifications
    type: official-blog
    accessed: 2026-12-30
  - id: s4
    title: "Overview of Salesforce Email Limit Types"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000386730
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "Slack Actions (Actions Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.242.0.api_action.meta/api_action/actions_obj_slack.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s6
    title: "How Admins Can Connect Salesforce and Slack"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2021/how-admins-can-connect-salesforce-and-slack
    type: official-blog
    accessed: 2026-12-30
created: 2026-12-30
---

# Notification Strategy

A **notification strategy** is the part of a Salesforce solution design that decides how people learn that something needs their attention. It answers four questions for each business event: does it deserve a notification at all, who should receive it, which channel should carry it, and what happens when that channel hits a limit. Salesforce offers several channels that can all be driven from Flow,[^s1][^s2][^s5] so without a deliberate plan, teams tend to stack email on top of bell alerts on top of Slack posts until users stop reading any of them.

## The channels

Salesforce automation can reach users through several distinct channels, each with different strengths:

- **Email alerts.** In flows, Trailhead recommends the Email Alert workflow action as the most capable way to send email, and notes that workflow actions are not being deprecated.[^s2]
- **Custom notifications.** Defined in Notification Builder and sent from Flow, Process Builder or the invocable action API, they appear in the notification bell and can be delivered to desktop, mobile, or both.[^s1]
- **Chatter posts.** The Post to Chatter action messages users inside Salesforce when email is not the right fit.[^s2]
- **Slack messages.** Flow actions can send, edit and pin Slack messages and create, archive or invite users to channels.[^s5]

Custom notifications suit work that happens inside Salesforce. A Salesforce Admins case study used them after support agents stopped receiving case email, noting that they keep agents in the app, reduce switching between Salesforce and Outlook, open a target record when clicked, and can go to a user, a collection of users, a public group, a queue or an account or opportunity team.[^s3] Notification Builder also keeps sent notifications so they can be retrieved for in-app display, unlike legacy Apex push notifications, which keep no payload.[^s1]

## Limits and gotchas

Each channel carries its own constraints, and the strategy should name them up front:

- **Email volume.** Email sent from flows counts toward the daily workflow email limit, and toward the single email limit only when sent to an external address.[^s4]
- **Exceeded limits.** When the org hits an email limit, Salesforce emails a notice and writes a debug log entry instead of sending the email.[^s4]
- **Individual email.** Individual emails are capped at 5,000 external addresses per day, and Developer Edition and trial orgs have stricter limits.[^s4]
- **Slack connection.** Slack flow actions work only if the Slack connection is enabled in Setup and the running user is connected to Slack.[^s5]
- **Slack message length.** For best results Salesforce advises keeping a Slack message to 4,000 characters or fewer; Slack shows rich text as plain text.[^s5]

Teams that send Salesforce records or record alerts to Slack can use the free Salesforce for Slack app, with either a user-driven Send to Slack action on a record page or a flow that posts automatically when an event fires; Salesforce suggests installing it in a sandbox first.[^s6]

## Designing the strategy

A practical approach is to build a notification matrix during discovery. List each event, its audience, urgency and required action, then assign one primary channel per event. Reserve email for people outside Salesforce or for records that need an audit trail, use custom notifications for in-app work queues and mobile users, and use Slack where the team already collaborates. Because email alerts, custom notifications, Chatter posts and Slack actions can all be called from Flow, the channel choice can be centralized in reusable subflows rather than scattered across automation.[^s1][^s2][^s5] Volumes should be estimated against the email limits before go-live.[^s4]

## Connections

The strategy sits under `kt:solution-design-tradeoffs`, since picking a channel trades reach and immediacy against limits and user attention.[^s3][^s4] It chooses among `kt:custom-notifications`, `kt:email-alerts`, `kt:post-to-chatter-action` and `kt:slack-actions-in-flow`, all of which can be sent from `kt:flow-builder`, so the design depends on Flow.[^s1][^s2][^s5] Custom notifications reach phones through the `kt:salesforce-mobile-app` and are bounded by `kt:push-notification-limits`, while email channels are governed by `kt:email-limits`.[^s1][^s4] Keeping alerts in the app to cut context switching links the topic to `kt:change-management-and-adoption`, and the design is owned by the `kt:salesforce-architect`.[^s3]

## Sources

[^s1]: Salesforce Developers, "Mobile Notifications Overview", Salesforce Mobile Notifications Implementation Guide. https://developer.salesforce.com/docs/platform/mobile-push-notifications/guide/pns-overview.html (accessed 2026-12-30)
[^s2]: Trailhead, "Communicate Using the Action Element", Data and Actions in Flows. https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/communicate-with-users-flow (accessed 2026-12-30)
[^s3]: Salesforce Admins, "Automate This! — Migrate Processes to Flow and Use Custom Notifications" (2022). https://admin.salesforce.com/blog/2022/automate-this-migrate-processes-to-flow-and-use-custom-notifications (accessed 2026-12-30)
[^s4]: Salesforce Help, "Overview of Salesforce Email Limit Types". https://help.salesforce.com/apex/HTViewSolution?id=000386730 (accessed 2026-12-30)
[^s5]: Salesforce Developers, "Slack Actions", Actions Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.242.0.api_action.meta/api_action/actions_obj_slack.htm (accessed 2026-12-30)
[^s6]: Salesforce Admins, "How Admins Can Connect Salesforce and Slack" (2021). https://admin.salesforce.com/blog/2021/how-admins-can-connect-salesforce-and-slack (accessed 2026-12-30)
