---
id: kt:microsoft-graph
type: ExternalConcept
title: Microsoft Graph
aliases: [Microsoft Graph API, MS Graph, graph.microsoft.com]
domain: integration
summary: >-
  Microsoft's single REST endpoint for Microsoft 365 data such as mail, calendars, contacts, files and users; Salesforce
  email and calendar products connect through it now that Exchange Web Services is being retired in Exchange Online.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns]
related: [kt:named-credentials, kt:oauth-scopes, kt:change-data-capture, kt:api-request-limits]
relations:
  - {predicate: consumedBy, object: kt:einstein-activity-capture}
  - {predicate: consumedBy, object: kt:lightning-sync}
  - {predicate: dependsOn, object: kt:oauth-2-0}
sources:
  - id: s1
    title: "Use the Microsoft Graph API"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/graph/use-the-api
    type: partner
    accessed: 2026-12-17
  - id: s2
    title: "Overview of Microsoft Graph permissions"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/graph/permissions-overview
    type: partner
    accessed: 2026-12-17
  - id: s3
    title: "Best practices for working with Microsoft Graph"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/graph/best-practices-concept
    type: partner
    accessed: 2026-12-17
  - id: s4
    title: "Microsoft Graph service-specific throttling limits"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/graph/throttling-limits
    type: partner
    accessed: 2026-12-17
  - id: s5
    title: "Microsoft Graph API change notifications"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/graph/api/resources/change-notifications-api-overview?view=graph-rest-1.0
    type: partner
    accessed: 2026-12-17
  - id: s6
    title: "Deprecation of Exchange Web Services in Exchange Online"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-ews-exchange-online
    type: partner
    accessed: 2026-12-17
  - id: s7
    title: "Microsoft Graph API (Einstein Activity Capture)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sales.activity_capture_graph_api.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s8
    title: "Microsoft Exchange Web Services (EWS) Retirement: Salesforce Inbox, Lightning Sync and Einstein Activity Capture"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=002630842&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-17
  - id: s9
    title: "Upgrade Microsoft Office 365 Authentication Method to Microsoft Graph in Inbox"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.inbox_graph_migration.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s10
    title: "Create a Named Credential for Salesforce Contracts Connector for Word Add-in Manually"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=ind.sf_contracts_Create_a_Named_Credential_for_SF_Connector_for_Word_Add-in_App.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
created: 2026-12-17
---

# Microsoft Graph

Microsoft Graph is the REST API that fronts Microsoft 365. One host, `graph.microsoft.com`, serves many kinds of resource, and every request follows the same shape: HTTP method, version, resource, then optional query parameters.[^s1] Salesforce teams meet it mainly through email and calendar sync. Salesforce Inbox, Lightning Sync and Einstein Activity Capture all have to move to Graph because Microsoft is shutting down Exchange Web Services (EWS).[^s8]

## How it works

Graph has two versions. `v1.0` holds the generally available APIs and is the one to use in production; Microsoft says not to build production apps on `beta`. Reads use GET, and writes use POST, PATCH, PUT or DELETE.[^s1]

Access comes in two forms:[^s2]

- **Delegated permissions (scopes)**: the app acts for a signed-in user and can never reach more than that user could. Users or admins can consent.[^s2]
- **Application permissions (app roles)**: the app runs with no user present and can reach any data the permission covers. Only an admin can consent.[^s2]

To keep a copy of data current, Microsoft recommends using change notifications as the trigger and then making a delta query to fetch what changed, with occasional polling as a backstop.[^s3] Notifications can arrive through webhooks, Azure Event Hubs or Event Grid.[^s5]

## How Salesforce uses it

From Spring '26, Einstein Activity Capture authenticates to Microsoft 365 through Graph. Salesforce Help describes three connection levels:[^s7]

- **User-level OAuth**: each user connects their own account with delegated scopes such as `Mail.Read`, `Mail.Send` and `Calendars.ReadWrite`.[^s7]
- **Application-level OAuth**: an admin approves access for the whole service instance, using the client credentials flow and application permissions for mail, calendars and contacts.[^s7]
- **RBAC OAuth**: access comes from predefined roles rather than individual grants. It needs Azure setup first and isn't offered during an upgrade.[^s7]

Custom integrations can call Graph too. The Salesforce Contracts connector for Word, for example, has admins create a legacy named credential that points to `https://graph.microsoft.com/v1.0` and uses OAuth 2.0 with a named principal.[^s10]

## Limits and gotchas

These are Microsoft's limits, not Salesforce governor limits, as published when checked in December 2026.

- **Global throttle**: 130,000 requests per 10 seconds for each app across all tenants. Service limits also apply, and whichever is reached first triggers throttling.[^s4]
- **Outlook throttle**: for each combination of app ID and mailbox, 10,000 requests in 10 minutes, four concurrent requests, and 150 MB of uploads in 5 minutes.[^s4]
- **Throttled calls**: apps must always be ready for HTTP 429. Waiting for the `Retry-After` delay is the fastest way to recover.[^s3]
- **Paging**: follow the `@odata.nextLink` URL exactly as returned, and treat it as an opaque string.[^s3]
- **Write size**: requests are capped at 4 MB, and some operations allow less. Oversized requests fail with HTTP 413.[^s1]
- **Subscriptions**: each mailbox allows at most 1,000 active subscriptions across all applications for each of messages, events and contacts. Going over returns a 403 error.[^s5]
- **EWS deadline**: Microsoft started disabling EWS in Exchange Online in October 2026 and will finish in April 2027.[^s6] Salesforce notes that tenants may be able to extend to April 1, 2027 through an allow list.[^s8]
- **Inbox reconnection**: after the Inbox upgrade, each user must reconnect their account, or email, event and contact data stops syncing.[^s9]

## When to use it (and when not)

Use a packaged product such as Einstein Activity Capture when the need is standard email, calendar and contact sync. It already handles the Graph calls for messages, events and contacts.[^s7] Call Graph directly only for data or actions those products don't cover, and plan for consent, paging and throttling yourself.[^s3] Microsoft recommends delegated access wherever it meets the need, and warns against granting more privilege than an app requires.[^s2]

Check for gaps before moving a custom EWS integration. Microsoft says many EWS operations map directly to Graph, but some features, including general public folder access, won't be added.[^s6]

## Connections

- **consumedBy → `kt:einstein-activity-capture`, `kt:lightning-sync`**: both must reach Microsoft 365 through Graph as EWS is retired.[^s8]
- **dependsOn → `kt:oauth-2-0`**: Salesforce's Graph connections are all OAuth-based, including the client credentials flow.[^s7]
- **broader → `kt:integration-patterns`**: polling, notification and batch calls are common integration choices that Graph clients must make.[^s3]
- **related**: `kt:named-credentials` can hold the Graph endpoint and login,[^s10] and `kt:oauth-scopes` are the counterpart of Graph's delegated permissions.[^s2] `kt:change-data-capture` is the Salesforce parallel to Graph change notifications,[^s5] and `kt:api-request-limits` is the parallel to its throttling.[^s4]

## Sources

[^s1]: Microsoft Learn, "Use the Microsoft Graph API". https://learn.microsoft.com/en-us/graph/use-the-api (accessed 2026-12-17)
[^s2]: Microsoft Learn, "Overview of Microsoft Graph permissions". https://learn.microsoft.com/en-us/graph/permissions-overview (accessed 2026-12-17)
[^s3]: Microsoft Learn, "Best practices for working with Microsoft Graph". https://learn.microsoft.com/en-us/graph/best-practices-concept (accessed 2026-12-17)
[^s4]: Microsoft Learn, "Microsoft Graph service-specific throttling limits". https://learn.microsoft.com/en-us/graph/throttling-limits (accessed 2026-12-17)
[^s5]: Microsoft Learn, "Microsoft Graph API change notifications". https://learn.microsoft.com/en-us/graph/api/resources/change-notifications-api-overview?view=graph-rest-1.0 (accessed 2026-12-17)
[^s6]: Microsoft Learn, "Deprecation of Exchange Web Services in Exchange Online". https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-ews-exchange-online (accessed 2026-12-17)
[^s7]: Salesforce Help, "Microsoft Graph API (Einstein Activity Capture)". https://help.salesforce.com/s/articleView?id=sales.activity_capture_graph_api.htm&type=5 (accessed 2026-12-17)
[^s8]: Salesforce Help, "Microsoft Exchange Web Services (EWS) Retirement: Salesforce Inbox, Lightning Sync and Einstein Activity Capture". https://help.salesforce.com/s/articleView?id=002630842&language=en_US&type=1 (accessed 2026-12-17)
[^s9]: Salesforce Help, "Upgrade Microsoft Office 365 Authentication Method to Microsoft Graph in Inbox". https://help.salesforce.com/s/articleView?language=en_US&id=sales.inbox_graph_migration.htm&type=5 (accessed 2026-12-17)
[^s10]: Salesforce Help, "Create a Named Credential for Salesforce Contracts Connector for Word Add-in Manually". https://help.salesforce.com/s/articleView?id=ind.sf_contracts_Create_a_Named_Credential_for_SF_Connector_for_Word_Add-in_App.htm&language=en_US&type=5 (accessed 2026-12-17)
