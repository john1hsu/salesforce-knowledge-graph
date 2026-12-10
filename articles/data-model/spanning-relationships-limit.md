---
id: kt:spanning-relationships-limit
type: Limit
title: Spanning Relationships Limit
aliases: [spanning relationships per object, unique relationships per object, cross-object reference limit, maximum number of 15 object references, formula object references limit]
domain: data-model
summary: >-
  The per-object cap on unique cross-object relationships that declarative logic such as formula fields, validation
  rules, workflow, approval processes and lookup filters may reference: 15 by default, raisable through Salesforce
  Support to a hard maximum of 20, with any increase applying org-wide.
release: "Winter '27"
status: current
broader: [kt:object-limits-and-allocations, kt:governor-limits]
related: [kt:formula-fields, kt:validation-rules, kt:lookup-filters, kt:object-relationships, kt:workflow-rules, kt:approval-processes]
relations:
  - {predicate: contrastsWith, object: kt:soql}
  - {predicate: alternativeTo, object: kt:apex-triggers}
  - {predicate: dependsOn, object: kt:junction-object}
sources:
  - id: s1
    title: "Error 'You have reached the maximum number of 15 object references' in Salesforce Formula Fields"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000006372
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "Salesforce Formula Error: Maximum Spanning Relationships Exceeded"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000382367&type=1&language=en_US
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "Salesforce Limits Quick Reference Guide (Winter '18)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/210/latest/en-us/sfdc/pdf/limits_limitations.pdf
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Understanding Relationship Query Limitations (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_relationships_query_limits.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "Tips for Reducing Formula Size (Spring '23)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_formula_size_tipsheet.pdf
    type: official-docs
    accessed: 2026-12-10
  - id: s6
    title: "Create Lookup Filters (Customize a Salesforce Object project)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-lookup-filters
    type: official-learning
    accessed: 2026-12-10
created: 2026-12-10
---

# Spanning Relationships Limit

A **spanning relationship** is a reference from logic on one object to fields on a related object, such as a formula on Contact that reads `Account.Owner.Name`. Salesforce caps how many distinct relationships the declarative logic on a single object may span: the default is 15 per object, and admins usually meet it as a save error stating that the object has reached the maximum of 15 object references.[^s1][^s2] Older limits documentation lists the same figure as "unique relationships per object" under formula limits.[^s3]

## What counts

The count is per unique relationship, not per field. Referencing ten fields through the same `Account__r` lookup uses one relationship, while two different lookups to the same object count as two.[^s1] A self-referencing lookup also counts as a separate relationship.[^s1]

Formula fields are only one contributor. The help article lists all of these as drawing on the same per-object pool:[^s1]

- Formula fields, validation rules and lookup filters defined on the object.[^s1]
- Workflow rules with their field updates, and approval processes.[^s1]
- Assignment, escalation and auto-response rules.[^s1]

Lookup filters can include criteria on records directly related to the target object, so a required filter that checks a related field is itself a spanning reference.[^s6][^s1]

## Gotchas

- **Inactive automation still counts.** Validation rules count only while active, but workflow rules and field updates count whether active or not, so deactivating a workflow rule frees nothing; only deleting it does.[^s1]
- **References are transitive.** If a formula on object A references a formula field on object B, the relationships that B's formula spans are added to A's count, which makes the error appear on an object whose own formula looks simple.[^s1]
- **Deployments check more than the UI.** A metadata deployment validates dependent objects as well and reports errors against the field being deployed, while saving in Setup validates only the current object, so a change that saves in one org can fail to deploy into another.[^s1]
- **It is separate from formula size.** A formula can stay under the spanning count yet still fail on its own text or compiled-size limits; the formula size tip sheet treats the cross-object reference count as one more thing to watch when building large formulas.[^s5][^s3]

## Raising the limit

An administrator can open a case with Salesforce Support that includes the org ID, the business reason, and acceptance of the possible performance impact.[^s2] Support can raise the limit to 20 per object, which the article calls a hard maximum that cannot be increased further.[^s2] The increase applies to every object in the org, not just the one that hit the error.[^s2] Salesforce describes reaching 15 as a sign that the logic is too complex for the formula engine, and asks admins to exhaust alternatives first.[^s2]

## Reducing usage instead

Salesforce suggests showing related data another way, such as hover links, instead of a formula field; using a junction object when logic repeatedly references the same object type; moving references used only by validation rules or a single component into an Apex trigger; and flattening multi-level hierarchies.[^s2] Removing obsolete workflow rules is often the quickest win because they count even when inactive.[^s1]

## Connections

This cap is one of the per-object schema allocations under **object limits and allocations** and, like other platform caps, part of the wider **governor limits** model.[^s3][^s1] It constrains **formula fields**, **validation rules**, **lookup filters**, **workflow rules** and **approval processes**, all of which draw from the same pool, and it is driven by how **object relationships** are modelled.[^s1] Restructuring with a **junction object** is one of Salesforce's recommended ways to stay under it, and an **Apex trigger** is the code-based **alternative** for logic that would otherwise exceed it.[^s2] It **contrasts with** the separate limits on **SOQL** relationship queries, which allow up to 55 child-to-parent and 20 parent-to-child relationships in a single query and up to five levels in a child-to-parent path.[^s4]

## Sources

[^s1]: Salesforce Help, "Error 'You have reached the maximum number of 15 object references' in Salesforce Formula Fields". https://help.salesforce.com/HTViewSolution?id=000006372 (accessed 2026-12-10)
[^s2]: Salesforce Help, "Salesforce Formula Error: Maximum Spanning Relationships Exceeded". https://help.salesforce.com/s/articleView?id=000382367&type=1&language=en_US (accessed 2026-12-10)
[^s3]: Salesforce, "Salesforce Limits Quick Reference Guide" (Winter '18). https://resources.docs.salesforce.com/210/latest/en-us/sfdc/pdf/limits_limitations.pdf (accessed 2026-12-10)
[^s4]: Salesforce Developers, "Understanding Relationship Query Limitations". https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_relationships_query_limits.htm (accessed 2026-12-10)
[^s5]: Salesforce, "Tips for Reducing Formula Size" (Spring '23). https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_formula_size_tipsheet.pdf (accessed 2026-12-10)
[^s6]: Trailhead, "Create Lookup Filters". https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-lookup-filters (accessed 2026-12-10)
