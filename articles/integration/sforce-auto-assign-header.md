---
id: kt:sforce-auto-assign-header
type: Feature
title: Sforce-Auto-Assign Header
aliases: [Assignment Rule Header, AssignmentRuleHeader, AssignmentRuleHeader SOAP header, Sforce-Auto-Assign, auto-assign header]
domain: integration
summary: >-
  The request header (Sforce-Auto-Assign in REST API, AssignmentRuleHeader in SOAP API) that controls whether
  assignment rules run when an API call creates or updates Cases, Leads or Accounts. In REST it defaults to TRUE
  when omitted, so integrations that should not reassign owners must send Sforce-Auto-Assign: FALSE.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:assignment-rules]
related: [kt:sforce-call-options-header, kt:allornone-header, kt:case-object, kt:lead-object, kt:enterprise-territory-management]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "Assignment Rule Header (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/headers-autoassign.html
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "AssignmentRuleHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_assignmentruleheader.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "Assignment rules are firing unexpectedly (Salesforce Help knowledge article)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000390059&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Salesforce Case Assignment Rule Triggers Unexpectedly via REST API Even When Deactivated or Deleted (Salesforce Help knowledge article)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000395506&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-25
  - id: s5
    title: "DMLOptions Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-methods-system-database-dmloptions.html
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Sforce-Auto-Assign Header

The assignment rule header tells Salesforce whether to run assignment rules when an API call creates or updates records. In REST API it is the HTTP header `Sforce-Auto-Assign`; in SOAP API it is the `AssignmentRuleHeader` SOAP header.[^s1][^s2] It matters to architects because its REST default is "on": a REST request that leaves the header out runs the active assignment rules, which can silently change record owners.[^s1][^s3]

## REST: Sforce-Auto-Assign

The REST header takes one of three values. `TRUE` applies active assignment rules to created or updated Accounts, Cases or Leads; `FALSE` applies none; and a valid AssignmentRule ID applies that rule to created records. `TRUE` and `FALSE` are not case-sensitive.[^s1] When the header is absent, the default is `TRUE`.[^s1] The setting also covers indirect changes: if a REST update fires an Apex trigger that updates a Case, the header decides whether assignment rules run on that Case too.[^s1] A typical integration that owns its own routing sends `Sforce-Auto-Assign: FALSE`.[^s1][^s3]

## SOAP: AssignmentRuleHeader

The SOAP header applies to the `create()`, `update()`, `upsert()` and `merge()` calls.[^s2] It has two fields:

- **assignmentRuleId**: the ID of a specific rule to run for a Case or Lead, active or inactive; don't combine it with `useDefaultRule`, and it is ignored for Accounts.[^s2]
- **useDefaultRule**: when `true` for a Case or Lead, runs the default (active) rule; for an Account, `true` runs all territory assignment rules and `false` runs none.[^s2]

For a Case or Lead the header must be on the create or update call; for Accounts it must be on the update call for territory rules to apply.[^s2]

## Gotchas

Salesforce Help lists two common surprises. First, because the REST header defaults to `TRUE`, any REST create or update without it fires assignment rules; the fix is to send `Sforce-Auto-Assign: FALSE` on every request that should not reassign records.[^s3] Second, if rules fire but no rule entry matches a Case, the owner becomes the Default Case Owner set in Support Settings.[^s3]

A second Help article describes Case owners changing through REST even when no Case assignment rule is active or all have been deleted. It explains that a recursive update to the same Case in one transaction can reset the auto-assign value to true, so the Case moves to the Default Case Owner. It also says a header set to invoke rules carries across all DML in the same transaction and takes precedence over Apex `DMLOptions`.[^s4] The fix is the same: send the header as false on REST Case creates and updates.[^s4]

Some entry points ignore the header and always run rules, according to Salesforce Help: Cross-Org Connect external objects, Developer Console record updates, and Lightning for Outlook.[^s3]

## Apex equivalent

Apex code controls the same behavior with `Database.DMLOptions.assignmentRuleHeader`, which names the rule to use when creating a case or lead.[^s5] It supports Cases and Leads but not Accounts, and `useDefaultRule` affects only the default rule, not other rules on the object.[^s5] DMLOptions apply only to Apex DML, not to changes made in the user interface.[^s5]

## When to use it

Set the header explicitly on every integration that writes Cases, Leads or Accounts, rather than relying on the default. Send `TRUE` (or a rule ID) when the integration is a new intake channel, such as a partner portal creating leads, that should route like web-to-lead. Send `FALSE` when the source system already sets `OwnerId`, or when the call is a data sync or migration that must not change ownership.[^s1][^s3]

## Connections

The header sits under `kt:salesforce-apis` as a cross-API request option and under `kt:assignment-rules` because it is the switch that decides whether those rules run for API writes.[^s1][^s2] It is **consumed by** `kt:rest-api` as `Sforce-Auto-Assign` and by `kt:soap-api` as `AssignmentRuleHeader`.[^s1][^s2] It is **related** to the sibling headers `kt:sforce-call-options-header` and `kt:allornone-header`, to `kt:case-object` and `kt:lead-object`, the records whose owners it can change, and to `kt:enterprise-territory-management`, whose Account rules the SOAP `useDefaultRule` flag controls.[^s1][^s2][^s3]

## Sources

[^s1]: Salesforce Developers, "Assignment Rule Header", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/headers-autoassign.html (accessed 2026-12-25)
[^s2]: Salesforce Developers, "AssignmentRuleHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_assignmentruleheader.htm (accessed 2026-12-25)
[^s3]: Salesforce Help, "Assignment rules are firing unexpectedly". https://help.salesforce.com/s/articleView?id=000390059&language=en_US&type=1 (accessed 2026-12-25)
[^s4]: Salesforce Help, "Salesforce Case Assignment Rule Triggers Unexpectedly via REST API Even When Deactivated or Deleted". https://help.salesforce.com/s/articleView?id=000395506&language=en_US&type=1 (accessed 2026-12-25)
[^s5]: Salesforce Developers, "DMLOptions Class", Apex Reference Guide. https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-methods-system-database-dmloptions.html (accessed 2026-12-25)
