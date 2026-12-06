---
id: kt:system-overview-page
type: Tool
title: System Overview Page
aliases: [System Overview, Setup System Overview, org usage and limits page]
domain: platform-architecture
summary: >-
  A Setup page that summarizes an org's usage against its key limits (schema, API requests in the last 24 hours,
  business logic, user interface components, most-used licenses and portal roles) and flags items approaching
  their limit, giving admins and architects a single place to spot capacity problems.
release: "Winter '27"
status: current
broader: [kt:governor-limits, kt:salesforce-platform]
related: [kt:api-request-limits, kt:object-limits-and-allocations, kt:data-and-file-storage-allocations, kt:lightning-usage-app, kt:org-health-assessment]
relations:
  - {predicate: alternativeTo, object: kt:rest-api-limits-resource}
  - {predicate: alternativeTo, object: kt:salesforce-cli}
  - {predicate: contrastsWith, object: kt:event-monitoring}
  - {predicate: contrastsWith, object: kt:salesforce-optimizer}
sources:
  - id: s1
    title: "The System Overview Page"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=dev_force_com_system_overview_page.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "System Overview: Portal Roles"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.setup_system_overview_portal_roles.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "Monitor Your Organization"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&amp=&id=monitoring_admin.htm&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "API Limits and Monitoring Your API Usage"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage
    type: official-blog
    accessed: 2026-12-06
  - id: s5
    title: "API Request Limits and Allocations (Salesforce Developer Limits and Allocations Quick Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html
    type: official-docs
    accessed: 2026-12-06
  - id: s6
    title: "Optimizing Solutions for Growth and Scale (API Planning Framework for Architects)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/design-with-the-right-api/dwapi-4
    type: official-learning
    accessed: 2026-12-06
created: 2026-12-06
---

# System Overview Page

The System Overview page is a Setup page that shows an org's usage data and limits on one screen, so an admin can see at a glance which allocations are close to exhaustion.[^s1] It is available in both Salesforce Classic and Lightning Experience, in all editions except Personal Edition, and viewing it requires the Customize Application permission.[^s1] Salesforce lists it among its core org-monitoring tools, next to the Org Health and Usage dashboard in Setup, the Storage Usage page and the Lightning Usage App.[^s3]

## What it shows

To open it, enter "System Overview" in the Setup Quick Find box and select **System Overview**.[^s1] The page groups its metrics into boxes:[^s1]

- **Schema**: custom objects, custom settings, custom metadata types and data storage.[^s1]
- **API Usage**: API requests made in the last 24 hours, shown against the daily limit.[^s1][^s4]
- **Business Logic**: rules, Apex triggers, Apex classes and the amount of Apex code used.[^s1]
- **User Interface**: custom apps, published Site.com sites, active Salesforce Sites, active flows, custom tabs and Visualforce pages.[^s1]
- **Most Used Licenses**: active licenses only; the top three by usage, plus any license at 95% usage.[^s1]
- **Portal Roles**: the total of partner portal, Customer Portal and Experience Cloud (community) roles.[^s1]

Only features enabled in the org appear; for example, workflow rule counts show only if workflow is enabled.[^s1] Clicking a number drills into the detail behind it, and where Checkout is available an admin can buy higher limits from the page.[^s1]

## Limits and gotchas

- **Warning thresholds**: the page displays a message when usage reaches 95% of a limit; its introduction gives 75% for portal roles, while the Portal Roles article itself says 95%.[^s1][^s2]
- **Truncated percentages**: object-limit percentages are truncated rather than rounded, so 95.55% is displayed as 95%.[^s1]
- **Portal roles**: the default allocation is 50,000 roles across all customer portal, partner portal and community roles; 100,000 or more requires the account representative.[^s2]
- **Reducing portal roles**: Salesforce suggests deleting unused roles and enabling account role optimization, which delays role creation until a second user needs it.[^s2]
- **Rolling API window**: the API figure covers a rolling 24 hours, and the daily request limit is a soft limit with a hard protection cap above it.[^s4]
- **Org-wide totals**: API allocations apply to the org in aggregate, not per user, and calls from installed managed packages count too.[^s5]

## When to use it (and when not)

Use the page for a quick capacity check before a release, a data migration or a new integration, and as the first place to look when an admin suspects the org is near a schema or API ceiling.[^s1][^s6] The Trailhead architect module points to its API Usage box as the simplest way to check daily API consumption during solution design.[^s6]

For automation and alerting, the page is the wrong tool because it must be opened by hand. The REST `/limits` resource returns `DailyApiRequests` with `Max` and `Remaining` values, every REST response carries an `Sforce-Limit-Info` header, and API Usage Notifications email a user when usage crosses a threshold.[^s4][^s5] The Salesforce CLI command `sf limits api display` gives the same API figures from a terminal.[^s6] To find out *who* is consuming API calls, use the API Total Usage event log files, which identify the calling connected app or external client app.[^s4] Storage detail lives on the separate Storage Usage page.[^s3]

## Connections

The page is a window onto Salesforce's **governor limits** (`kt:governor-limits`) and allocations on the **Salesforce Platform** (`kt:salesforce-platform`), summarizing **API request limits** (`kt:api-request-limits`), **object limits and allocations** (`kt:object-limits-and-allocations`) and **data and file storage allocations** (`kt:data-and-file-storage-allocations`).[^s1][^s5] Its API box is a manual **alternative to** the **REST limits resource** (`kt:rest-api-limits-resource`) and the **Salesforce CLI** (`kt:salesforce-cli`) limits command, which suit scripted monitoring.[^s5][^s6] It **contrasts with** **Event Monitoring** (`kt:event-monitoring`), whose event logs attribute usage to callers rather than showing totals, and with **Salesforce Optimizer** (`kt:salesforce-optimizer`), which recommends cleanup rather than reporting allocations.[^s4][^s3] Alongside the **Lightning Usage App** (`kt:lightning-usage-app`), it is one of the monitoring inputs to an **org health assessment** (`kt:org-health-assessment`).[^s3]

## Sources

[^s1]: Salesforce Help, "The System Overview Page". https://help.salesforce.com/s/articleView?id=dev_force_com_system_overview_page.htm&language=en_US&type=5 (accessed 2026-12-06)
[^s2]: Salesforce Help, "System Overview: Portal Roles". https://help.salesforce.com/s/articleView?id=sf.setup_system_overview_portal_roles.htm&language=en_US&type=5 (accessed 2026-12-06)
[^s3]: Salesforce Help, "Monitor Your Organization". https://help.salesforce.com/s/articleView?language=en_US&amp=&id=monitoring_admin.htm&type=5 (accessed 2026-12-06)
[^s4]: Salesforce Developers Blog, "API Limits and Monitoring Your API Usage" (2024). https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage (accessed 2026-12-06)
[^s5]: Salesforce Developers, "API Request Limits and Allocations", Salesforce Developer Limits and Allocations Quick Reference. https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html (accessed 2026-12-06)
[^s6]: Trailhead, "Optimizing Solutions for Growth and Scale", API Planning Framework for Architects. https://trailhead.salesforce.com/content/learn/modules/design-with-the-right-api/dwapi-4 (accessed 2026-12-06)
