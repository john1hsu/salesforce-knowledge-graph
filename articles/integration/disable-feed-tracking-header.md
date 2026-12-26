---
id: kt:disable-feed-tracking-header
type: Feature
title: DisableFeedTrackingHeader
aliases: [DisableFeedTrackingHeader SOAP header, Disable Feed Tracking header, disableFeedTracking, setDisableFeedTrackingHeader]
domain: integration
summary: >-
  The SOAP API (and Tooling API) header whose single disableFeedTracking flag stops the changes made in one call
  from being recorded as feed-tracked updates in Chatter feeds. It defaults to false and is meant for bulk
  processing where hundreds of tracked-change feed items would be noise.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:mru-header, kt:allornone-header, kt:chatter, kt:field-history-tracking, kt:shared-integration-user, kt:large-data-volumes]
relations:
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: consumedBy, object: kt:tooling-api}
  - {predicate: dependsOn, object: kt:chatter}
sources:
  - id: s1
    title: "DisableFeedTrackingHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_disablefeedtracking.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "SOAP Headers (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/soap-headers.html
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "Enable Feed Tracking (Chatter Administration for Lightning Experience)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_feed_tracking
    type: official-learning
    accessed: 2026-12-26
  - id: s4
    title: "SOAP Headers for Tooling API (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/soap-headers
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "FeedTrackedChange (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object%5Freference.meta/object%5Freference/sforce_api_objects_feedtrackedchange.htm
    type: official-docs
    accessed: 2026-12-26
created: 2026-12-26
---

# DisableFeedTrackingHeader

`DisableFeedTrackingHeader` is a SOAP API header that tells Salesforce not to record the changes made in the current call as tracked changes in feeds.[^s1][^s2] It carries one Boolean field, `disableFeedTracking`: when it is `true`, the call's changes are not tracked in feeds; the default is `false`.[^s1] Salesforce positions it for jobs that process many records, where each tracked field change would otherwise post its own feed item.[^s1]

## What it suppresses

Feed tracking is a Chatter feature. An admin picks fields on an object in Setup under Feed Tracking, and a change to any tracked field adds a post to that record's feed.[^s3] Up to 20 fields can be tracked per object, and the feature is available on User, Group, custom and external objects plus standard objects such as Account, Case, Contact, Lead and Opportunity.[^s3] Feed tracking isn't on by default for every object, but enabling it turns on some default fields, for example Amount, Close Date and Stage on Opportunity.[^s3] Each tracked update is stored as a `FeedTrackedChange` record, a child of the record's feed object (such as `AccountFeed`) that represents one field change or a set of them; the object exists in API version 18.0 and later.[^s5]

The header switches off that posting for one API call. It does not change which fields an admin tracks, and the header is only available when Chatter is enabled in the org.[^s1]

## Calls and APIs

In SOAP API the header applies to `convertLead()`, `create()`, `delete()`, `merge()`, `process()`, `undelete()`, `update()` and `upsert()`.[^s1] The SOAP API guide lists it among its 19 headers, next to `AllOrNoneHeader`, `MruHeader` and `DuplicateRuleHeader`.[^s2] The Tooling API also accepts it: its SOAP interface offers a smaller set of eight headers modelled on the SOAP API ones, and `DisableFeedTrackingHeader` is one of them.[^s4] The guide's Java sample turns the header on with `setDisableFeedTrackingHeader(true)` before inserting 500 Accounts in one `create()` call, so the load does not produce 500 feed items.[^s1]

## When to use it

Set the header on bulk inserts, mass updates, data migrations and nightly sync jobs that touch feed-tracked fields. Without it, users following those records see a stream of system-generated posts, and the feed fills with tracked changes nobody reads.[^s1][^s3]

Leave it off when the change is a business event people should see in Chatter, such as an opportunity stage moving from an external quoting tool. Suppressing the post there hides information the feed was configured to surface.[^s3]

## Gotchas

- The flag is per call. Every SOAP request in a batch job must send it, or the unflagged calls post as usual.[^s1]
- It only stops the feed posts for that call. The Feed Tracking settings in Setup, and the fields they track, stay as the admin configured them.[^s1][^s3]
- Chatter bundles three or more tracked changes on the same parent within a window (1,440 minutes by default), and tracked updates older than 45 days with no likes or comments are deleted automatically, so small volumes may not need the header at all.[^s3]
- The SOAP API guide page does not state an introduction version for this header, so check the WSDL your client was generated from before relying on it.[^s1][^s2]

## Connections

The header sits under `kt:salesforce-apis` as one of the per-call request options, and it is **consumed by** `kt:soap-api` and `kt:tooling-api`, both of which list it among their SOAP headers.[^s2][^s4] It **depends on** `kt:chatter`, because it exists only when Chatter is enabled and acts on Chatter feed tracking.[^s1][^s3] It is **related** to the sibling headers `kt:mru-header` and `kt:allornone-header`; to `kt:field-history-tracking`, a different way of recording field changes; and to `kt:shared-integration-user` and `kt:large-data-volumes`, the callers and high-volume workloads it is aimed at.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "DisableFeedTrackingHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_disablefeedtracking.htm (accessed 2026-12-26)
[^s2]: Salesforce Developers, "SOAP Headers", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/soap-headers.html (accessed 2026-12-26)
[^s3]: Trailhead, "Enable Feed Tracking", Chatter Administration for Lightning Experience. https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_feed_tracking (accessed 2026-12-26)
[^s4]: Salesforce Developers, "SOAP Headers for Tooling API", Tooling API Developer Guide. https://developer.salesforce.com/docs/platform/api-tooling/references/soap-headers (accessed 2026-12-26)
[^s5]: Salesforce Developers, "FeedTrackedChange", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object%5Freference.meta/object%5Freference/sforce_api_objects_feedtrackedchange.htm (accessed 2026-12-26)
