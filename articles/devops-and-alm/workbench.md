---
id: kt:workbench
type: Tool
title: Workbench
aliases: [Salesforce Workbench, Force.com Workbench, forceworkbench, workbench.developerforce.com]
domain: devops-and-alm
summary: >-
  A free, open-source, web-based suite of tools hosted at workbench.developerforce.com that lets admins and
  developers query, load and purge data, deploy and retrieve metadata, call the REST API and test Streaming
  push topics against an org through its APIs; Salesforce hosts it but does not support it.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:soql, kt:sosl, kt:package-xml-manifest, kt:streaming-api, kt:developer-console]
relations:
  - {predicate: dependsOn, object: kt:rest-api}
  - {predicate: dependsOn, object: kt:soap-api}
  - {predicate: dependsOn, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:bulk-api-1}
  - {predicate: alternativeTo, object: kt:data-loader}
  - {predicate: alternativeTo, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "Workbench: About"
    publisher: salesforce.com (workbench.developerforce.com)
    url: https://workbench.developerforce.com/about.php
    type: community
    accessed: 2026-12-13
  - id: s2
    title: "Workbench: Terms of Service"
    publisher: salesforce.com (workbench.developerforce.com)
    url: https://workbench.developerforce.com/terms.php
    type: community
    accessed: 2026-12-13
  - id: s3
    title: "Using Workbench (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.230.0.api_rest.meta/api/quickstart_using_workbench.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "Learning Salesforce.com Workbench Part 1 - Guest Post"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2013/learning-salesforce-com-workbench-part-1-guest-post
    type: official-blog
    accessed: 2026-12-13
  - id: s5
    title: "Learning Salesforce.com Workbench Part 2 - Guest Post"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2013/learning-salesforce-com-workbench-part-2-guest-post
    type: official-blog
    accessed: 2026-12-13
  - id: s6
    title: "Workbench: Help"
    publisher: salesforce.com (workbench.developerforce.com)
    url: https://workbench.developerforce.com/help.php
    type: community
    accessed: 2026-12-13
created: 2026-12-13
---

# Workbench

**Workbench** is a browser-based suite of tools that admins and developers use to work with a Salesforce org directly through its APIs, without installing anything locally.[^s1][^s4] It is publicly hosted at workbench.developerforce.com, is distributed as open source under the BSD license, and credits Ryan Brainard as its developer.[^s1] When this article was checked, the About page reported Workbench version 68.0.0.[^s1]

## Support status

Workbench sits in an unusual spot. Salesforce operates the hosted site, but the About page states plainly that Workbench is not a supported Salesforce product.[^s1] The terms of service describe it as free to use, offered as a demonstration of the open-source application, with no Salesforce support and no service level agreements; any production use is at the user's own risk.[^s2] Help is routed to the community instead: Stack Overflow and the project's GitHub issues and wiki FAQ.[^s6] The About page also warns that the app has not had full quality assurance testing and should not be used with production data.[^s1]

## What it does

Workbench talks to an org through the Partner (SOAP), Bulk, REST, Streaming, Metadata and Apex APIs. It adds customizable SOAP headers, debug logs of API traffic, testing against earlier API versions, and single sign-on login.[^s1] Its menus group the tools as Information, Query, Data, Migrate and Utilities.[^s4]

- **Information.** Describe objects to find details such as record type IDs and child relationship names.[^s4]
- **Queries.** Build SOQL point-and-click or by hand, run SOSL searches, and export results as CSV or XML, including a bulk CSV option.[^s4]
- **Data.** Insert, update, upsert, delete, undelete and purge records from a CSV file after mapping columns to fields, with a checkbox to route large jobs through the Bulk API.[^s5]
- **Migration.** Retrieve metadata named in a package or `package.xml` manifest and deploy it as a zip file, for example to back up sandbox work before a refresh.[^s5]
- **Streaming push topics.** Name a push topic, enter its SOQL query, then save and subscribe to watch change notifications arrive in the browser.[^s5]
- **Utilities.** The REST Explorer, anonymous Apex execution, and setting or resetting a user's password.[^s4][^s5][^s3]

## How it works in practice

The REST API Developer Guide presents the REST Explorer as an alternative to cURL for seeing API responses.[^s3] You log in to your org, open workbench.developerforce.com/login.php, choose **Utilities | REST Explorer**, keep the GET method, enter a resource path under `/services/data/vXX.X/`, and click **Execute**; results can be expanded as a tree or shown raw.[^s3] The guide notes that Workbench is a public site that does not keep your data, and that a "Service not found" message usually means a wrong resource path.[^s3]

## Limits and gotchas

- **API access required.** Workbench only works with editions that have API access, such as Enterprise, Unlimited and API-enabled Professional.[^s4]
- **Not every SOQL query works.** Salesforce's admin blog notes that some SOQL queries are not supported in Workbench.[^s4]
- **Destructive power, no safety net.** Delete and purge act on live data in bulk, and the tool comes with no warranty or support, so test in a sandbox first.[^s1][^s2][^s5]
- **Push topic noise.** Any field named in a push topic query fires a notification whenever its value changes, so keep the query narrow.[^s5]
- **Metadata moves are manual.** Retrieve-then-deploy through zip files is workable for one-off moves but involved for routine releases.[^s5]

## When to use it

Workbench suits quick, ad hoc API work: checking a REST response, running a one-off query or export, fixing a small batch of records, or inspecting object metadata.[^s3][^s4] For repeatable deployments, a source-driven pipeline with Salesforce CLI is the better fit; for scheduled or very large data jobs, Data Loader is the usual choice. Its lack of support or service levels is another reason to keep it out of critical, repeatable processes.[^s2]

## Connections

Workbench sits **broader** under Salesforce's APIs because every feature is a thin client over them.[^s1] It **depends on** the REST API (REST Explorer), the SOAP Partner API, the Metadata API (deploy and retrieve) and the Bulk API (large data jobs).[^s1][^s3][^s5] It is **related** to SOQL and SOSL, which its query tools run; to the `package.xml` manifest, which drives its retrieves; to the Streaming API, whose push topics it can subscribe to; and to the Developer Console, another browser-based place to run queries and Apex.[^s4][^s5] It is an **alternative to** Data Loader for record loads and to Salesforce CLI for metadata moves and API calls.[^s5]

## Sources

[^s1]: salesforce.com, "Workbench: About". https://workbench.developerforce.com/about.php (accessed 2026-12-13)
[^s2]: salesforce.com, "Workbench: Terms of Service" (last updated 2015-04-14). https://workbench.developerforce.com/terms.php (accessed 2026-12-13)
[^s3]: Salesforce Developers, "Using Workbench" (REST API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.230.0.api_rest.meta/api/quickstart_using_workbench.htm (accessed 2026-12-13)
[^s4]: Salesforce Admins Blog, "Learning Salesforce.com Workbench Part 1 - Guest Post" (2013-03-04). https://admin.salesforce.com/blog/2013/learning-salesforce-com-workbench-part-1-guest-post (accessed 2026-12-13)
[^s5]: Salesforce Admins Blog, "Learning Salesforce.com Workbench Part 2 - Guest Post" (2013-03-11). https://admin.salesforce.com/blog/2013/learning-salesforce-com-workbench-part-2-guest-post (accessed 2026-12-13)
[^s6]: salesforce.com, "Workbench: Help". https://workbench.developerforce.com/help.php (accessed 2026-12-13)
