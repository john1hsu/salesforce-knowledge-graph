---
id: kt:external-lookup-and-indirect-lookup-relationships
type: Feature
title: External Lookup and Indirect Lookup Relationships
aliases: [external lookup relationship, indirect lookup relationship, external lookup field, indirect lookup field, external object lookup types]
domain: data-model
summary: >-
  The two relationship field types built for external objects: an external lookup links a child record to a parent
  external object by the parent's External ID, and an indirect lookup links an external child to a standard or custom
  parent by matching a unique external ID field on that parent instead of a Salesforce record ID.
release: "Winter '27"
status: current
broader: [kt:object-relationships, kt:external-objects]
related: [kt:lookup-vs-master-detail, kt:external-id-fields, kt:salesforce-connect, kt:page-layouts]
relations:
  - {predicate: dependsOn, object: kt:external-id-fields}
  - {predicate: requiresLicense, object: kt:salesforce-connect}
  - {predicate: configuredVia, object: kt:apex-connector-framework}
  - {predicate: contrastsWith, object: kt:lookup-vs-master-detail}
sources:
  - id: s1
    title: "External Objects — Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_external_objects.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Quick Start: Salesforce Connect — Create an Indirect Lookup Relationship"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/quickstart-lightning-connect/quickstart-lightning-connect3
    type: official-learning
    accessed: 2026-11-30
  - id: s3
    title: "Quick Start: Salesforce Connect — Create an External Lookup Relationship"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/quickstart-lightning-connect/quickstart-lightning-connect4
    type: official-learning
    accessed: 2026-11-30
  - id: s4
    title: "External IDs for Salesforce Connect External Objects — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_connector_external_id.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Salesforce Platform App Builder Certification Handbook — External lookups"
    publisher: Packt via O'Reilly
    url: https://www.oreilly.com/library/view/salesforce-platform-app/9781785283697/ch02s04.html
    type: textbook
    accessed: 2026-11-30
created: 2026-11-30
---

# External Lookup and Indirect Lookup Relationships

A normal lookup or master-detail field stores the 18-character Salesforce record ID of its parent. Rows that live in an
ERP, an order system or another org usually have no such ID, so Salesforce adds two relationship field types for
external objects (`__x`): the **external lookup** and the **indirect lookup**.[^s1] Both join records on a key the
external data already carries, so a related list can appear on the parent's page even though the child rows are never
copied into the org.[^s2][^s3]

## The two types side by side

The difference is what kind of object sits on the parent side and which parent field supplies the matching key.

- **External lookup**: the parent is an external object, and the key is the parent's External ID standard field.[^s3][^s4]
- **Indirect lookup**: an external child points to a standard or custom parent through a unique external ID field.[^s2][^s5]

Every external object has an External ID standard field whose values uniquely identify its records. When that object is
the parent in an external lookup, those values are what child records point to, and the child's external lookup field
stores and displays the parent's External ID rather than a Salesforce ID.[^s4] An indirect lookup instead relies on a
custom field on the internal parent (for example Account) marked as a unique external ID, and matches the external
child's column against it. The standard use is showing back-office records, such as sales orders held in SAP, as a
related list on the Account they belong to.[^s5]

## How you create one

Both types are made by converting an existing field on the child external object rather than by adding a new object.
In the Salesforce Connect quick start you open the external object in Setup, edit the column that holds the key, choose
**Change Field Type**, and pick either the indirect or the external lookup type.[^s2][^s3] For an indirect lookup you
then name the parent object and a **Target Field** on it: the project links an external Order to Account by matching
Order's `customerID` to a custom `Customer_ID__c` field on Account. Saving adds an Orders related list to the Account
page layout.[^s2] For an external lookup the project links an OrderDetail external object to the Order external object
on the order ID both share, and saving adds an OrderDetails related list to the Order layout.[^s3]

## How the keys are populated

With a custom adapter built on the Apex Connector Framework, the adapter must declare a column named `ExternalId` and fill it, and Salesforce maps that
column to the external object's External ID field.[^s4] Salesforce stores each External ID it retrieves, except for
objects tied to a high-data-volume data source, so Salesforce advises against putting sensitive values in External IDs
or name fields.[^s4]

## When to use which

Choose a standard lookup when both records live in Salesforce and the child can hold the parent's record ID. Choose an
indirect lookup when the child is external but the parent is internal and you can store the external system's key on
the parent in a unique external ID field. Choose an external lookup when parent and child are both external objects,
such as order headers and order lines exposed from the same back-office database.[^s1][^s2][^s3][^s5] In each case the
related list only works if the key values match exactly between the two systems, so the integration's key design
decides which type is possible.[^s4][^s5]

## Connections

These field types are a specialisation of **object relationships** and exist only for **external objects**, which in
turn are delivered by **Salesforce Connect** adapters (cross-org, OData 2.0 and 4.0, or a custom Apex Connector
Framework adapter).[^s1] The indirect lookup depends on **external ID fields** on the parent, and both types contrast
with the ID-based **lookup and master-detail** relationships used between internal objects.[^s1][^s5] Their visible
result is a related list added to the parent's **page layout**.[^s2][^s3] A custom adapter controls the key values
through the **Apex Connector Framework**.[^s4]

## Sources

[^s1]: Salesforce Developers, "External Objects — Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_external_objects.htm (accessed 2026-11-30)
[^s2]: Trailhead, "Quick Start: Salesforce Connect — Create an Indirect Lookup Relationship". https://trailhead.salesforce.com/content/learn/projects/quickstart-lightning-connect/quickstart-lightning-connect3 (accessed 2026-11-30)
[^s3]: Trailhead, "Quick Start: Salesforce Connect — Create an External Lookup Relationship". https://trailhead.salesforce.com/content/learn/projects/quickstart-lightning-connect/quickstart-lightning-connect4 (accessed 2026-11-30)
[^s4]: Salesforce Developers, "External IDs for Salesforce Connect External Objects — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_connector_external_id.htm (accessed 2026-11-30)
[^s5]: Packt via O'Reilly, "Salesforce Platform App Builder Certification Handbook — External lookups". https://www.oreilly.com/library/view/salesforce-platform-app/9781785283697/ch02s04.html (accessed 2026-11-30)
