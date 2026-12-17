---
id: kt:post-to-chatter-action
type: Feature
title: Post to Chatter Action (Flow)
aliases: [Post to Chatter action, chatterPost, Post to Chatter core action, flow Chatter post]
domain: automation
summary: >-
  The standard Flow action (API name chatterPost) that publishes a plain-text message, with optional mentions and
  topics, to the Chatter feed of a record, a user or a group, and returns the ID of the new feed item.
release: "Winter '27"
status: current
broader: [kt:process-automation]
related: [kt:record-triggered-flow, kt:custom-notifications, kt:experience-cloud, kt:chatter]
relations:
  - {predicate: consumedBy, object: kt:flow-builder}
  - {predicate: queriedWith, object: kt:invocable-actions-api}
  - {predicate: dependsOn, object: kt:flow-text-templates}
  - {predicate: alternativeTo, object: kt:send-email-action}
  - {predicate: alternativeTo, object: kt:slack-actions-in-flow}
sources:
  - id: s1
    title: "Post to Chatter Actions (Actions Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-action/guide/actions-obj-post-to-chatter.html
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Data and Actions in Flows: Communicate Using the Action Element"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/communicate-with-users-flow
    type: official-learning
    accessed: 2026-12-17
  - id: s3
    title: "Chatter Is Turned Off by Default in New Orgs Beginning in Summer '26 (Salesforce Help)"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?id=experience.collab_chatter_default_off.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "FeedItem (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_feeditem.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "Different Ways to Post to Chatter Using Flow"
    publisher: Salesforce Time
    url: https://salesforcetime.com/2023/07/20/different-ways-to-post-to-chatter-using-flow/
    type: community
    accessed: 2026-12-17
  - id: s6
    title: "@Mention a Related User In a Post to Chatter Action"
    publisher: Automation Champion
    url: https://automationchampion.com/2022/04/04/mention-a-related-user-in-a-post-to-chatter-action-3/
    type: community
    accessed: 2026-12-17
created: 2026-12-17
---

# Post to Chatter Action (Flow)

The **Post to Chatter** action is the standard action a flow uses to write a message to a Chatter feed while it
runs. The feed can belong to a record, a user or a Chatter group.[^s1] In the REST API the same action is called
`chatterPost`, sits at `/services/data/vXX.X/actions/standard/chatterPost`, and has been available since API
version 32.0.[^s1] It accepts text posts only, but the text can mention people and groups and add topics.[^s1]

Check one thing before designing with it: since Summer '26, Chatter is off by default in new orgs.[^s3]

## How it works

In Flow Builder you add an Action element, search for **Post to Chatter**, and fill in its inputs.[^s2] The Actions
Developer Guide defines five:[^s1]

- **Message** (`text`, required): the body of the post, up to 10,000 characters.[^s1]
- **Target Name or ID** (`subjectNameOrId`, required): a user's ID or username, a group's ID or name, or a record's ID.[^s1]
- **Target Type** (`type`): `User` or `Group`, required only when the target is given as a username or a group name.[^s1]
- **Community ID** (`communityId`, API 35.0 and later): required when the user or group belongs to an Experience Cloud site.[^s1]
- **Visibility** (`visibility`, API 35.0 and later): `allUsers` or `internalUsers`, valid only when Digital Experiences is enabled.[^s1]

The single output, `feedItemId`, is the ID of the new feed item, which later elements can use.[^s1]

### Mentions and topics

Write a mention as `@[ID]`, using a user or group ID, and a topic as `#[topic name]`. When the post is saved, both
become links.[^s1] In a flow the ID normally comes from a merge field, so `@[{!$Record.OwnerId}]` mentions the owner of
the triggering record.[^s2]

### Typical pattern

Trailhead builds the message as a text template, switches it to **View as Plain Text**, and passes it to the action
from a record-triggered flow on Account.[^s2] A community walkthrough goes further: a flow on Opportunity checks that
the amount passes a threshold, uses Get Records to find the Chatter group by name, confirms that the group was found,
and then posts with mentions of both the opportunity owner and the account owner.[^s6] Looking up the group this way
supplies an ID, so no Target Type is needed.[^s1][^s6]

## Limits and gotchas

- **Chatter must be on.** Salesforce Help says the Chatter APIs are inaccessible while Chatter is off, and tells admins to enable it in Setup if they use features that rely on it. The page doesn't mention flows specifically, so test this action in any org created since Summer '26.[^s3]
- **Use plain text templates.** Text templates default to rich text, which puts unwanted HTML tags in the post.[^s2]
- **Type the target type by hand.** Flow Builder doesn't suggest `User` as an option, so you must enter it yourself.[^s2]
- **Mentions need IDs.** A username works as the target, but the mention syntax takes only a user or group ID.[^s1]
- **Mind external users.** In orgs with Experience Cloud sites, set visibility to `internalUsers` to hide a post from site users.[^s5]

## When to use it (and when not)

Use the action when the message belongs beside the record, or when a group should see it, and the people involved
already work in Chatter. Trailhead presents it as the option for sending a message inside Salesforce instead of by
email.[^s2]

For formatted posts, use a **Create Records** element on the Feed Item object instead. Set `IsRichText` to true and
put a limited set of HTML tags in the body.[^s4][^s5] The supported tags include `p`, `a`, `b`, `i`, `ul`, `ol` and
`li`, but not `br`.[^s4] The trade-off is that posts created this way can't include mentions, so one community author
recommends the standard action unless rich text is essential.[^s5]

In new orgs, consider Slack first. Salesforce channels, which are based on Slack, are on by default in new orgs in
several editions, while Chatter has become opt-in.[^s3]

## Connections

The action is **consumed by Flow Builder** and can be **called through the Invocable Actions API** as
`chatterPost`.[^s1][^s2] It **depends on flow text templates** for any message longer than a short string, and it most
often runs from a **record-triggered flow**.[^s2][^s6] The **Send Email action** and **Slack actions in Flow** are
the neighbouring options for other channels, as are **custom notifications** for in-app alerts. Its site and visibility inputs tie it to **Experience Cloud**, and the feature as a whole rests on
**Chatter** being enabled.[^s1][^s3]

## Sources
[^s1]: Salesforce Developers, "Post to Chatter Actions (Actions Developer Guide)". https://developer.salesforce.com/docs/platform/api-action/guide/actions-obj-post-to-chatter.html (accessed 2026-12-17)
[^s2]: Trailhead, "Data and Actions in Flows: Communicate Using the Action Element". https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/communicate-with-users-flow (accessed 2026-12-17)
[^s3]: Salesforce, "Chatter Is Turned Off by Default in New Orgs Beginning in Summer '26 (Salesforce Help)". https://help.salesforce.com/s/articleView?id=experience.collab_chatter_default_off.htm&language=en_US&type=5 (accessed 2026-12-17)
[^s4]: Salesforce Developers, "FeedItem (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_feeditem.htm (accessed 2026-12-17)
[^s5]: Salesforce Time (Yumi Ibrahimzade), "Different Ways to Post to Chatter Using Flow". https://salesforcetime.com/2023/07/20/different-ways-to-post-to-chatter-using-flow/ (accessed 2026-12-17)
[^s6]: Automation Champion (Rakesh Gupta), "@Mention a Related User In a Post to Chatter Action". https://automationchampion.com/2022/04/04/mention-a-related-user-in-a-post-to-chatter-action-3/ (accessed 2026-12-17)
