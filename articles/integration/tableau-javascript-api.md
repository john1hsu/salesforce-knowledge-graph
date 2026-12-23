---
id: kt:tableau-javascript-api
type: API
title: Tableau JavaScript API
aliases: [Tableau JavaScript API v2, Tableau JS API, JavaScript API v1 and v2, tableau-2.min.js, tableau.Viz]
domain: integration
summary: >-
  Tableau's original JavaScript library (v1/v2) for embedding interactive Tableau views in web pages through a
  tableau.Viz object in a placeholder div, with promise-based methods for filters, marks, parameters and exports;
  deprecated since February 2024 (Tableau 2024.1) in favor of the Tableau Embedding API v3.
release: "Winter '27"
status: deprecated
broader: [kt:tableau]
related: [kt:tableau-embedding-api, kt:tableau-rest-api, kt:lightning-web-components, kt:content-security-policy]
relations:
  - {predicate: replacedBy, object: kt:tableau-embedding-api}
sources:
  - id: s1
    title: "Tableau JavaScript API"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Initialize the API (Tableau JavaScript API Concepts)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api_concepts_initializing.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Access the API (Tableau JavaScript API Concepts)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api_concepts_get_API.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "What's New in the JavaScript API"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api_whats_new.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Upgrade from Tableau JavaScript API v1 and v2"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_migration_guide.html
    type: official-docs
    accessed: 2026-12-23
  - id: s6
    title: "API Reference (Tableau JavaScript API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api_ref.htm
    type: official-docs
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau JavaScript API

The Tableau JavaScript API is the older client-side library for putting interactive Tableau views inside a web page or
application. It can show views from Tableau Server, Tableau Cloud and Tableau Public, drive filters from the host
page's own HTML controls, select marks, react to events, and open export dialogs for images and PDFs.[^s1] Every page
of its documentation now carries a banner saying the API has been deprecated since February 2024, with the Tableau
Embedding API v3 named as the replacement.[^s1][^s4] Architects meet it mainly in existing portals, intranets and
custom components that still embed Tableau the "v2 way" and need a migration plan.

## How it works

There is no package to install. A page loads the library straight from the Tableau server it embeds from, using a
script path of the form `/javascripts/api/tableau-<version>.min.js`. Tableau Cloud and Tableau Public serve it from
their own hosts in the same way.[^s3] The API works with Tableau Server 10.5 and later. On Tableau Server 9.1 and
later, a link that names only the major version (`tableau-2.min.js`) returns the latest minor version.[^s3] The last
listed release is `tableau-2.9.1.min.js`, shipped with Tableau 2022.1 as a bug-fix update. Earlier 2.x releases added
dashboard filtering (2.7.0), a download dialog (2.8.0) and custom context menus (2.9.0).[^s3][^s4]

The only way into the API is to create a `Viz` object: `new tableau.Viz(placeholderDiv, url, options)`, where the
placeholder is a `div` on the page and the URL is the view's address on the server.[^s2] Options such as `hideTabs`,
`hideToolbar`, `width`, `height` and `instanceIdToClone` shape the embed. The `onFirstInteractive` callback fires once
the view is ready, and the docs warn that the Viz object's state is not valid before then.[^s2][^s6] Under the hood a
Viz wraps an iframe, and `VizManager` tracks every Viz on the page.[^s6]

From a Viz, code reaches the `Workbook`, its sheets, dashboards and parameters. Methods that end in `Async` return
Promises/A-style promises for filtering, mark selection, parameter changes and data reads.[^s6] The Viz itself offers
`refreshDataAsync`, `revertAllAsync`, undo and redo, export dialogs for PDF, image, PowerPoint and crosstab, and a
`dispose` call that removes the embed and restores the page.[^s6] Listeners attach through `addEventListener` with
`TableauEventName` values such as `MARKS_SELECTION`, `FILTER_CHANGE`, `PARAMETER_VALUE_CHANGE` and `TAB_SWITCH`.[^s2][^s6]

## Limits and gotchas

- **Deprecated, with retirement to come.** Tableau says v1 and v2 were deprecated with Tableau 2024.1 and will eventually be retired, staying available until the last compatible Tableau version reaches end of life.[^s5]
- **Filters at load go in the URL.** In v2, filters applied at load time were added to the view URL, which has a 2,048-character limit. v3 moves them into child elements such as `<viz-filter>`.[^s5]
- **Data-read methods changed.** `getUnderlyingDataAsync` was deprecated in 2.5.0 (Tableau 2020.2) because it could fail with more than one logical table. `getUnderlyingTablesAsync` and `getUnderlyingTableDataAsync` replace it.[^s4]
- **URL format matters.** A view URL that includes `#/` triggers an X-Frame-Options SAMEORIGIN error; remove the `#` from the path.[^s2]
- **Embed code generated by Tableau has moved on.** Tableau 2022.3 and later, and current Tableau Cloud, generate v3 embed code. Tableau Public still uses the v1 `viz_v1.js` script.[^s5]

## Migrating to the Embedding API v3

The migration guide maps v2 code to v3. The `tableau.Viz` constructor becomes a `<tableau-viz>` web component or a
`TableauViz` object appended to the page. Constructor options become attributes such as `hide-tabs` and `toolbar`.
The library loads as an ES6 module (`type="module"`), for example from Tableau's embedding CDN.[^s5] Most async
methods keep their names, including `applyFilterAsync`, `selectMarksByValueAsync` and `changeParameterValueAsync`.
Collections become native arrays, so `.get()` lookups turn into `.find()`.[^s5] Event handlers can be set as element
attributes, and `getSummaryDataReaderAsync` replaces `getSummaryDataAsync` for large worksheets.[^s5] In practice, a
migration starts by finding every page or component that loads a `tableau-2` script from a Tableau host, then
rebuilding those embeds on v3.[^s3][^s5]

## Connections

This API sits under `kt:tableau` and is **replaced by** `kt:tableau-embedding-api`, its v3 successor and the target of
any migration.[^s1][^s5] It is **related** to `kt:tableau-rest-api`, which manages Tableau server content rather than
rendering views in a page. It is related to `kt:lightning-web-components` and `kt:content-security-policy` because
an embed loads a script and an iframe from the Tableau host, so custom components that embed views must allow both.[^s2][^s3][^s6]

## Sources

[^s1]: Tableau, "Tableau JavaScript API". https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api.htm (accessed 2026-12-23)
[^s2]: Tableau, "Initialize the API". https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api_concepts_initializing.htm (accessed 2026-12-23)
[^s3]: Tableau, "Access the API". https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api_concepts_get_API.htm (accessed 2026-12-23)
[^s4]: Tableau, "What's New in the JavaScript API". https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api_whats_new.htm (accessed 2026-12-23)
[^s5]: Tableau, "Upgrade from Tableau JavaScript API v1 and v2". https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_migration_guide.html (accessed 2026-12-23)
[^s6]: Tableau, "API Reference". https://help.tableau.com/current/api/js_api/en-us/JavaScriptAPI/js_api_ref.htm (accessed 2026-12-23)
