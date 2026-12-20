---
id: kt:custom-object-truncation
type: Feature
title: Custom Object Truncation
aliases: [truncate custom objects, Enable Custom Object Truncate, custom object truncate, Truncate button]
domain: data-model
summary: >-
  A Setup feature that permanently removes every record of a custom object in one step while keeping the object
  definition and its metadata, also wiping those records from the Recycle Bin along with their history and related
  activities; it must first be enabled in User Interface settings and is blocked for objects other objects depend on.
release: "Winter '27"
status: current
broader: [kt:data-management, kt:custom-objects]
related: [kt:mass-delete-records, kt:recycle-bin, kt:field-history-tracking, kt:large-data-volumes, kt:sandbox-types]
relations:
  - {predicate: alternativeTo, object: kt:bulk-api-2}
  - {predicate: contrastsWith, object: kt:mass-delete-records}
  - {predicate: dependsOn, object: kt:lookup-vs-master-detail}
  - {predicate: dependsOn, object: kt:skinny-tables}
  - {predicate: governedBy, object: kt:object-limits-and-allocations}
sources:
  - id: s1
    title: "Truncate Custom Objects"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.dev_object_trunc.htm&type=5
    type: official-docs
    accessed: 2026-12-20
  - id: s2
    title: "Considerations for Truncating Custom Objects"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=dev_object_trunc_overview.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-20
  - id: s3
    title: "User Interface Settings"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.customize_ui_settings.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-20
  - id: s4
    title: "Perform Data Deletes and Extracts (Optimize Data Management with Bulk API module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/large-data-volumes/perform-data-deletes-and-extracts
    type: official-learning
    accessed: 2026-12-20
created: 2026-12-20
---

# Custom Object Truncation

Custom object truncation empties a custom object: it permanently removes all of the object's records but leaves the object itself and its metadata in place, so the schema, page layouts and automation do not have to be rebuilt.[^s1] Salesforce Help pitches it as much faster than batch-deleting the records and possibly recreating the object, and it warns that the operation is irreversible.[^s1] It works only on custom objects; standard objects such as Account or Case cannot be truncated.[^s2][^s4]

## How it works

Truncation is off by default. An admin turns it on in Setup by searching Quick Find for "User Interface", opening the User Interface page and selecting **Enable Custom Object Truncate** in its Setup section, then saving.[^s4] The setting is one of the org-wide user interface settings, which need the Customize Application permission to change.[^s3] Truncating an object needs the same Customize Application permission.[^s1]

Once enabled, an admin opens the custom object's detail page from object management settings and clicks **Truncate**. A confirmation window shows a warning, and the admin must type the object's name into an empty field before the final Truncate button works, a deliberate speed bump for an action that cannot be undone.[^s1] Help lists the procedure as available in Salesforce Classic.[^s1]

What gets erased goes beyond the visible records. Truncation also removes the object's records from the Recycle Bin, erases the object's field history, and deletes the events, tasks, notes and attachments tied to each record.[^s2][^s4] A copy of the truncated object sits in the Deleted Objects list for 15 days, during which it still counts against org limits, and is then deleted for good; the object cannot be put back into its original state.[^s2][^s4]

## Limits and gotchas

Truncation is refused when other parts of the data model depend on the object or its physical storage. Salesforce lists these blockers:[^s2][^s4]

- The object is referenced by another object through a lookup field, or sits on the master side of a master-detail relationship.[^s2][^s4]
- The object is referenced in a reporting snapshot.[^s2][^s4]
- The object has a custom index or an external ID field, or it has activated skinny tables.[^s2][^s4]
- The org has already reached its limit on custom objects.[^s2][^s4]

In practice this means an object at the centre of a relationship web often cannot be truncated until the lookups pointing at it are removed, and an object tuned with a custom index, external ID or skinny table needs those removed first.[^s2] Because history, activities and attachments go too, export anything you might need for audit before truncating.[^s4]

## When to use it (and when not)

Trailhead suggests truncation when you need to delete the records in a sandbox org's custom object immediately, for example to reset test data between load runs.[^s4] It is the fastest way to clear a whole custom object when nothing else references it and nothing about its records needs to survive.[^s1]

It is the wrong tool when you need to keep some records, when the object is standard, or when the deletion must be scripted: for large, selective deletes Trailhead points to the Bulk API with the hard delete option, which bypasses the Recycle Bin and must be enabled by an administrator before use.[^s4] Ordinary (soft) deletes, such as those from Mass Delete Records, leave rows in the Recycle Bin for 15 days or until its size limit is reached, while truncation empties it for that object.[^s4]

## Connections

Truncation is part of **data management** and acts on **custom objects**, keeping their definitions while discarding data.[^s1] It **contrasts with mass delete records**, whose deletions stay recoverable in the **Recycle Bin**, and is an **alternative to the Bulk API** hard delete path for clearing data at scale.[^s4] It **depends on** the object's place in the relationship model (**lookup vs. master-detail**) and on physical tuning such as **skinny tables** and custom indexes, any of which can block it.[^s2] It is **governed by** the org's **object limits and allocations**, since an org at its custom object limit cannot truncate.[^s2] It also erases **field history tracking** data, and it is mostly used in **sandboxes** and **large data volume** clean-ups.[^s4]

## Sources

[^s1]: Salesforce Help, "Truncate Custom Objects". https://help.salesforce.com/s/articleView?language=en_US&id=sf.dev_object_trunc.htm&type=5 (accessed 2026-12-20)
[^s2]: Salesforce Help, "Considerations for Truncating Custom Objects". https://help.salesforce.com/s/articleView?id=dev_object_trunc_overview.htm&language=en_US&type=5 (accessed 2026-12-20)
[^s3]: Salesforce Help, "User Interface Settings". https://help.salesforce.com/s/articleView?id=sf.customize_ui_settings.htm&amp=&type=5 (accessed 2026-12-20)
[^s4]: Trailhead, "Perform Data Deletes and Extracts". https://trailhead.salesforce.com/content/learn/modules/large-data-volumes/perform-data-deletes-and-extracts (accessed 2026-12-20)
