---
id: kt:self-relationships
type: Pattern
title: Self-Relationships
aliases: [self-relationship, self relationship, self-lookup, self-referencing lookup, recursive lookup relationship]
domain: data-model
summary: >-
  A lookup relationship from an object to itself, so that one record points at another record of the same object
  (Parent Account on Account, Parent Campaign on Campaign, a custom Related Position on Position); it is the standard way
  to model hierarchies and peer links among records of one type outside the User object.
release: "Winter '27"
status: current
exam_checked: 2026-12-29
broader: [kt:object-relationships]
related: [kt:lookup-vs-master-detail, kt:lookup-filters, kt:junction-object, kt:account-hierarchy]
relations:
  - {predicate: contrastsWith, object: kt:hierarchical-relationships}
  - {predicate: queriedWith, object: kt:soql}
sources:
  - id: s1
    title: "Data Modeling: Create Object Relationships (unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data_modeling/object_relationships
    type: official-learning
    accessed: 2026-12-01
  - id: s2
    title: "Build a Data Model for a Recruiting App: Create Self Relationship with Position (Japanese edition)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/ja/content/learn/projects/build-a-data-model-for-a-recruiting-app/self-relationship-positions-object
    type: official-learning
    accessed: 2026-12-01
  - id: s3
    title: "Campaign Basics: Organize Marketing Campaigns (unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_2
    type: official-learning
    accessed: 2026-12-01
  - id: s4
    title: "Salesforce Field Reference Guide: Account (API v228 edition)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.228.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_Account.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "Understanding Relationship Query Limitations (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_relationships_query_limits.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s6
    title: "Relationships Among Standard Objects and Fields (Object Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/relationships_among_objects.htm
    type: official-docs
    accessed: 2026-12-01
created: 2026-12-01
---

# Self-Relationships

A **self-relationship** is a lookup relationship field whose target is the object it lives on, so that a record links
to another record of the same type.[^s2] Trailhead's recruiting-app project builds one on a custom Position object: a
Related Position lookup that points back to Position and adds a Related Positions related list to every position
record.[^s2] Salesforce uses the same idea in standard objects. Account carries a `ParentId` reference field, labelled
Parent Account ID, that points to another account,[^s4] and campaigns form hierarchies by filling in the Parent
Campaign field on the child campaign.[^s3]

## How it works

Building a self-relationship is an ordinary lookup definition: in Object Manager, open the object's Fields &
Relationships, create a Lookup Relationship, choose the same object in Related To, name the field and the related list,
and save.[^s2] Because it is a lookup, it inherits lookup behaviour: the link is one-to-many, it does not cascade
deletes, it does not affect record security, and it is not required unless you make it so.[^s6] That is the main
contrast with master-detail, where the detail is deleted with its master and takes its sharing and owner from the
master.[^s1][^s6]

The child record holds the pointer, so one parent can have many children and each child has at most one parent through
that field. Chaining the field gives a tree: Trailhead describes campaign hierarchies of up to five levels, notes that
three levels suit many companies, and explains that Campaign Results figures such as responses and converted leads roll
up to parent campaigns throughout the hierarchy.[^s3]

## Guarding the data

A raw self-lookup lets a user pick any record, including the record itself. The Trailhead project adds a required
lookup filter with two rows: the related position must share the current position's department, and its record ID
must differ from the current record's ID. A custom error message tells the user why a save was blocked.[^s2] The same
technique, a filter comparing the source record to the lookup target, is how you stop trivial self-loops and keep a
hierarchy inside a business boundary.[^s2]

## Querying hierarchies

In SOQL a self-relationship is traversed like any other relationship. Child-to-parent paths use dot notation, and a
single path can climb no more than five levels, so walking up a deep tree with repeated parent references hits that
ceiling.[^s5] A query may specify at most 55 child-to-parent relationships and at most 20 parent-to-child
relationships.[^s5] From API version 58.0, parent-to-child subqueries can nest up to five levels through REST, SOAP and
Apex, while API 57.0 and earlier allow only two; the deeper nesting is not supported in Bulk API or Bulk API 2.0.[^s5]
Because of these caps, a hierarchy deeper than one path allows, or of unknown depth, has to be walked in several queries rather than a single
statement.[^s5]

## When to use it (and when not)

Use a self-relationship when records of one object relate to each other: a parent company and its subsidiaries, a
program and its sub-campaigns, or positions that belong together.[^s2][^s3][^s4] For people in a management chain on the
User object, Salesforce provides a separate hierarchical relationship type that exists only on User.[^s1] When records of
the same object need many-to-many links, a single lookup is not enough; Salesforce models many-to-many with a junction
object that carries two master-detail fields.[^s6]

## Connections

- **Broader:** [Object Relationships](kt:object-relationships) — a self-relationship is a lookup whose target object is its own object.[^s1][^s2]
- **Related:** [Lookup vs. Master-Detail Relationships](kt:lookup-vs-master-detail) — self-relationships are lookups, so deletion and security stay independent.[^s6]
- **Related:** [Lookup Filters](kt:lookup-filters) — filters keep a self-lookup within a department and stop a record pointing at itself.[^s2]
- **Related:** [Junction Object](kt:junction-object) — the tool for many-to-many links, where one self-lookup only gives one-to-many.[^s6]
- **Related:** [Account Hierarchy](kt:account-hierarchy) — the best-known standard self-relationship, built on Account's ParentId field.[^s4]
- **contrastsWith** [Hierarchical Relationships](kt:hierarchical-relationships) — the User-only field type for management chains, versus a general self-lookup.[^s1]
- **queriedWith** [SOQL](kt:soql) — relationship queries traverse self-lookups, bounded by five-level path limits.[^s5]

## Sources
[^s1]: Trailhead, "Data Modeling: Create Object Relationships". https://trailhead.salesforce.com/content/learn/modules/data_modeling/object_relationships (accessed 2026-12-01)
[^s2]: Trailhead, "Build a Data Model for a Recruiting App: Create Self Relationship with Position" (Japanese edition). https://trailhead.salesforce.com/ja/content/learn/projects/build-a-data-model-for-a-recruiting-app/self-relationship-positions-object (accessed 2026-12-01)
[^s3]: Trailhead, "Campaign Basics: Organize Marketing Campaigns". https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_2 (accessed 2026-12-01)
[^s4]: Salesforce Developers, "Salesforce Field Reference Guide: Account" (API v228 edition). https://developer.salesforce.com/docs/atlas.en-us.228.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_Account.htm (accessed 2026-12-01)
[^s5]: Salesforce Developers, "Understanding Relationship Query Limitations". https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_relationships_query_limits.htm (accessed 2026-12-01)
[^s6]: Salesforce Developers, "Relationships Among Standard Objects and Fields". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/relationships_among_objects.htm (accessed 2026-12-01)
