---
id: kt:federated-search
type: Feature
title: Federated Search
aliases: [Salesforce Federated Search, Federated Search API, Federated Search connector, "Federated Search: OpenSearch"]
domain: integration
summary: >-
  A Salesforce search feature that sends a user's global search to an external, OpenSearch-compliant search provider
  and shows the returned hits on the Salesforce search results page as external object records, so documents in
  outside repositories can be found without copying them into the org.
release: "Winter '27"
status: current
broader: [kt:data-virtualization]
related: [kt:search-strategy, kt:sosl, kt:search-layouts, kt:first-generation-managed-packages]
relations:
  - {predicate: dependsOn, object: kt:external-objects}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: alternativeTo, object: kt:salesforce-connect}
sources:
  - id: s1
    title: "Federated Search Developer Guide: Introduction"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-intro.html
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Federated Search Developer Guide: Constraints"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-constraints.html
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Federated Search Developer Guide: Salesforce Extensions"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-extensions.html
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "Federated Search Developer Guide: Request: URL Template Parameters"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-url-template-parameters.html
    type: official-docs
    accessed: 2026-12-31
  - id: s5
    title: "Federated Search Developer Guide: Response: Elements"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-atom-elements.html
    type: official-docs
    accessed: 2026-12-31
  - id: s6
    title: "Federated Search for Salesforce ISVs"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2017/08/federated-search-for-salesforce-isvs
    type: official-blog
    accessed: 2026-12-31
created: 2026-12-31
---

# Federated Search

Federated Search lets users query outside data repositories from the Salesforce global search box and see the hits without leaving the Salesforce interface.[^s6] A Salesforce-side federated search connector calls an external search provider through the Federated Search API, and the provider's answers are shown on the normal search results page.[^s1][^s6] The blog post that announced it to ISVs says it works in both Lightning Experience and Salesforce Classic.[^s6]

## How it works

The API follows the OpenSearch specification, plus optional Salesforce extensions, so any OpenSearch client can query a compliant provider at the same endpoint.[^s1] The connector sends a UTF-8 HTTPS GET to the provider's endpoint. If the connection uses OAuth, the token travels as a bearer token in the Authorization header.[^s1] The provider replies with an Atom or RSS feed.[^s1]

The provider describes itself in an OpenSearchDescription document. That document must contain exactly one `<Url>` of type Atom or RSS with `rel="results"`, and API version 1 supports only the GET method.[^s2] The connector fills URL template parameters such as `{searchTerms}`, `{count}` and `{startIndex}`. It can also pass Salesforce values: user ID, login, email, org ID, a record type, and a sort field and direction.[^s4] User identity is not sent on anonymous connections. A bearer token authorizes the call but does not identify the user.[^s4]

The Salesforce extensions (namespace `http://salesforce.com/2016/federatedsearch/1.0`) let a provider declare record types with typed custom fields such as string, number, currency, email, URL, phone and date. They also let it cap paging with `sfdc:maxCount` and `sfdc:maxTotalResult`.[^s3] Without declared record types, results are untyped and carry only standard OpenSearch fields.[^s3]

## Setup in the org

An admin defines an external data source of type "Federated Search: OpenSearch" and enters the OpenSearchDescription URL, a connection timeout, an identity type and an authentication protocol. The admin then clicks Validate and Sync.[^s6] Syncing creates an external object, and its search and page layouts can be edited like those of a standard object to control what the results show.[^s6]

## Limits and gotchas (Winter '27)

- **Response time.** Providers should answer in under 1 second. After a maximum of 120 seconds Salesforce shows a timeout, and admins can adjust the delay on the external data source.[^s1]
- **Trusted certificates only.** The org trusts the provider host only if a root certificate authority signed its certificate.[^s1]
- **No SOSL.** `{searchTerms}` carries the user's terms, and a SOSL clause isn't supported.[^s4]
- **Truncated fields.** Entry titles are cut at 255 characters, and summary or content at 500.[^s5]
- **Skipped entries.** An entry is skipped if its ID is longer than 255 characters or its link is longer than 1,000.[^s5]
- **Custom field limits.** Each field type has its own length limit: string 255, longstring 500, number 20 and URL 1,000. A field that is too long is dropped.[^s5]
- **Name rules.** Record type names can be up to 80 characters, and field names up to 40. Names are case-sensitive and must be unique.[^s3]

## When to use it (and when not)

Use it when users need to *find* documents that live in another system, such as a wiki, a file store or a product catalog, and the content should stay there.[^s6] Salesforce says to use the API only if your company doesn't already have a search provider. Existing providers are the faster route, and building your own compliant endpoint is the alternative.[^s1] If users need to report on, relate or edit the outside records rather than just search them, Salesforce Connect's external objects are the better fit. Federated Search returns ranked document hits, not a live table. If no OpenSearch endpoint exists, the ISV post shows a workaround: wrap another search service in an OpenSearch description file.[^s6]

## Connections

Federated Search is a form of **data virtualization**: hits are fetched at query time and never stored.[^s1] It **depends on external objects**, because syncing the data source creates one and results appear as its records.[^s6] It can **depend on OAuth 2.0** for bearer-token access to the provider.[^s1][^s4] It is an **alternative to Salesforce Connect** when search alone is enough. It belongs in an org's **search strategy** next to **SOSL**, which it does not accept as query syntax,[^s4] and **search layouts** shape how its results are shown.[^s6] ISVs can ship a provider integration in a **managed package**, since adding the external object also brings in its data source, fields and layouts.[^s6]

## Sources

[^s1]: Salesforce Developers, "Federated Search Developer Guide: Introduction". https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-intro.html (accessed 2026-12-31)
[^s2]: Salesforce Developers, "Federated Search Developer Guide: Constraints". https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-constraints.html (accessed 2026-12-31)
[^s3]: Salesforce Developers, "Federated Search Developer Guide: Salesforce Extensions". https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-extensions.html (accessed 2026-12-31)
[^s4]: Salesforce Developers, "Federated Search Developer Guide: Request: URL Template Parameters". https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-url-template-parameters.html (accessed 2026-12-31)
[^s5]: Salesforce Developers, "Federated Search Developer Guide: Response: Elements". https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-atom-elements.html (accessed 2026-12-31)
[^s6]: Salesforce Developers Blog, "Federated Search for Salesforce ISVs" (2017). https://developer.salesforce.com/blogs/2017/08/federated-search-for-salesforce-isvs (accessed 2026-12-31)
