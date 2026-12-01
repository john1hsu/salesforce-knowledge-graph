---
id: kt:smartstore
type: Feature
title: SmartStore
aliases: [Mobile SDK SmartStore, SmartStore offline database, SmartStore soups]
domain: development
summary: >-
  The encrypted on-device database of the Salesforce Mobile SDK, built on SQLite, that stores JSON records in
  indexed "soups" inside user or global stores and lets custom mobile apps query them offline with query specs
  or Smart SQL.
release: "Winter '27"
status: current
broader: [kt:mobile-sdk]
related: [kt:mobile-sync, kt:salesforce-mobile-app, kt:briefcase-builder, kt:oauth-2-0, kt:mobile-app-security-policies]
relations:
  - {predicate: partOf, object: kt:mobile-sdk}
  - {predicate: consumedBy, object: kt:mobile-sync}
  - {predicate: dependsOn, object: kt:oauth-2-0}
sources:
  - id: s1
    title: "SmartStore Soups"
    publisher: Salesforce Developers (Mobile SDK Development Guide)
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/offline-smartstore-soups.html
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "SmartStore Stores"
    publisher: Salesforce Developers (Mobile SDK Development Guide)
    url: https://developer.salesforce.com/docs/atlas.en-us.mobile_sdk.meta/chatterapi/offline_store_types.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Using Global SmartStore"
    publisher: Salesforce Developers (Mobile SDK Development Guide)
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/offline-global-smartstore.html
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Retrieving Data from a Soup"
    publisher: Salesforce Developers (Mobile SDK Development Guide)
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/offline-query.html
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "Smart SQL Queries"
    publisher: Salesforce Developers (Mobile SDK Development Guide)
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/offline-smart-sql.html
    type: official-docs
    accessed: 2026-12-01
  - id: s6
    title: "Implement Secure Offline Storage with SmartStore"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/mobile_sdk_offline/mobilesdk_offline_smartstore
    type: official-learning
    accessed: 2026-12-01
created: 2026-12-01
---

# SmartStore

SmartStore is the offline storage layer of the Salesforce Mobile SDK. It keeps data in a SQLite database on the
device, called a **store**, and organises it into **soups**: a soup behaves like a table and each entry in it is a
JSON object that plays the role of a row.[^s1] Salesforce describes the soup data in the store as encrypted, related
and indexed, which is why SmartStore is the recommended place for Salesforce records that a custom iOS, Android,
hybrid or React Native app must keep while offline.[^s2][^s6]

## How it works

A soup is registered with a name and at least one index; registration fails on an invalid name, a missing index
specification or a database error.[^s6] Index types are `string`, `integer`, `floating`, `full_text` and `json1`.
Index paths are case-sensitive, may be compound such as `Owner.Name`, and an entry that lacks an indexed field is
simply not tracked in that index.[^s6] Soups have no predefined relationships with one another, but Smart SQL joins
can span them and native apps can write to several soups inside one transaction.[^s1]

Soups can be declared in JSON configuration files: a `soups` array whose entries list `soupName` and an `indexes`
array of `path` and `type` pairs. These files only register soups in the default user store or the default global
store; named stores must be set up through the SmartStore APIs, and if code and a config file register the same
soup, the config definition is ignored.[^s6] Records are written with upsert calls, for example
`upsertSoupEntries` in the hybrid and React Native bridges.[^s6]

## Stores: user, named and global

By default a store belongs to the authenticated user. Named stores are also user-specific and live only while that
user's session is valid; splitting data across several named stores can improve performance.[^s2] Soup data is
deliberately volatile: logging out deletes the user's soups, and a revoked or expired refresh token purges all
SmartStore data.[^s1]

Global stores are the exception. They are not tied to Salesforce authentication and survive logout, so the app
itself must delete their data, and Salesforce advises against putting user-specific data in them.[^s3] Android
exposes `getGlobal`, `hasGlobal` and `removeGlobal` on `SmartStoreSDKManager`; iOS offers
`SmartStore.sharedGlobal(withName:)` and `removeSharedGlobal(withName:)`; hybrid methods accept an `isGlobalStore`
flag or a `StoreConfig` object as an optional first argument.[^s3]

## Querying

Apps read soups with query specs built by factory methods for six query types: all, exact, range, like, match
(full-text) and Smart SQL. In the JavaScript API the defaults are ascending order and a page size of 10, and
`selectPaths` narrows results to specific fields.[^s4] The guide calls like queries the slowest method and points
to match queries for fast full-text searches over large data sets.[^s4]

Smart SQL accepts free-form SELECT statements, referring to soups as `{soupName}` and fields as
`{soupName:path}`, with special columns such as `_soup`, `_soupEntryId` and `_soupLastModifiedDate`. It supports
joins (including self-joins) and the aggregates COUNT, SUM and AVG with GROUP BY, but not MATCH.[^s5] Since Mobile
SDK 9.1 a field no longer needs an index path to appear in a SELECT or WHERE clause.[^s5]

## Limits and gotchas

- Smart SQL is read-only: it runs SELECT statements, and writes go through upsert and delete APIs.[^s6]
- External storage was deprecated in Mobile SDK 10.0 and removed, together with soup specs, in Mobile SDK 11.0.[^s5]
- Configuration files cannot register soups in named or external stores; use the SmartStore APIs for those.[^s6]
- User-store data disappears at logout or token revocation, so never treat SmartStore as the system of record.[^s1]
- Global stores outlive logout; the app must clean them up and should keep user data out of them.[^s3]
- Like queries are the slowest query type; prefer exact, range or full-text match queries on indexed paths.[^s4]

## When to use it (and when not)

Use SmartStore when a custom Mobile SDK app needs encrypted local persistence and offline queries over Salesforce
data, and pair it with Mobile Sync when that data must also flow back to the org.[^s1][^s6] For data that must be
shared across users or survive logout, a global store fits, but only for non-user data.[^s3] If users can work
in Salesforce's own mobile app instead of a custom build, its built-in offline features avoid owning a local
database at all.

## Connections

SmartStore is part of `kt:mobile-sdk` and is consumed by `kt:mobile-sync`, which reads and writes soups when it syncs
records with the org.[^s6] Its user stores depend on the `kt:oauth-2-0` session: token revocation wipes them.[^s1]
It is related to
`kt:salesforce-mobile-app` and `kt:briefcase-builder`, the packaged-app route to offline data, and to
`kt:mobile-app-security-policies`, which govern the devices that hold the encrypted store.

## Sources

[^s1]: Salesforce Developers, "SmartStore Soups", Mobile SDK Development Guide. https://developer.salesforce.com/docs/platform/mobile-sdk/guide/offline-smartstore-soups.html (accessed 2026-12-01)
[^s2]: Salesforce Developers, "SmartStore Stores", Mobile SDK Development Guide. https://developer.salesforce.com/docs/atlas.en-us.mobile_sdk.meta/chatterapi/offline_store_types.htm (accessed 2026-12-01)
[^s3]: Salesforce Developers, "Using Global SmartStore", Mobile SDK Development Guide. https://developer.salesforce.com/docs/platform/mobile-sdk/guide/offline-global-smartstore.html (accessed 2026-12-01)
[^s4]: Salesforce Developers, "Retrieving Data from a Soup", Mobile SDK Development Guide. https://developer.salesforce.com/docs/platform/mobile-sdk/guide/offline-query.html (accessed 2026-12-01)
[^s5]: Salesforce Developers, "Smart SQL Queries", Mobile SDK Development Guide. https://developer.salesforce.com/docs/platform/mobile-sdk/guide/offline-smart-sql.html (accessed 2026-12-01)
[^s6]: Trailhead, "Implement Secure Offline Storage with SmartStore", Mobile SDK Offline Management module. https://trailhead.salesforce.com/content/learn/modules/mobile_sdk_offline/mobilesdk_offline_smartstore (accessed 2026-12-01)
