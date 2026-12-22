---
id: kt:partner-connect
type: Feature
title: Partner Connect
aliases: [Salesforce Partner Connect, PRM Partner Connect, Partner Connect (Beta)]
domain: integration
summary: >-
  A Partner Relationship Management add-on that lets trusted partner users export records they can see on a vendor's
  partner site into their own Salesforce org, keeps mapped fields in sync between the two copies over an OAuth
  client-credentials connection, and gives each side a read-only view of the other's progress; labeled beta in
  Salesforce's Winter '27 guidance and named as a successor to Salesforce to Salesforce.
created: 2026-12-22
release: "Winter '27"
status: beta
broader: [kt:partner-relationship-management, kt:data-integration]
related: [kt:salesforce-to-salesforce, kt:lead-object, kt:opportunity-object, kt:batch-data-synchronization, kt:data-cloud-one]
relations:
  - {predicate: dependsOn, object: kt:external-client-apps}
  - {predicate: dependsOn, object: kt:client-credentials-flow}
  - {predicate: alternativeTo, object: kt:experience-cloud}
  - {predicate: alternativeTo, object: kt:salesforce-connect-cross-org-adapter}
  - {predicate: alternativeTo, object: kt:mulesoft-for-flow-integration}
sources:
  - id: s1
    title: "Streamline Collaboration with Partner Connect (Collaborative Selling with Partner Connect)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/collaborative-selling-with-partner-connect/streamline-collaboration-with-partner-connect
    type: official-learning
    accessed: 2026-12-22
  - id: s2
    title: "Replace Salesforce to Salesforce Before Its Spring '27 Retirement"
    publisher: Salesforce
    url: https://salesforce.com/blog/salesforce-to-salesforce-replacement-architecture
    type: official-blog
    accessed: 2026-12-22
  - id: s3
    title: "Collaborative Selling with Partner Connect (module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/collaborative-selling-with-partner-connect
    type: official-learning
    accessed: 2026-12-22
  - id: s4
    title: "Salesforce Partner Relationship Management announces Partner Connect"
    publisher: Salesforce News
    url: https://www.salesforce.com/news/stories/prm-partner-connect-announcement/
    type: news
    accessed: 2026-12-22
  - id: s5
    title: "Winter '27 Release: Architect Highlights"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/winter-27-release-architect-highlights/
    type: official-blog
    accessed: 2026-12-22
---

# Partner Connect

**Partner Connect** is a feature of Salesforce Partner Relationship Management (PRM) for working on shared leads and opportunities across two companies that each run their own Salesforce org. A vendor lets trusted partner users export records from the vendor's partner site into the partner's org, and both sides then see how those records progress on the other side.[^s1] Salesforce's November 2026 guidance describes it as a Partner Cloud add-on, labels it beta, and lists it as one of the replacements for Salesforce to Salesforce (S2S).[^s2]

## Why it exists

Without a cross-org link, a vendor and a partner who co-sell keep the same deal in two orgs. That means typing data twice, status meetings, and spreadsheets that drift out of date.[^s1] Salesforce announced Partner Connect in July 2024 as a way to give real-time visibility into channel and co-sell deals, with field mapping and two-way updates surfaced as notifications in each CRM.[^s4] The announcement planned general availability in fall 2024, starting between Salesforce orgs, with other CRMs to follow.[^s4] Salesforce's Winter '27-era architecture guidance still labels the feature "Partner Connect (Beta)", so treat it as beta when planning production use.[^s2]

## How it works

- **Export from the partner site:** vendors grant partner users permission to export leads, opportunities, or both into the partner's own org.[^s1]
- **Synced copies:** partners export approved records, and changes to the synced fields then flow between the two copies.[^s2]
- **Read-only mirror:** exported records appear as connected external leads and connected external opportunities in a related list, and can be used in reports.[^s1]
- **Sharing is respected:** Partner Connect does not override existing sharing, and partners can export only records the vendor already lets them see.[^s1]
- **Field control:** admins in both companies can restrict which fields of each shared object the other company sees.[^s1]
- **Connection security:** the org-to-org link is authorized through external client apps using the OAuth 2.0 client credentials flow.[^s1]

## Limits and gotchas

- **Objects:** as of Winter '27 it covers accounts, contacts, leads, opportunities and cases only.[^s2]
- **Field types:** only some standard and custom field types sync; formula, multiselect and most lookup fields do not.[^s2]
- **Partner count:** a vendor can connect with up to 50 partner orgs, per the Trailhead unit.[^s1]
- **Licensing:** it needs Partner Cloud, which in turn needs Enterprise Edition or higher.[^s2]
- **Beta status:** if a beta feature is not acceptable in production, Salesforce points to MuleSoft replication instead.[^s2]

The Trailhead module that teaches the feature is aimed at business analysts and lists Sales Cloud and Experience Cloud as the related products.[^s3]

## When to use it

Salesforce recommends Partner Connect only when the partner must keep its own copy of the data.[^s2] If partners can work inside the vendor's org, an Experience Cloud partner site with private external access gives one authoritative record and nothing to sync.[^s2] If records should stay in the source org and be read on demand, the Salesforce Connect cross-org adapter fits, though it uses the source org's API limits and suits small, on-demand volumes.[^s2] For orgs that each edit a copy and want more control, MuleSoft for Flow or Anypoint replication are the heavier options.[^s2]

The timing matters: Salesforce states that S2S stops working with Spring '27, so partner exchanges built on S2S must move to Partner Connect or another pattern before each org's upgrade.[^s5] Salesforce advises finishing the production cutover several weeks before your instance's Spring '27 date and testing in sandboxes where S2S is not configured, to avoid duplicate records.[^s2]

## Connections

- **Broader:** Partner Connect is part of **Partner Relationship Management** and is a form of **data integration** between orgs.[^s1][^s2]
- **Salesforce to Salesforce** is the retiring feature it replaces for partner record exchange; it works on **lead** and **opportunity** records, and its synced copies make it a cousin of **batch data synchronization**.[^s1][^s2]
- **dependsOn** **external client apps** and the **client credentials flow**, which authorize the link between orgs.[^s1]
- **alternativeTo** **Experience Cloud** partner sites, the **Salesforce Connect cross-org adapter** and **MuleSoft for Flow**, which Salesforce compares with it for S2S replacement; **Data Cloud One** serves shared insight rather than editable records.[^s2]

## Sources

[^s1]: Trailhead, "Streamline Collaboration with Partner Connect". https://trailhead.salesforce.com/content/learn/modules/collaborative-selling-with-partner-connect/streamline-collaboration-with-partner-connect (accessed 2026-12-22)
[^s2]: Salesforce, "Replace Salesforce to Salesforce Before Its Spring '27 Retirement". https://salesforce.com/blog/salesforce-to-salesforce-replacement-architecture (accessed 2026-12-22)
[^s3]: Trailhead, "Collaborative Selling with Partner Connect". https://trailhead.salesforce.com/content/learn/modules/collaborative-selling-with-partner-connect (accessed 2026-12-22)
[^s4]: Salesforce News, "Partner Connect announcement". https://www.salesforce.com/news/stories/prm-partner-connect-announcement/ (accessed 2026-12-22)
[^s5]: Salesforce, "Winter '27 Release: Architect Highlights". https://www.salesforce.com/blog/winter-27-release-architect-highlights/ (accessed 2026-12-22)
