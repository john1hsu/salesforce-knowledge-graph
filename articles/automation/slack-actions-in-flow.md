---
id: kt:slack-actions-in-flow
type: Feature
title: Slack Actions in Flow
aliases: [Slack Flow Core Actions, Slack actions for Flow, Flow Slack actions, Slack Legacy Actions, Send Slack Message action]
domain: automation
summary: >-
  The Slack category of Flow Builder actions that let a flow create, archive and look up Slack channels, invite
  users, and send, edit or pin messages; Salesforce now offers current Slack Flow Core Actions alongside an older
  set it labels Slack Legacy Actions.
release: "Winter '27"
status: current
broader: [kt:process-automation, kt:slack-platform]
related: [kt:record-triggered-flow, kt:slack-workflow-builder, kt:custom-notifications, kt:agentforce-in-slack]
relations:
  - {predicate: consumedBy, object: kt:flow-builder}
  - {predicate: queriedWith, object: kt:invocable-actions-api}
  - {predicate: alternativeTo, object: kt:send-email-action}
sources:
  - id: s1
    title: "Provided Flow Core Actions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.flow_ref_elements_actions_list.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "Slack Legacy Actions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.slack_legacy_actions.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "Slack Actions (Actions Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.242.0.api_action.meta/api_action/actions_obj_slack.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "Automating Actions in Slack"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=slack.slack_apps_sales_automate_actions_in_slack.htm&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s5
    title: "Build No-Code Slack and Salesforce Automations With Flow"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2025/build-no-code-slack-and-salesforce-automations-with-flow
    type: official-blog
    accessed: 2026-12-06
  - id: s6
    title: "Introducing Flow in Slack"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2022/introducing-flow-in-slack
    type: official-blog
    accessed: 2026-12-06
created: 2026-12-06
---

# Slack Actions in Flow

**Slack actions** are the standard Flow Builder actions that reach into a connected Slack workspace: a flow can
create or archive a channel, add people to it, post or pin a message, and look up channels or users, all without
code.[^s1][^s6] In Flow Builder an admin adds an Action element, picks the **Slack** category and searches for the
action by name.[^s2] Salesforce first described the feature in 2022 with three typical uses: open a channel and
invite stakeholders when an opportunity changes, post (and pin) a status message, and archive the channel once the
opportunity is closed.[^s6]

## Two generations of actions

Salesforce Help now lists two sets side by side. The current **Slack Flow Core Actions** include Add Users to a
Slack Channel, Archive Slack Channel, Create a Slack Channel, Create a Salesforce Channel in Slack, Look Up a
Salesforce Channel in Slack, Look Up a Slack User, Create a Slack Canvas, Share Slack Canvas, Pin Slack Message,
Send Message to a Slack Channel and Send Slack Direct Message to Salesforce App.[^s1] The older **Slack Legacy
Actions** are Archive Slack Channel, Check If Users Are Connected to Slack, Create Slack Channel, Edit Slack
Message, Get Information About Slack Conversation, Invite Users to Slack Channel, Pin or Unpin Slack Message, Send
Message to Launch Flow and Send Slack Message.[^s1][^s2]

Salesforce describes the legacy set as built on an outdated way of managing channels, members and messages, and
points builders to the Flow Core actions instead.[^s2] Older pages, such as the Sales Cloud for Slack help topic,
still list the legacy names without that label, so check which generation a tutorial uses before copying it.[^s4]
Notifications are a separate path: the core **Send Notification** action can deliver Slack-enabled custom
notification types.[^s1]

## How the legacy actions work

The Actions Developer Guide documents the legacy set, which became available in API version 54.0 (55.0 for the beta
Send Slack Message to Launch Flow).[^s3] Each action authenticates with a Slack app ID and a Slack workspace ID,
both required, plus an optional Salesforce user ID; if no user is given, the action runs as the Slack app rather
than as a person.[^s3] The workspace ID and conversation ID can be read from a Slack web URL: the workspace is the
second-to-last path segment and the conversation the last.[^s3] Some flows also need the Sales Cloud for Slack app
ID entered in Flow Builder.[^s4]

Key inputs and outputs from the reference:[^s3]

- **Create Slack Channel** takes a channel name and an optional private flag (default public) and returns the new channel ID.[^s3]
- **Invite Users to Slack Channel** takes a channel ID and a required collection of user IDs to add.[^s3]
- **Check If Users Are Connected to Slack** accepts at most 1,000 user IDs and returns connected and unconnected lists.[^s3]
- **Send Slack Message** and **Edit Slack Message** return a message timestamp, which Edit and Pin use to find the message later.[^s3]

## Limits and gotchas

- **Connection and membership.** An action works only once the Slack connection is enabled in Setup and the running user is connected to Slack; otherwise it fails.[^s3]
- **Channel access.** The running user or Slack app must belong to the channel; to edit or pin, the Slack app must be in the conversation.[^s3]
- **Check and Invite need prior logins.** The flow's user and every affected user must have logged in to a Salesforce Slack app at least once.[^s3]
- **Message size.** Salesforce advises at most 4,000 characters, and Slack truncates messages over 40,000; Slack markdown works but HTML does not.[^s3]
- **Not via REST.** Although listed under standard actions, REST methods are not currently supported for Slack actions.[^s3]
- **Asynchronous path only.** In a record-triggered flow, the Admins blog notes the Send a Slack Message action can only run on the asynchronous path.[^s5]
- **No built-in user mapping.** The same post found no declarative way to fetch a user's Slack ID and stored it on a custom User field.[^s5]

## When to use it

Use Slack actions when a Salesforce event should change something in Slack: deal rooms, escalation channels,
closed-won announcements or a pinned status message.[^s6][^s5] Keep IDs such as the target channel out of the flow
itself, in a custom label, custom setting or custom metadata type, so they can change without a new flow
version.[^s5] For the reverse direction, where Slack starts Salesforce work, Slack Workflow Builder's Run a Flow
step calls active autolaunched flows.[^s5] For a simple in-app or mobile alert, the Send Notification action may
be enough.[^s1]

## Connections

Slack actions are part of the **process automation** toolset and the Salesforce side of the **Slack platform**,
so both are `broader` nodes.[^s1][^s6] They are used by **Flow Builder** and exposed as standard actions in the
**Invocable Actions API** catalog.[^s3] They are an alternative to the **Send Email action** for team messages, and
most often run from the asynchronous path of a **record-triggered flow**.[^s5] **Custom notifications** offer the
lighter Slack-enabled alert path, **Slack Workflow Builder** covers automation that starts in Slack, and
**Agentforce in Slack** is a neighbouring way to put Salesforce work in front of Slack users.[^s1][^s5]

## Sources

[^s1]: Salesforce Help, "Provided Flow Core Actions". https://help.salesforce.com/s/articleView?language=en_US&id=sf.flow_ref_elements_actions_list.htm&amp=&type=5 (accessed 2026-12-06)
[^s2]: Salesforce Help, "Slack Legacy Actions". https://help.salesforce.com/s/articleView?id=platform.slack_legacy_actions.htm&language=en_US&type=5 (accessed 2026-12-06)
[^s3]: Salesforce Developers, "Slack Actions", Actions Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.242.0.api_action.meta/api_action/actions_obj_slack.htm (accessed 2026-12-06)
[^s4]: Salesforce Help, "Automating Actions in Slack". https://help.salesforce.com/s/articleView?language=en_US&id=slack.slack_apps_sales_automate_actions_in_slack.htm&type=5 (accessed 2026-12-06)
[^s5]: Salesforce Admins Blog, "Build No-Code Slack and Salesforce Automations With Flow" (2025). https://admin.salesforce.com/blog/2025/build-no-code-slack-and-salesforce-automations-with-flow (accessed 2026-12-06)
[^s6]: Salesforce Admins Blog, "Introducing Flow in Slack" (2022). https://admin.salesforce.com/blog/2022/introducing-flow-in-slack (accessed 2026-12-06)
