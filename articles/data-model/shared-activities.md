---
id: kt:shared-activities
type: Feature
title: Shared Activities
aliases: [Relate Multiple Contacts to Tasks and Events, allowUsersToRelateMultipleContactsToTasksAndEvents, multiple contacts on activities]
domain: data-model
summary: >-
  The Activity Settings option that lets users relate one task or event to up to 50 contacts, storing the extra
  links as relation records; once on, only Salesforce Support can turn it off.
release: "Winter '27"
status: current
broader: [kt:activity-data-model]
related: [kt:contacts-to-multiple-accounts, kt:page-layouts, kt:sales-cloud]
relations:
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:polymorphic-relationships}
sources:
  - id: s1
    title: "Boost Sales Rep Productivity with Salesforce Activities: Help Your Reps Use Activities"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/sales_admin_maximize_productivity/units/sales_admin_maximize_productivity_unit_1
    type: official-learning
    accessed: 2026-12-11
  - id: s2
    title: "EventRelation (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_eventrelation.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "ActivitiesSettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_activitiessettings.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "Task (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_task.htm
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
---

# Shared Activities

**Shared Activities** is an org-wide switch in Activity Settings that lets sales reps attach a single task or event to
several contacts instead of just one. A meeting with a buying committee, for example, can be logged once and still show
up on every attendee's contact record, in the activity timeline, in related lists and in reports.[^s1] The setup label
is "Allow Users to Relate Multiple Contacts to Tasks and Events", and the Metadata API exposes the same choice as a
boolean on the ActivitiesSettings type.[^s1][^s3] This node covers the decision to turn the feature on and what it changes; the
underlying Task, Event and relation objects are described in the broader activity data model node.

## How it works

**Enabling.** An admin opens Setup, finds Activity Settings, selects the multiple-contacts checkbox and submits.[^s1]
Salesforce then converts the org in the background: Trailhead says it is usually quick, but to plan for up to 48 hours
before reps see the feature, and reps can keep working while it runs.[^s1] Admins should also confirm that the Name
related list is on the Task and Event detail page layouts, since that is where reps see every related contact.[^s1]

**What changes in the data.** With the feature on, a task or event can relate to up to 50 contacts or to a single lead,
plus one other record such as an account or opportunity.[^s1][^s2] Each activity still has one primary contact; if that
contact is deleted, the next contact on the activity's list is promoted to primary.[^s1] On the event side, the
EventRelation object gains two flags that only appear in Shared Activities orgs: IsParent marks a row as a Who or What
link rather than an invitee, and IsWhat then separates record links from person links.[^s2] Without the feature,
EventRelation rows represent invitees only, and an event can relate to just one contact or lead.[^s2] Related contacts
and invitees are counted separately, so adding contacts does not eat into an event's invitee capacity.[^s2]

**Metadata.** In source-driven projects the setting lives in the `Activities.settings` file under the settings
directory.[^s3] The ActivitiesSettings field for it was introduced in API version 28.0 and has been read-only in every
API version since v36.0, so a deployment cannot switch Shared Activities on or off; it is an Activity Settings action
in each org.[^s3] A separate setting, added in API version 42.0, automatically relates an event to up to 50 contacts or
one lead when users add attendees.[^s3]

## Limits and gotchas

- Turning the feature on is effectively one-way: only Salesforce Support can disable it once it is enabled.[^s1]
- Plan for the rollout window: availability can lag the checkbox by as much as 48 hours in the worst case.[^s1]
- The relation objects do not support triggers, workflow or validation rules, so automation must work on Task/Event.[^s2]
- Invitee limits still apply: 1,000 invitees for a non-recurring event and 100 for a recurring one.[^s2]
- Very old integrations break: API 23.0 and earlier cannot query, update or delete tasks with more than one contact.[^s4]
- Deleting the relation that represents an event's WhoId promotes another related person into that field.[^s2]

## When to use it (and when not)

Turn it on when reps routinely meet or call several people at the same customer and need each contact's history to be
complete, which is the scenario Trailhead frames it around.[^s1] Because the change cannot be undone by the admin, test it in
a sandbox first and check every integration, report and piece of automation that assumes one contact per
activity.[^s1][^s4] If a task really concerns a single person, the default one-contact model is simpler. It also
avoids relation rows that triggers and validation rules cannot see.[^s2]

## Connections

Shared Activities is a configuration of the **activity data model**: it decides whether the person side of Task and
Event can be multi-valued, while that node covers the objects themselves.[^s2] It relies on the **polymorphic
relationship** design of activity Who and What fields, where one relation ID can point at a contact, lead, account,
opportunity or custom object.[^s2] Conceptually it is the activity-side counterpart of **Contacts to Multiple
Accounts**: both relax a one-to-one link so a record can sit in several customers' histories at once. Admins capture the setting through the **Metadata API** ActivitiesSettings type and must expose the
Name related list on **page layouts**.[^s3][^s1] Multi-contact meetings are most common in **Sales Cloud** orgs,
where the feature is set up for sales teams.[^s1]

## Sources

[^s1]: Trailhead, "Boost Sales Rep Productivity with Salesforce Activities: Help Your Reps Use Activities". https://trailhead.salesforce.com/modules/sales_admin_maximize_productivity/units/sales_admin_maximize_productivity_unit_1 (accessed 2026-12-11)
[^s2]: Salesforce Developers, "EventRelation (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_eventrelation.htm (accessed 2026-12-11)
[^s3]: Salesforce Developers, "ActivitiesSettings (Metadata API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_activitiessettings.htm (accessed 2026-12-11)
[^s4]: Salesforce Developers, "Task (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_task.htm (accessed 2026-12-11)
