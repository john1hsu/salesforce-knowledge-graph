---
id: kt:mass-delete-records
type: Tool
title: Mass Delete Records
aliases: [Mass Delete Records tool, mass delete wizard]
domain: data-model
summary: >-
  The Setup tool that lets an administrator search one standard record type by criteria such as created date and
  delete the matching records in one pass, sending them to the Recycle Bin; the browser-based counterpart to Data
  Loader and Bulk API hard deletes for small cleanups such as undoing an import or removing sample data.
release: "Winter '27"
status: current
broader: [kt:data-management]
related: [kt:recycle-bin, kt:data-import-wizard, kt:merge-records, kt:data-quality, kt:mass-transfer-records]
relations:
  - {predicate: alternativeTo, object: kt:data-loader}
  - {predicate: alternativeTo, object: kt:bulk-api-2}
  - {predicate: dependsOn, object: kt:view-all-data-and-modify-all-data}
  - {predicate: contrastsWith, object: kt:custom-object-truncation}
sources:
  - id: s1
    title: "Delete preloaded sample data in new Salesforce organizations (Knowledge Article 000385299)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385299&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "Using Mass Delete to Undo Imports"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/204/latest/en-us/sfdc/pdf/salesforce_massdelete_undoimport.pdf
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "Perform Mass Deletes (Data Loader Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.dataLoader.meta/dataLoader/performing_mass_deletes.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "Data Loader Behavior with Bulk API Enabled (Data Loader Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.dataLoader.meta/dataLoader/loader_using_bulk_api.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s5
    title: "Perform Data Deletes and Extracts (Optimize Data Management with Bulk API module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/large-data-volumes/perform-data-deletes-and-extracts
    type: official-learning
    accessed: 2026-12-06
  - id: s6
    title: "Delete Data in Salesforce (Dataloader from MuleSoft guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/dataloader/guide/delete-data.html
    type: official-docs
    accessed: 2026-12-06
created: 2026-12-06
---
# Mass Delete Records

**Mass Delete Records** is a Setup page for deleting many records of one standard type at once without leaving the browser. An administrator opens Setup, types "Delete" in Quick Find, chooses Mass Delete Records, picks the record type, enters search criteria such as a created date, runs the search, ticks the records to remove and clicks Delete.[^s1] It is the native, no-install option for small cleanups, sitting alongside Data Loader and the Bulk API for larger jobs.[^s3][^s5]

## How it works

The tool is a filtered search followed by a delete. Salesforce's own guidance for clearing preloaded sample data uses exactly that pattern: copy the creation timestamp from a sample account or contact, set the criterion to Created Date equals that value, search, select and delete, then repeat for contacts, leads and the other types.[^s1] The older Salesforce guide on undoing an import describes the same flow, matching records by when they were created and by the alias of the user who ran the import.[^s2]

Records removed this way are soft-deleted. The import-undo guide states that every deleted record goes to the Recycle Bin, so an undelete can reverse a mistake.[^s2] Trailhead explains that soft-deleted data stays in the Recycle Bin for 15 days, or until the bin reaches its size limit, before being physically removed; emptying the bin through the UI, API or Apex removes it sooner.[^s5]

Only administrators and users with the Modify All Data permission can mass delete, according to the import-undo guide.[^s2]

## Limits and gotchas

- **Batch size.** The Salesforce import-undo guide (last updated 2016) caps each run at 250 records, so bigger cleanups take several passes.[^s2]
- **Supported types are limited.** That guide covers accounts, contacts, leads and solutions; a 2026 Help article adds that opportunities under an account cannot be removed with this tool.[^s1][^s2]
- **Order matters.** Delete child records such as cases before their parent accounts, and remember that deleting an account also deletes its contacts.[^s1][^s2]
- **Criteria can over-match.** A created-time and user-alias search can also catch records the same user entered by hand in that window, and the times are approximate, so review the list.[^s2]
- **Undo is not perfect.** Mass deleting imported records does not remove notes the import added to existing records, and updated existing records are left as they are.[^s2]

## When to use it (and when not)

Use Mass Delete Records for a quick, supervised cleanup of a few hundred standard records, such as reversing a bad Data Import Wizard load or clearing trial sample data.[^s1][^s2] For objects it doesn't handle, Salesforce points to Data Loader or Dataloader.io.[^s1]

For large or repeatable deletes, Data Loader is the usual tool. Its documented routine is to export a full backup, export the target IDs, run the delete or hard delete wizard mapping only the ID column, and check the success and error logs. It also requires Modify All Data, and how many records it can delete depends on which API it is set to use.[^s3] With the Bulk API enabled, Data Loader can perform a hard delete if the user has the permission and license.[^s4] Hard delete bypasses the Recycle Bin, is disabled by default until an administrator enables it, and is what Trailhead recommends for very large deletions such as a million records or more.[^s5] The cloud-based Dataloader from MuleSoft offers a Hard Delete Records option only with Bulk API, positions Bulk API for jobs of 10,000 or more records, and can schedule delete tasks hourly through monthly.[^s6]

For wiping test data in a sandbox custom object, truncation is another route: it erases the records, their Recycle Bin entries and related activities and attachments in one step, cannot be reversed, and is not available for standard objects.[^s5] In a trial org, Delete All Data removes everything permanently and cannot be undone.[^s1]

## Connections

Mass Delete Records is part of **data management**, its broader node, and it hands deleted rows to the **Recycle Bin**, which defines how long they can be recovered.[^s2][^s5] It is an **alternative to Data Loader** and to **Bulk API** deletes, which handle larger volumes and hard deletes.[^s3][^s4][^s5] It **depends on** the **Modify All Data** permission.[^s2] It is commonly used to undo a **Data Import Wizard** load and supports **data quality** cleanups alongside **merging records**.[^s1][^s2] It **contrasts with custom object truncation**, which is permanent and limited to custom objects.[^s5]

## Sources

[^s1]: Salesforce Help, "Delete preloaded sample data in new Salesforce organizations (Knowledge Article 000385299)". https://help.salesforce.com/s/articleView?id=000385299&language=en_US&type=1 (accessed 2026-12-06)
[^s2]: Salesforce, "Using Mass Delete to Undo Imports". https://resources.docs.salesforce.com/204/latest/en-us/sfdc/pdf/salesforce_massdelete_undoimport.pdf (accessed 2026-12-06)
[^s3]: Salesforce Developers, "Perform Mass Deletes (Data Loader Guide)". https://developer.salesforce.com/docs/atlas.en-us.dataLoader.meta/dataLoader/performing_mass_deletes.htm (accessed 2026-12-06)
[^s4]: Salesforce Developers, "Data Loader Behavior with Bulk API Enabled (Data Loader Guide)". https://developer.salesforce.com/docs/atlas.en-us.dataLoader.meta/dataLoader/loader_using_bulk_api.htm (accessed 2026-12-06)
[^s5]: Trailhead, "Perform Data Deletes and Extracts (Optimize Data Management with Bulk API module)". https://trailhead.salesforce.com/content/learn/modules/large-data-volumes/perform-data-deletes-and-extracts (accessed 2026-12-06)
[^s6]: Salesforce Developers, "Delete Data in Salesforce (Dataloader from MuleSoft guide)". https://developer.salesforce.com/docs/platform/dataloader/guide/delete-data.html (accessed 2026-12-06)
