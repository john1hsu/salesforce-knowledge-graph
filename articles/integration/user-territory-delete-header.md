---
id: kt:user-territory-delete-header
type: Feature
title: UserTerritoryDeleteHeader
aliases: [User Territory Delete Header, UserTerritoryDeleteHeader SOAP header, transferToUserId]
domain: integration
summary: >-
  The SOAP API header that names the user who receives a removed user's open opportunities when a UserTerritory
  record is deleted. Its one field, transferToUserId, applies only to delete(); without it, the opportunities go
  to the forecast manager of the parent territory, or stay with the removed user if there is none. It belongs to
  original Territory Management, not to Enterprise Territory Management (Sales Territories).
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:enterprise-territory-management, kt:owner-change-options-header, kt:sforce-auto-assign-header, kt:opportunity-object, kt:collaborative-forecasts]
relations:
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "UserTerritoryDeleteHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_userterritorydeleteheader.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s2
    title: "SOAP Headers (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/soap_headers.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "UserTerritory (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_userterritory.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s4
    title: "Tips & Hints for Working with Territories (cheat sheet)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/214/latest/en-us/sfdc/pdf/salesforce_territories_cheatsheet.pdf
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "Territory2 (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_territory2.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s6
    title: "UserTerritory2AssocLog (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_userterritory2assoclog.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s7
    title: "Salesforce Will Retire the Original Territory Management Module"
    publisher: Sikich
    url: https://www.sikich.com/insight/salesforce-will-retire-the-original-territory-management-module/
    type: partner
    accessed: 2026-12-27
created: 2026-12-27
---

# UserTerritoryDeleteHeader

`UserTerritoryDeleteHeader` is a SOAP API header that tells Salesforce who should take over open opportunities when their owner is removed from a territory.[^s1] It is one of the request headers listed in the SOAP API Developer Guide, alongside headers such as `AllOrNoneHeader`, `AssignmentRuleHeader`, `MruHeader` and `OwnerChangeOptions`.[^s2] It matters to integration architects who sync sales-territory membership from an HR or planning system, because a bulk removal of users from territories can silently move or strand pipeline.[^s1]

## How it works

The header has a single field, `transferToUserId`, of type ID. It holds the ID of the user who receives the open opportunities owned by the removed user in that territory.[^s1] The header applies only to the `delete()` call, which is how a client removes a `UserTerritory` record, the object that represents a user's assignment to a territory.[^s1][^s3]

The default matters as much as the header. If the call omits the header, or sends a null `transferToUserId`, the open opportunities go to the forecast manager of the territory above. If no such forecast manager exists, the removed user keeps them.[^s1] So a delete with no header is not a no-op for ownership: it can reassign pipeline to a manager the integration never named.[^s1]

## The UserTerritory object

`UserTerritory` supports `create()`, `delete()`, `describeSObjects()`, `getDeleted()`, `getUpdated()`, `query()` and `retrieve()`, and its key fields are `UserId`, `TerritoryId` and `IsActive`.[^s3] A user marked inactive in a territory still owns the open and closed opportunities linked to it, and only an actual delete, not deactivation, makes the record appear in `getDeleted()`.[^s3] Reading the object needs the View Setup and Configuration permission, and editing it needs Manage Territories.[^s3]

## Original vs. Enterprise Territory Management

The header and `UserTerritory` belong to the original Territory Management feature. Salesforce's territories cheat sheet describes that feature as tied to Customizable Forecasts and unsupported with Collaborative Forecasts, and notes that it and Enterprise Territory Management were not integrated.[^s4] Enterprise Territory Management, now called Sales Territories, uses a separate data model built on `Territory2`, which is available only when Sales Territories is enabled.[^s5] There, user assignments are tracked in their own objects; for example, `UserTerritory2AssocLog` (API 57.0 and later) logs when users are assigned to and unassigned from territories.[^s6]

A Salesforce partner reported in January 2021 that Salesforce planned to retire original Territory Management, after which its data would no longer be reachable through the UI or API, and advised migrating to Enterprise Territory Management and Collaborative Forecasts.[^s7] The header and the `UserTerritory` object still appear in the current (Winter '27) SOAP and object reference guides, so treat them as legacy surface area for orgs that still have the original feature.[^s2][^s3]

## Gotchas and when to use it

- Send `transferToUserId` on every `UserTerritory` delete from an integration, so pipeline goes to a deliberate owner instead of the parent territory's forecast manager.[^s1]
- Removing a user by setting `IsActive` to false does not move their opportunities; only the delete path triggers the transfer logic.[^s1][^s3]
- The header does nothing in Sales Territories (Territory2) orgs, whose assignment objects are separate; design new territory integrations against that model.[^s5][^s6]
- It is SOAP-only; the guide lists it among SOAP headers, with no REST equivalent named there.[^s2]

## Connections

The header sits under `kt:salesforce-apis` and is **consumed by** `kt:soap-api`, where it is declared in the request envelope.[^s2] It is **related** to `kt:enterprise-territory-management`, the Sales Territories model that replaces the original feature it serves; to `kt:owner-change-options-header` and `kt:sforce-auto-assign-header`, sibling headers that also govern ownership side effects of API calls; to `kt:opportunity-object`, whose open records it reassigns; and to `kt:collaborative-forecasts`, the forecasting feature original Territory Management could not use.[^s1][^s2][^s4][^s5]

## Sources

[^s1]: Salesforce Developers, "UserTerritoryDeleteHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_userterritorydeleteheader.htm (accessed 2026-12-27)
[^s2]: Salesforce Developers, "SOAP Headers", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/soap_headers.htm (accessed 2026-12-27)
[^s3]: Salesforce Developers, "UserTerritory", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_userterritory.htm (accessed 2026-12-27)
[^s4]: Salesforce, "Tips & Hints for Working with Territories" (cheat sheet, last updated June 20, 2018). https://resources.docs.salesforce.com/214/latest/en-us/sfdc/pdf/salesforce_territories_cheatsheet.pdf (accessed 2026-12-27)
[^s5]: Salesforce Developers, "Territory2", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_territory2.htm (accessed 2026-12-27)
[^s6]: Salesforce Developers, "UserTerritory2AssocLog", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_userterritory2assoclog.htm (accessed 2026-12-27)
[^s7]: Sikich, "Salesforce Will Retire the Original Territory Management Module" (January 8, 2021). https://www.sikich.com/insight/salesforce-will-retire-the-original-territory-management-module/ (accessed 2026-12-27)
