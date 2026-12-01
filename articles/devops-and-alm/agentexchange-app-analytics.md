---
id: kt:agentexchange-app-analytics
type: Feature
title: AgentExchange App Analytics
aliases: [AppExchange App Analytics, App Analytics, ISV App Analytics, package usage analytics]
domain: devops-and-alm
summary: >-
  The ISV partner feature that delivers usage data about how subscribers use a security-reviewed managed package,
  as CSV downloads of package usage logs, monthly package usage summaries and subscriber snapshots, requested
  through the AppAnalyticsQueryRequest object in the License Management Org.
release: "Winter '27"
status: current
broader: [kt:license-management-app]
related: [kt:subscriber-support-console, kt:second-generation-managed-packages, kt:first-generation-managed-packages, kt:agentexchange]
relations:
  - {predicate: dependsOn, object: kt:appexchange-security-review}
  - {predicate: dependsOn, object: kt:partner-business-org}
  - {predicate: integratesWith, object: kt:crm-analytics}
  - {predicate: integratesWith, object: kt:scheduled-apex}
sources:
  - id: s1
    title: "Track Package Usage with AppExchange App Analytics (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packageGuide/app_analytics_intro.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "Download Package Usage Logs, Package Usage Summaries, and Subscriber Snapshots"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.246.0.pkg2_dev.meta/pkg2_dev/app_analytics_download_mp_logs.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Package Usage Logs (Second-Generation Managed Packaging Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.262.0.pkg2_dev.meta/pkg2_dev/app_analytics_managed_package_log_files.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "App Analytics Use Cases"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg2-dev/guide/app-analytics-use-cases.html
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "Explore AgentExchange App Analytics (Partner Intelligence Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/appexchange-partner-intelligence-basics/explore-appexchange-app-analytics
    type: official-learning
    accessed: 2026-12-01
  - id: s6
    title: "Retrieve and Automate App Analytics Data (Partner Intelligence Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/appexchange-partner-intelligence-basics/retrieve-and-automate-app-analytics-data
    type: official-learning
    accessed: 2026-12-01
created: 2026-12-01
---

# AgentExchange App Analytics

**App Analytics** gives ISV partners data on how subscribers actually use the solutions they distribute through AgentExchange (formerly AppExchange), so they can spot customers at risk of churning, decide which features to build or retire, and improve the user experience.[^s1][^s5] It is available for first- and second-generation managed packages that have passed security review and are registered to a License Management App (LMA).[^s1][^s5] All data is delivered as downloadable .csv files, which partners can explore in CRM Analytics or any third-party analytics tool.[^s1] Usage data from Government Cloud and Government Cloud Plus orgs is not available, and use of the data is restricted by the marketplace program policies.[^s1]

## The three data types

Each data type trades detail for size and retention, and each covers different kinds of subscriber org:[^s2][^s5]

| Data type | What it holds | Orgs collected from | Refresh | Downloadable for |
|---|---|---|---|---|
| Package usage log | Every user interaction with a packaged component: UI, API, Lightning and Apex operations, plus each CRUD operation | Production, sandbox, trial (not scratch) | Daily[^s4] | 45 days[^s2] |
| Package usage summary | The same activity rolled up by calendar month | Production only | Monthly[^s4] | 10 years[^s2] |
| Subscriber snapshot | A point-in-time view of account activity, such as custom object record counts, without user-level detail | Production, trial (not sandbox or scratch) | Daily[^s4] | 45 days[^s2] |

Retention and org coverage come from the download guide; refresh cadence from the use-cases page.[^s2][^s4] A usage log covers one 24-hour UTC day, and each line records one interaction: which component was touched, by whom and how.[^s3] Users are identified by an anonymised `user_id_token` that persists even if the user's details change, and records are keyed by `custom_entity`, the developer name of the packaged component.[^s4][^s5] A month's summary becomes available at the start of the following month, and summary measures include event counts for Apex and CRUD activity, per-operation create/read/update/delete counts for custom objects, and view counts for Lightning components and Visualforce.[^s5]

## How partners get the data

Usage logs and snapshots require App Analytics to be switched on for the package, which Trailhead says is done by logging a support case in the Partner Community; summaries can be requested without that activation.[^s5][^s1] Requests are made from the License Management Org (LMO) the package is registered to, which for most partners is the Partner Business Org.[^s2][^s6] The flow is:[^s2][^s6]

1. Give the requesting user create and read access to the `AppAnalyticsQueryRequest` object (admins have it by default; a permission set is suggested for others).[^s2][^s6]
2. Create an `AppAnalyticsQueryRequest` record with a `DataType`, `StartTime` and `EndTime`, optionally filtered by `PackageIds` (IDs starting with 033) and `OrganizationIds`.[^s6]
3. Poll the record until processing finishes and the `DownloadUrl` field is populated, then download the CSV.[^s2][^s6]

The download URL expires after 60 minutes, and a partner can download at most 20 GB of App Analytics data in a 24-hour period.[^s2][^s1] Trailhead walks through the same steps with Salesforce CLI (`sf data create record` and `sf data get record` against the LMO) and shows a Schedulable Apex class that submits a request for the previous month's summaries on a monthly schedule, with a trigger and remote site setting that load the finished CSV into a custom object.[^s6]

## When to use it

Salesforce frames the data by role: account executives look at trial and sandbox usage, customer success teams combine all three data types with LMA license data, product managers measure feature adoption across the subscriber base, and engineers study Apex usage alongside the Subscriber Support Console and Code Analyzer.[^s4] Salesforce advises against using `user_id_token` from usage logs to audit customer license usage; license tracking belongs in the LMA.[^s4] Because summaries exclude sandbox and trial activity, presales questions about trials need logs or snapshots instead.[^s2][^s5]

## Connections

App Analytics is a capability of the **License Management App** and serves partners shipping **first- and second-generation managed packages** on **AgentExchange**.[^s1] It **depends on** a passed **security review** and on an LMO, usually the **Partner Business Org**, where requests are created.[^s1][^s6] It **integrates with** **CRM Analytics** for dashboards and with **Scheduled Apex** for automated monthly retrieval.[^s1][^s6] It complements the **Subscriber Support Console**: one shows aggregate usage, the other lets a partner troubleshoot a single subscriber org.[^s4]

## Sources

[^s1]: Salesforce Developers, "Track Package Usage with AppExchange App Analytics" (ISVforce Guide). https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packageGuide/app_analytics_intro.htm (accessed 2026-12-01)
[^s2]: Salesforce Developers, "Download Package Usage Logs, Package Usage Summaries, and Subscriber Snapshots". https://developer.salesforce.com/docs/atlas.en-us.246.0.pkg2_dev.meta/pkg2_dev/app_analytics_download_mp_logs.htm (accessed 2026-12-01)
[^s3]: Salesforce Developers, "Package Usage Logs". https://developer.salesforce.com/docs/atlas.en-us.262.0.pkg2_dev.meta/pkg2_dev/app_analytics_managed_package_log_files.htm (accessed 2026-12-01)
[^s4]: Salesforce Developers, "App Analytics Use Cases". https://developer.salesforce.com/docs/platform/pkg2-dev/guide/app-analytics-use-cases.html (accessed 2026-12-01)
[^s5]: Trailhead, "Explore AgentExchange App Analytics". https://trailhead.salesforce.com/content/learn/modules/appexchange-partner-intelligence-basics/explore-appexchange-app-analytics (accessed 2026-12-01)
[^s6]: Trailhead, "Retrieve and Automate App Analytics Data". https://trailhead.salesforce.com/content/learn/modules/appexchange-partner-intelligence-basics/retrieve-and-automate-app-analytics-data (accessed 2026-12-01)
