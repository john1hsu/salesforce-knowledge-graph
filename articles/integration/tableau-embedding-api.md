---
id: kt:tableau-embedding-api
type: API
title: Tableau Embedding API
aliases: [Tableau Embedding API v3, Embedding API v3, tableau-viz web component, TableauViz]
domain: integration
summary: >-
  Tableau's JavaScript ES6 library (v3, successor to the JavaScript API v1/v2) that embeds Tableau views, authoring
  and Pulse metrics in web pages through web components such as <tableau-viz>, with promise-based methods for
  filters, parameters, marks and data, and token sign-in through Tableau connected apps.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-rest-api, kt:lightning-web-components, kt:experience-cloud, kt:content-security-policy, kt:tableau-pulse]
relations:
  - {predicate: dependsOn, object: kt:tableau-connected-apps}
  - {predicate: dependsOn, object: kt:json-web-token}
  - {predicate: consumedBy, object: kt:lightning-web-components}
  - {predicate: replaces, object: kt:tableau-javascript-api}
sources:
  - id: s1
    title: "Tableau Embedding API v3"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/embedding_api/en-us/index.html
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Upgrade from Tableau JavaScript API v1 and v2"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_migration_guide.html
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Release Notes for the Tableau Embedding API"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_release_notes.html
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Embed Tableau Views into Salesforce"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/pro/desktop/en-us/embed_ex_lwc.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Configure Tableau Lightning Web Components and Single Sign-On (SSO) with Token Authentication"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/lwc_seamless_auth.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s6
    title: "Tableau Insights Delivered Directly to Salesforce with Dynamic Data Security"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/07/tableau-insights-delivered-directly-to-salesforce-with-dynamic-data-security
    type: official-blog
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau Embedding API

The Tableau Embedding API (version 3) is the JavaScript library for putting Tableau content inside another web page or application. Tableau positions it as the successor to the older Tableau JavaScript API v2.[^s1] Instead of a constructor call on a placeholder `div`, v3 is built around HTML web components: a `<tableau-viz>` element for viewing and a `<tableau-authoring-viz>` element for web authoring.[^s2] Since library 3.8.0 a `<tableau-pulse>` component embeds Tableau Pulse metrics, while the earlier `<tableau-ask-data>` component was deprecated in the same release.[^s3]

## How it works

The library ships as an ES6 module, so the page loads it with a `type="module"` script tag. File names follow `tableau.embedding.3.n.n.min.js`, and from Tableau 2021.4 the library is hosted on Tableau Server, Tableau Cloud, Tableau Public and a Tableau CDN.[^s1] The simplest embed is declarative: a `<tableau-viz>` tag with a `src` URL and attributes such as `toolbar`, `device` and `hide-tabs`.[^s1] Initial filters and parameters go in child elements (`<viz-filter>`, `<viz-range-filter>`, `<viz-relative-date-filter>`, `<viz-parameter>`) rather than in the URL.[^s2] The same viz can be built in script with `new TableauViz()`, setting properties and appending it to the page; changing properties after render re-renders the viz.[^s2]

Once loaded, the object model is property-based (`viz.workbook.activeSheet`, `worksheets` as native arrays), and methods such as `applyFilterAsync`, `activateSheetAsync` and `selectMarksByValueAsync` return promises, so `async`/`await` is the recommended style.[^s2] Events can be wired as element attributes like `onMarksSelected` or with `addEventListener`.[^s2] For reading data, `getSummaryDataAsync()` is deprecated because it can fail on large worksheets; `getSummaryDataReaderAsync()` pages through results and accepts options such as `maxRows` and `columnsToIncludeById`.[^s2]

The library has moved quickly: 3.0.0 shipped in December 2021, and the release notes list 3.16.0 as the newest version in mid-2026, adding a method that returns a VizQL Data Service session for querying data sources.[^s3] Version 3.13.0 introduced a React package, `@tableau/embedding-api-react`.[^s3]

## Authentication

Embedded views need a signed-in Tableau session. With Tableau connected apps, the host application issues a JSON Web Token and hands it to the component; the 3.0.0 release already supported both connected apps and an External Authorization Server (EAS).[^s3] A Salesforce Developers blog sample shows the pattern inside a custom Lightning web component: an Apex method signs a short-lived HS256 JWT for a direct-trust connected app, the component sets the viz's `token` and `src`, and the secret is kept server-side because building JWTs in the browser is called an anti-pattern.[^s6] The same token can carry user attribute claims fetched with SOQL, so Tableau row-level security can show each Experience Cloud partner only its own account's data.[^s6]

## On the Salesforce Platform: custom LWC or the Tableau View component

Most orgs don't need to write code. The original Tableau Viz Lightning web component was retired from AppExchange in May 2024 and replaced by the native **Tableau View** component, which an admin drops onto a Lightning App, Home or Record page and configures with a viz URL, height, toolbar and tab settings.[^s4] On record pages it can filter the view on the record ID or map a Tableau field to a Salesforce field; it runs in Lightning Experience and Experience Cloud sites but not in Salesforce Classic.[^s4] For seamless sign-in, the Tableau Embedding settings page in Setup turns on token-based SSO with Salesforce acting as the EAS; this is optional for Tableau View but required for the Tableau Pulse component.[^s5]

Limits and gotchas worth knowing before choosing:

- Every Tableau host must be added as a Trusted URL in Salesforce so content security policy allows the frames.[^s5]
- Salesforce Console apps don't support the Tableau Lightning web components, and several views on one page must come from the same Tableau site.[^s5]
- A Salesforce user field (for example Federation ID or a custom field) must hold each user's Tableau username for token SSO.[^s5]
- Without token SSO, the Tableau View component supports only SAML for single sign-on, using the Salesforce IdP or the IdP Salesforce uses.[^s4]
- JavaScript API v1 and v2 were deprecated with Tableau 2024.1 and will eventually be retired, so v2 embeds should be migrated to v3.[^s2]

Choose the native component for no-code dashboards on record and home pages; build a custom LWC on the Embedding API when you need event handling, programmatic filtering, custom JWT claims or embedding in Experience Cloud with partner-specific security.[^s4][^s6]

## Connections

The Embedding API sits under `kt:tableau` and **replaces** the older Tableau JavaScript API (`kt:tableau-javascript-api`).[^s2] It **depends on** `kt:tableau-connected-apps` and `kt:json-web-token` for token sign-in.[^s3][^s6] It is **consumed by** `kt:lightning-web-components` when developers embed views in custom components, and it is related to `kt:experience-cloud` and `kt:content-security-policy`, because portal embeds need Trusted URLs and per-user data security.[^s5][^s6] It complements `kt:tableau-rest-api`, which manages Tableau resources rather than rendering them, and it embeds `kt:tableau-pulse` metrics through its Pulse component.[^s3]

## Sources

[^s1]: Tableau, "Tableau Embedding API v3". https://help.tableau.com/current/api/embedding_api/en-us/index.html (accessed 2026-12-23)
[^s2]: Tableau, "Upgrade from Tableau JavaScript API v1 and v2". https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_migration_guide.html (accessed 2026-12-23)
[^s3]: Tableau, "Release Notes for the Tableau Embedding API". https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_release_notes.html (accessed 2026-12-23)
[^s4]: Tableau, "Embed Tableau Views into Salesforce". https://help.tableau.com/current/pro/desktop/en-us/embed_ex_lwc.htm (accessed 2026-12-23)
[^s5]: Tableau, "Configure Tableau Lightning Web Components and Single Sign-On (SSO) with Token Authentication". https://help.tableau.com/current/online/en-us/lwc_seamless_auth.htm (accessed 2026-12-23)
[^s6]: Salesforce Developers Blog, "Tableau Insights Delivered Directly to Salesforce with Dynamic Data Security". https://developer.salesforce.com/blogs/2024/07/tableau-insights-delivered-directly-to-salesforce-with-dynamic-data-security (accessed 2026-12-23)
