---
id: kt:chatter
type: Feature
title: Chatter
aliases: [Salesforce Chatter, Chatter feeds, Chatter groups, Chatter feed tracking, Chatter REST API]
domain: platform-architecture
summary: >-
  Salesforce's built-in enterprise collaboration layer: user profiles, record and group feeds, posts, comments,
  mentions, topics and feed tracking of field changes, all filtered by the org's record access; turned off by
  default in orgs created from Summer '26 onward.
release: "Winter '27"
status: current
broader: [kt:salesforce-platform]
related: [kt:salesforce-files, kt:experience-cloud, kt:field-history-tracking, kt:slack-platform, kt:post-to-chatter-action]
relations:
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
  - {predicate: consumedBy, object: kt:connect-api}
  - {predicate: consumedBy, object: kt:post-to-chatter-action}
sources:
  - id: s1
    title: "Salesforce Chatter"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=experience.collab_setting_up.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "General Chatter Allocations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.collab_chatter_allocations.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "Chatter Groups"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=experience.collab_group_about.htm&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Chatter Post Visibility"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=collab_post_visibility.htm&type=0
    type: official-docs
    accessed: 2026-12-25
  - id: s5
    title: "Customize Chatter Feed Tracking"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=experience.collab_feed_tracking.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s6
    title: "Connect REST API Developer Guide: What Is Connect REST API?"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/connect-rest-api/guide/intro_what_is_chatter_connect.html
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Chatter

**Chatter** is the collaboration layer built into the Salesforce Platform. It gives every user a profile, lets people
post, comment, mention colleagues and share files in feeds attached to records, groups and profiles, and pushes
updates about followed records into a personal feed.[^s1][^s3] It is available in Classic and Lightning Experience in
Essentials, Contact Manager, Group, Professional, Enterprise, Performance, Unlimited and Developer Editions.[^s3]

## Enablement: off by default in new orgs

Chatter used to be on in every org. Salesforce changed that: in orgs created in Summer '26 and later, Salesforce
channels are enabled by default and Chatter is disabled.[^s1] Existing orgs keep Chatter, and an admin with the
Customize Application permission can still turn it on in a new org from Chatter Settings.[^s1] Check this early in a
greenfield design, because other features lean on Chatter: Salesforce Help names Case Feed and Experience Cloud sites
among them, and some Connect REST API features and all Chatter REST API resources require it.[^s1][^s6]

## How it works

- **Feeds and following.** Users follow people, records and topics; updates land in their What I Follow feed.[^s5] The feed shows the 500 most recent posts, and a user can follow at most 500 people, topics and records combined.[^s2]
- **Feed tracking.** Admins enable feed tracking per object and choose up to 20 fields to track; changes then appear as feed updates for followers.[^s5] Supported objects include users, groups, topics, custom and external objects and many standard objects such as accounts, cases, contacts, leads and opportunities.[^s5]
- **Fields you can't track.** Auto-number, formula and roll-up summary fields, encrypted fields and read-only system fields can't be feed-tracked.[^s5]
- **Groups.** Public groups are open to everyone to view, post and join; private groups show content only to members, who join by request; unlisted groups are invisible to non-members except users with Manage Unlisted Groups.[^s3] Private and unlisted groups can include customers, which the UI flags in the group header.[^s3]
- **Archiving.** An archived group accepts no new posts but keeps its existing ones.[^s3][^s4]

## Security: visibility follows record access

Chatter works within the org's security and permission settings rather than beside them.[^s4] A post on a record is
visible to everyone with access to that record, a tracked change shows only to people who can see the record, and a
file attached to a record post is shared with everyone who has sharing rights to the record.[^s4] So the sharing
model, not Chatter, decides who reads record conversations; a user who loses record access also loses its feed.
Profile posts are visible to everyone except customers, and posts in an Experience Cloud site stay in that site.[^s4]
Private group content is hidden from non-members, but users with Modify All Data or View All Data can see group
content across the org.[^s3]

## Limits and gotchas

Salesforce publishes Chatter allocations and notes that they can change.[^s2] Verified values include:

- A user can join up to 300 groups, and an org can have up to 30,000 groups; archived groups still count toward the org total.[^s2][^s3]
- A post or comment can hold 10,000 characters (rich-text tags count) and 25 mentions; a post can carry 10 topics.[^s2]
- A file attachment can be up to 2 GB.[^s2]

Programmatic feed access uses Connect REST API or Connect in Apex (`ConnectApi`). Chatter REST API resources have a
per-user, per-application, per-hour rate limit, and exceeding it returns HTTP 503, so mobile or portal clients
should cache feed data and back off rather than poll.[^s6]

## When to use it

Use Chatter when collaboration must live next to the record and inherit its access, for example deal-room posts on
opportunities or swarming in case feeds.[^s1][^s4] For new orgs, weigh it against Salesforce channels, which
Salesforce now enables by default instead.[^s1] Feed tracking surfaces changes to followers; it is a
notification aid, not a record of every change for compliance.[^s5]

## Connections

Chatter is a feature of `kt:salesforce-platform`. Its post and file visibility `dependsOn` the
`kt:salesforce-sharing-model`, since record access decides who sees record feeds.[^s4] It is `consumedBy` the
`kt:connect-api` (Connect REST API and Connect in Apex) and by the flow `kt:post-to-chatter-action`.[^s6] Files shared
in posts are `kt:salesforce-files`; private and unlisted groups and site feeds tie it to `kt:experience-cloud`.[^s3][^s4]
Feed tracking overlaps with `kt:field-history-tracking`, which is the feature built to keep a change history, and
new orgs now default to Salesforce channels instead of Chatter, linking it to `kt:slack-platform`.[^s1][^s5]

## Sources

[^s1]: Salesforce Help, "Salesforce Chatter". https://help.salesforce.com/s/articleView?id=experience.collab_setting_up.htm&amp=&type=5 (accessed 2026-12-25)
[^s2]: Salesforce Help, "General Chatter Allocations". https://help.salesforce.com/s/articleView?id=sf.collab_chatter_allocations.htm&language=en_US&type=5 (accessed 2026-12-25)
[^s3]: Salesforce Help, "Chatter Groups". https://help.salesforce.com/s/articleView?language=en_US&id=experience.collab_group_about.htm&type=5 (accessed 2026-12-25)
[^s4]: Salesforce Help, "Chatter Post Visibility". https://help.salesforce.com/s/articleView?language=en_US&id=collab_post_visibility.htm&type=0 (accessed 2026-12-25)
[^s5]: Salesforce Help, "Customize Chatter Feed Tracking". https://help.salesforce.com/s/articleView?id=experience.collab_feed_tracking.htm&language=en_US&type=5 (accessed 2026-12-25)
[^s6]: Salesforce Developers, "What Is Connect REST API?". https://developer.salesforce.com/docs/platform/connect-rest-api/guide/intro_what_is_chatter_connect.html (accessed 2026-12-25)
