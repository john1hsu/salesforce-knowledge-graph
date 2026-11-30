---
id: kt:salesforce-cli-data-commands
type: Tool
title: Salesforce CLI Data Commands
aliases: [sf data commands, plugin-data, sf data import tree, sf data export tree, sf data import bulk, force:data:tree:import, scratch org data seeding]
domain: devops-and-alm
summary: >-
  The `sf data` command family of the Salesforce CLI, used to seed, export, load and fix records in scratch orgs, sandboxes
  and production: sObject Tree export/import for small related datasets, Bulk API 2.0 commands for large CSV loads, and
  single-record commands.
release: "Winter '27"
status: current
broader: [kt:salesforce-cli, kt:salesforce-dx]
related: [kt:scratch-orgs, kt:continuous-integration-for-salesforce, kt:test-data-factory]
relations:
  - {predicate: dependsOn, object: kt:composite-api}
  - {predicate: dependsOn, object: kt:bulk-api-2}
  - {predicate: alternativeTo, object: kt:data-loader}
sources:
  - id: s1
    title: "Work with Data (Salesforce DX Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-test-data.html
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Work With Small Datasets (Salesforce DX Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-data-tree.html
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Work With Large Datasets (Salesforce DX Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-data-bulk.html
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "data import tree (Salesforce CLI Command Reference)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_data_import_tree.html
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "data export tree (Salesforce CLI Command Reference)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_data_export_tree.html
    type: official-docs
    accessed: 2026-11-30
  - id: s6
    title: "data import bulk (Salesforce CLI Command Reference)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_data_import_bulk.html
    type: official-docs
    accessed: 2026-11-30
created: 2026-11-30
---
# Salesforce CLI Data Commands

The `sf data` commands are the part of the Salesforce CLI that works with records rather than metadata. In a source-driven Salesforce DX workflow, a fresh scratch org contains only the metadata you deploy, so these commands are how teams give it sample records, move test data between orgs, and script data loads in pipelines. Salesforce's DX guide groups them by job: tree commands for small datasets, bulk commands for large ones, record commands for one record at a time, query commands, and `data create file` for uploading files.[^s1]

## How it works

**Tree commands (small, related datasets).** `sf data export tree` runs a SOQL query against an org and writes the results as JSON in sObject Tree format, and `sf data import tree` loads those files into another org.[^s2] Salesforce recommends this route for fewer than 3,000 records.[^s1] Each exported record gets a `referenceId` (for example `AccountRef1`) in place of its record ID, so parent-child lookups survive the move into a new org with different IDs.[^s2] With `--plan`, export writes one JSON file per object plus a plan file listing the objects and their files in load order, and import replays that plan. Salesforce recommends a plan whenever two or more objects are involved.[^s2][^s5] A relationship query used with a plan can reach five levels of child objects, and unrelated objects can be exported together by repeating `--query`.[^s2] Plan files may list more than 200 records per file; the CLI splits them to fit the API's 200-record limit, and parent files must be listed before child files.[^s4]

**Bulk commands (large datasets).** `data import bulk`, `data upsert bulk`, `data update bulk`, `data delete bulk` and `data export bulk` run on Bulk API 2.0 and are meant for datasets up to millions of records, such as sandbox-to-sandbox copies or automated production loads.[^s1][^s3] Each has a `resume` partner: the bulk command submits the job and waits up to `--wait` minutes; if it times out, the job keeps running and the CLI prints the job ID and the resume command to check it later.[^s3][^s6] `data bulk results --job-id` summarises any completed bulk job, even one started by Data Loader, and writes success and failure CSV files.[^s3]

**Record commands.** `data create record`, `data get record`, `data update record` and `data delete record` take field values on the command line, with no CSV or JSON file. They work with standard, custom and Tooling API objects, which makes them handy for one-off setup steps in scripts.[^s1]

## Limits and gotchas

- `data export tree` returns at most 2,000 records per SOQL query, so larger extracts belong to the bulk commands.[^s5]
- Leave non-writable fields such as formulas out of tree export queries, or the later import fails on them.[^s2]
- Junction objects such as AccountContactRelation need separate queries, and the scratch org definition must enable `ContactsToMultipleAccounts`.[^s2]
- Bulk imports take CSV only, one object per file, with a header row that includes every required field.[^s3][^s6]
- Bulk export allows one object per query and rejects `GROUP BY`, `LIMIT` and aggregates such as `count()`, because Bulk API 2.0 does.[^s3]
- `--line-ending` defaults to CRLF on Windows and LF on macOS and Linux, so CSVs moved between machines may need the flag.[^s6]
- `data delete bulk --hard-delete` skips the Recycle Bin and requires the Bulk API Hard Delete permission, which is off by default.[^s3]
- `data update bulk` fails rows whose `Id` is missing. `data upsert bulk` needs `--external-id` and inserts rows that have no match.[^s3]
- `data create file` always creates a new ContentDocument, so uploading the same file name twice makes duplicates.[^s1]

## When to use it (and when not)

Use tree export/import to keep a small, related seed dataset in source control and load it into every new scratch org or CI run. The reference IDs keep relationships intact without hard-coded record IDs.[^s2] Switch to the bulk commands when volumes pass the tree guidance or the job is a scripted load into a sandbox or production.[^s1][^s3] Record setup inside Apex unit tests is a different job, handled in code by a test data factory rather than by loading org data. Admins who prefer a point-and-click tool can run the same Bulk API 2.0 jobs from Data Loader, and `data bulk results` can still report on them.[^s3]

## Connections

The commands sit **under** `kt:salesforce-cli`, which ships the data plugin, and `kt:salesforce-dx`, whose guide documents them as the way to work with data in DX projects.[^s1] The tree commands **depend on** the sObject Tree resource of `kt:composite-api`, whose 200-record request limit the CLI batches around.[^s4] The bulk commands **depend on** `kt:bulk-api-2`.[^s3][^s6] They are an **alternative to** `kt:data-loader`, and `data bulk results` can read Data Loader's bulk jobs.[^s3] They are **related** to `kt:scratch-orgs`, which start empty and need seeding; to `kt:continuous-integration-for-salesforce`, where a seed import is a common pipeline step; and to `kt:test-data-factory`, the in-Apex counterpart for test records.[^s1][^s2]

## Sources

[^s1]: Salesforce, "Work with Data (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-test-data.html (accessed 2026-11-30)
[^s2]: Salesforce, "Work With Small Datasets (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-data-tree.html (accessed 2026-11-30)
[^s3]: Salesforce, "Work With Large Datasets (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-data-bulk.html (accessed 2026-11-30)
[^s4]: Salesforce, "data import tree (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_data_import_tree.html (accessed 2026-11-30)
[^s5]: Salesforce, "data export tree (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_data_export_tree.html (accessed 2026-11-30)
[^s6]: Salesforce, "data import bulk (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_data_import_bulk.html (accessed 2026-11-30)
