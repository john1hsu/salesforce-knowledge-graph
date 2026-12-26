---
id: kt:metadata-api-deployment-limits
type: Limit
title: Metadata API Deployment Limits
aliases: [Metadata API limits, deploy and retrieve limits, "10,000-file deployment limit", 39 MB deployment zip limit, rootTypesWithDependencies limit, enqueued Apex deployment limit]
domain: devops-and-alm
summary: >-
  The caps on a single Metadata API deploy or retrieve (10,000 files, a 39 MB compressed and 600 MB uncompressed
  .zip, bounded by the 50 MB SOAP message size), the daily cap on dependency-aware retrieves, the matching change set
  file cap, and the queue-depth limit on deployments enqueued from Apex.
release: "Winter '27"
status: current
exam_checked: 2026-12-26
broader: [kt:metadata-api]
related: [kt:change-sets, kt:package-xml-manifest, kt:deployment-failures, kt:deployment-validation-and-quick-deploy, kt:apex-metadata-api]
relations:
  - {predicate: contrastsWith, object: kt:api-request-limits}
  - {predicate: dependsOn, object: kt:soap-api}
  - {predicate: coveredBy, object: kt:development-lifecycle-and-deployment-architect-certification}
sources:
  - id: s1
    title: "Deploying and Retrieving Metadata with the Zip File (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/file_based_zip_file.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "Salesforce Developer Limits and Allocations Quick Reference (PDF), Metadata Limits"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/264/latest/en-us/sfdc/pdf/salesforce_app_limits_cheatsheet.pdf
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "Limit on Enqueued Deployments from Apex (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/enqueued-apex-deployments.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "Master Metadata API Deployments with Best Practices"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/10/master-metadata-api-deployments-with-best-practices
    type: official-blog
    accessed: 2026-12-26
created: 2026-12-26
---

# Metadata API Deployment Limits

**Metadata API deployment limits** are the size and count caps that Salesforce places on each file-based `deploy()` or `retrieve()` call, plus a few related caps on dependency-aware retrieves, change sets and deployments started from Apex. Any tool that uses file-based deploy or retrieve, the Salesforce CLI included, sends components as a .zip that must fit inside these bounds.[^s1][^s4] Salesforce states that the limits can change without notice, so release engineers should treat the published figures as the current ceiling rather than a contract.[^s1][^s2]

## The limits

As published for Winter '27 (API version 68.0):[^s1][^s2]

- **Files per call:** a single deploy or retrieve can handle up to 10,000 files at once.[^s1][^s2]
- **Compressed size:** the deployed or retrieved .zip can be at most 39 MB.[^s1][^s2]
- **Uncompressed size:** the expanded contents are capped at 600 MB (629,145,600 bytes).[^s1][^s2]
- **Why 39 MB:** components are base-64 encoded after compression, and the encoded file can't exceed the 50 MB SOAP message limit.[^s1]
- **Managed package exception:** reviewed first-generation managed packages can hold up to 35,000 files; second-generation ones stay at 10,000.[^s1]
- **Change sets:** inbound and outbound change sets carry the same 10,000-file ceiling.[^s2]
- **Dependency retrieves:** up to 25 retrieves per day may use `rootTypesWithDependencies`, each covering dependencies for up to 100 components.[^s2]

## Deployments enqueued from Apex

Apex can start deployments with `Metadata.Operations.enqueueDeployment()`, and packages can trigger deploys the same way. These calls share an upper bound on how many can wait in the queue at once.[^s3] Salesforce does not publish a number: the blog explains that the exact figure depends on infrastructure, and the guide describes it as a queue-depth limit, so new requests succeed as long as the server keeps draining the queue.[^s3][^s4] When the queue is full, the call fails with a `System.AsyncException` saying the service received too many deployment requests from Apex.[^s3] The limit applies in every edition, but it does not apply to deploys from the Salesforce CLI, change sets or packaging.[^s3]

## Gotchas and design responses

The 10,000-file cap counts files, not components. A Lightning web component bundle or an object folder can contribute many files, so a release that looks modest in component terms can still hit the ceiling.[^s1]

Salesforce's guidance is to split large releases into smaller, logical deployment units grouped by dependency, and to keep each `package.xml` accurate so it names only what the release needs.[^s4] Because deploys are asynchronous, tools poll `checkDeployStatus()` for the outcome; validating first with `checkOnly` and then running a quick deploy shortens the production window.[^s4] The blog also advises avoiding peak hours and Salesforce upgrade windows for large deployments.[^s4]

These per-call caps are listed in the limits quick reference apart from the org's API request allocations, and a release plan should check both: a deploy can fit the file and size caps and still be one of many calls drawing on the org's request budget.[^s2]

## Connections

This limit sits **under** `kt:metadata-api`, the API whose file-based calls it constrains.[^s1] It **depends on** `kt:soap-api`, because the 50 MB SOAP message size is what sets the 39 MB compressed ceiling.[^s1] It is **related** to `kt:change-sets`, which share the 10,000-file cap, and to `kt:package-xml-manifest`, the manifest teams trim to keep each deploy small.[^s2][^s4] It is related to `kt:deployment-failures`, since an oversized package is one cause of a failed deploy, and to `kt:deployment-validation-and-quick-deploy`, the validate-then-deploy pattern the guidance recommends.[^s1][^s4] It is related to `kt:apex-metadata-api`, the `Metadata.Operations` route governed by the enqueue limit.[^s3] It **contrasts with** `kt:api-request-limits`, the org-wide request allocation that is often confused with these per-call caps.[^s2]

## Sources

[^s1]: Salesforce Developers, "Deploying and Retrieving Metadata with the Zip File (Metadata API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/file_based_zip_file.htm (accessed 2026-12-26)
[^s2]: Salesforce, "Salesforce Developer Limits and Allocations Quick Reference (PDF), Metadata Limits". https://resources.docs.salesforce.com/264/latest/en-us/sfdc/pdf/salesforce_app_limits_cheatsheet.pdf (accessed 2026-12-26)
[^s3]: Salesforce Developers, "Limit on Enqueued Deployments from Apex (Metadata API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/enqueued-apex-deployments.htm (accessed 2026-12-26)
[^s4]: Salesforce Developers Blog, "Master Metadata API Deployments with Best Practices". https://developer.salesforce.com/blogs/2025/10/master-metadata-api-deployments-with-best-practices (accessed 2026-12-26)
