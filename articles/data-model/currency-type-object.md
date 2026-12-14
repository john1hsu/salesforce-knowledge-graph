---
id: kt:currency-type-object
type: StandardObject
title: CurrencyType Object
aliases: [CurrencyType, CurrencyType sObject, currency type standard object]
domain: data-model
summary: >-
  The standard object that stores one record per currency in a multicurrency Salesforce org, holding its ISO code,
  conversion rate against the corporate currency, decimal places and active/corporate flags; it can be read and
  written through the APIs but not through Apex DML.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:multiple-currencies]
related: [kt:soql, kt:soap-api, kt:rest-api, kt:number-currency-and-percent-fields, kt:opportunity-products]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: dependsOn, object: kt:apex-dml}
sources:
  - id: s1
    title: "Object Reference: CurrencyType"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_currencytype.htm
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "sObjects That Don't Support DML Operations (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-dml-non-dml-objects.html
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "Querying Currency Fields in Multicurrency Orgs (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-querying-currency-fields.html
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "Company-Wide Org Settings: Configure Multiple Currencies"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/company_wide_org_settings/org_settings_currency
    type: official-learning
    accessed: 2026-12-14
  - id: s5
    title: "Prepare Your Salesforce Org for Users: Update the Exchange Rate"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/update-the-exchange-rate
    type: official-learning
    accessed: 2026-12-14
created: 2026-12-14
---

# CurrencyType Object

**CurrencyType** is the standard object behind a multicurrency org's currency list. Each record represents one currency the org uses, and the object only exists once multiple currencies have been enabled; single-currency orgs don't have it at all.[^s1] It is the data that the Manage Currencies page in Setup edits, which makes it the integration point for anyone who wants to keep exchange rates current from an external feed rather than by hand.[^s1][^s4]

## Fields and supported calls

A CurrencyType record carries five business fields:[^s1]

- `IsoCode`: a restricted picklist holding the three-letter ISO 4217 code; it is required and must be unique in the org.[^s1]
- `ConversionRate`: required; the rate of this currency against the corporate currency.[^s1]
- `DecimalPlaces`: required; digits to the right of the decimal point, for example 0 for yen and 2 for US dollars.[^s1]
- `IsActive`: defaults to false; inactive currencies are hidden from currency picklists in the UI.[^s1]
- `IsCorporate`: marks the corporate currency against which every other rate is expressed.[^s1]

The API supports `create()`, `update()`, `query()`, `retrieve()`, `search()`, `getUpdated()` and `describeSObjects()`. There is no delete: a client application can't remove a currency record, and editing one needs the Customize Application permission.[^s1] The "CUC" picklist value is no longer available from API version 65.0.[^s1]

## Reading rates

Most code never queries CurrencyType for conversion, because SOQL does it for you. `convertCurrency()` in a SELECT clause converts a currency field into the running user's currency, and `FORMAT()` renders it in the user's locale.[^s3] Without Advanced Currency Management, conversion uses the most recently entered rate; with it, dated rates apply to opportunities, opportunity line items and opportunity history, matched by a date such as the Close Date.[^s3] That matters for integrations: a CurrencyType rate is a single "current" value, while dated rates for opportunities live in a separate store managed through Manage Dated Exchange Rates.[^s3][^s5]

Querying CurrencyType directly is still useful, for example to list the org's active currencies by `IsActive` or to check that an incoming `IsoCode` exists, since the object supports query and retrieve calls.[^s1]

## Limits and gotchas

- **No Apex DML.** The Apex Developer Guide lists CurrencyType (and DatedConversionRate) among sObjects that can be queried but not inserted or updated with DML.[^s2] Rate-update jobs written on-platform must therefore write rates through the API instead, typically from an external client.[^s2][^s1]
- **Send every field on update.** Because `IsActive` defaults to false whenever it is omitted on insert or update, a partial update can silently deactivate a live currency. The object reference advises supplying all fields.[^s1]
- **Corporate currency is sticky.** A corporate currency set in the UI can't be unset through the API, and choosing a new corporate currency makes Salesforce recompute every conversion rate against it.[^s1] The corporate currency itself can't be deactivated.[^s4]
- **History isn't kept.** Without ACM, rates are static, earlier rates aren't stored, and all amounts convert at the current rate.[^s4]
- **WHERE and aggregates.** `convertCurrency()` can't be used in a WHERE clause or ORDER BY, or on aggregate results; filter with ISO-prefixed literals such as `Amount > USD5000` instead, and expect GROUP BY aggregates in the org's default currency.[^s3]
- **Deactivation side effects.** Deactivating a currency that is a user's personal currency resets that user to the corporate currency.[^s4]

## When to use it

Use the object when exchange rates should come from a treasury system or market-data feed on a schedule: an external job (middleware or another API client) reads the source and updates `ConversionRate` on each record, sending the full field set.[^s1][^s2] For orgs that need closed opportunities to keep historic rates, enable Advanced Currency Management and load dated rates instead, since editing CurrencyType alone reconverts everything.[^s4][^s5] For simple display conversion inside queries, rely on `convertCurrency()` rather than doing arithmetic against CurrencyType in Apex.[^s3]

## Connections

CurrencyType is one of the **standard objects** and the storage layer of **multiple currencies**: the feature decides which records carry a currency, and this object supplies the rates.[^s1][^s4] It is read with **SOQL**, whose `convertCurrency()` applies the rates for the user, and written only through the **SOAP API** or **REST API**, because **Apex DML** is not supported on it.[^s2][^s3] Its rates convert **currency fields** throughout the org, while dated rates govern **opportunity products** and opportunities when ACM is on.[^s3][^s5]

## Sources
[^s1]: Salesforce Developers, "Object Reference: CurrencyType". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_currencytype.htm (accessed 2026-12-14)
[^s2]: Salesforce Developers, "sObjects That Don't Support DML Operations". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-dml-non-dml-objects.html (accessed 2026-12-14)
[^s3]: Salesforce Developers, "Querying Currency Fields in Multicurrency Orgs". https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-querying-currency-fields.html (accessed 2026-12-14)
[^s4]: Trailhead, "Company-Wide Org Settings: Configure Multiple Currencies". https://trailhead.salesforce.com/content/learn/modules/company_wide_org_settings/org_settings_currency (accessed 2026-12-14)
[^s5]: Trailhead, "Prepare Your Salesforce Org for Users: Update the Exchange Rate". https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/update-the-exchange-rate (accessed 2026-12-14)
