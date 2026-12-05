---
id: kt:api-community-manager
type: Product
title: API Community Manager
aliases: [Anypoint API Community Manager, MuleSoft API Community Manager]
domain: integration
summary: >-
  MuleSoft's original developer-community product: a MuleSoft-provisioned Salesforce org running Experience Cloud and a
  managed package that publishes Anypoint Exchange APIs to developers and partners, with self-service access
  requests, client-app management and forums; the predecessor of API Experience Hub.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
relations:
  - {predicate: dependsOn, object: kt:experience-cloud}
  - {predicate: requiresLicense, object: kt:customer-community-licenses}
  - {predicate: integratesWith, object: kt:anypoint-exchange}
  - {predicate: integratesWith, object: kt:anypoint-api-manager}
  - {predicate: integratesWith, object: kt:anypoint-monitoring}
  - {predicate: alternativeTo, object: kt:api-experience-hub}
sources:
  - id: s1
    title: "API Community Manager"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/api-community-manager/
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Anypoint API Community Manager Release Notes"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/release-notes/api-community-manager/api-community-manager-release-notes
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Install and Configure"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/api-community-manager/install
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Licensing Overview"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/api-community-manager/licensing-overview
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Publish APIs"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/api-community-manager/publish-apis
    type: official-docs
    accessed: 2026-12-05
  - id: s6
    title: "Manage Client Applications and Contracts"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/api-community-manager/client-apps-contracts
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# API Community Manager

Anypoint API Community Manager (ACM) is MuleSoft's product for building and running developer and partner communities around an organization's APIs.[^s1] A community is a branded site where consumers browse APIs curated from Anypoint Exchange, read documentation, request access under API Manager governance, manage their client applications and keys, and take part in forums.[^s1] MuleSoft's documentation states plainly that "API Community Manager is powered by Salesforce Experience Cloud", so administrators customize the site in Experience Builder and get pre-built dashboards alongside the portal.[^s1] It is fully supported on the Japan and Canada control planes, and EU organizations connect through the EU control plane.[^s1][^s3]

## How it works

An ACM deployment is a Salesforce org running Experience Cloud plus a MuleSoft managed package installed into that org.[^s3] MuleSoft provisions the Salesforce org as part of the ACM license, and existing Salesforce licenses cannot be reused for it; one ACM instance connects to one Anypoint organization.[^s3][^s4] Installation needs a user with the System Administrator profile in the ACM org.[^s3]

Publishing runs from Exchange into the portal. In the API Curator tab, admins add Exchange APIs and API groups, set each one's display name, icon and description, choose whether only public instances or all instances appear, and set visibility per version (everyone, members only, or none, with at least one version visible).[^s5] Minor and patch updates to an asset, such as 3.0.0 to 3.0.1, are imported into every community automatically. A new major version waits for the admin, and the old major version stays live until the admin deprecates and removes it.[^s5]

Consumption runs back into API Manager. A developer uses the API Access Requester component to pick an API instance, an SLA tier and a client application; the resulting contract is created in API Manager and is approved automatically or by the API owner, depending on the tier.[^s6] Client-application components then show credentials (with reset), let the consumer change SLA tier, and chart throughput and response time.[^s6] Since September 25, 2024, ACM analytics are delivered through Anypoint Monitoring rather than the earlier built-in pipeline.[^s2]

## Licensing, limits and gotchas

The base license is a Salesforce Customer Community Plus Login license on Unlimited Edition, metered by daily unique member logins and procured through MuleSoft rather than Salesforce.[^s4] The licensing overview lists these base allowances:[^s4]

- 100 communities, 5 admin users and 1 Anypoint top-level organization per instance.[^s4]
- 10,000 member accounts, 1 million page views per month and 1 MB of storage per user.[^s4]
- 10 custom objects, and sandboxes of 100 Developer, 5 Developer Pro, 1 Partial Copy and 1 Full Copy.[^s4]

Only the latest 2.x version of the managed package is supported; ACM 1.x reached end of life on August 14, 2021.[^s2] MuleSoft pushes package updates on a schedule, sandboxes first: version 2.35.0 reached sandboxes on June 1, 2026 and production on June 4, 2026.[^s2] Because the ACM org is a normal Salesforce org, it also takes the three yearly Salesforce releases, and platform retirements reach it too. Version 2.31.0 (January 2026) removed the package's reliance on Workflow Rules and Process Builder ahead of their retirement, so customizations should be built in Flow.[^s2] A known issue is that guest and member permission sets are assigned automatically and cannot be turned off.[^s2] ACM became available on Hyperforce in the Canada and Japan clouds in December 2024.[^s2]

## When to use it (and when not)

ACM suits an organization that already governs APIs in Anypoint Platform and has an existing ACM community. It gives that program a branded, self-service storefront tied to Exchange and API Manager contracts.[^s1][^s6] Its cost is a separately provisioned Salesforce org, community licensing and a managed package to keep current.[^s2][^s3][^s4] Teams planning a new portal should also evaluate API Experience Hub, the newer Experience Cloud-based portal covered in its own node. A team that only needs internal reference documentation can often rely on the Exchange catalog alone, since ACM's content comes from Exchange anyway.[^s1][^s5]

## Connections

ACM is part of `kt:mulesoft-anypoint-platform`. It **depends on** `kt:experience-cloud`, which powers every community, and **requires** Customer Community Plus Login seats from `kt:customer-community-licenses`.[^s1][^s4] It **integrates with** `kt:anypoint-exchange`, the source of the APIs it publishes, and with `kt:anypoint-api-manager`, where access-request contracts and SLA tiers live.[^s5][^s6] It also **integrates with** `kt:anypoint-monitoring`, which has supplied its analytics since September 2024.[^s2] It is an **alternative to** `kt:api-experience-hub`, MuleSoft's newer Experience Cloud-based portal that this graph records as its successor; both draw on the same Exchange catalog.[^s1][^s5]

## Sources

[^s1]: MuleSoft Documentation, "API Community Manager". https://docs.mulesoft.com/api-community-manager/ (accessed 2026-12-05)
[^s2]: MuleSoft Documentation, "Anypoint API Community Manager Release Notes". https://docs.mulesoft.com/release-notes/api-community-manager/api-community-manager-release-notes (accessed 2026-12-05)
[^s3]: MuleSoft Documentation, "Install and Configure". https://docs.mulesoft.com/api-community-manager/install (accessed 2026-12-05)
[^s4]: MuleSoft Documentation, "Licensing Overview". https://docs.mulesoft.com/api-community-manager/licensing-overview (accessed 2026-12-05)
[^s5]: MuleSoft Documentation, "Publish APIs". https://docs.mulesoft.com/api-community-manager/publish-apis (accessed 2026-12-05)
[^s6]: MuleSoft Documentation, "Manage Client Applications and Contracts". https://docs.mulesoft.com/api-community-manager/client-apps-contracts (accessed 2026-12-05)
