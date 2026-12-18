---
id: kt:fiscal-years
type: Feature
title: Fiscal Years
aliases: [fiscal year settings, custom fiscal years, standard fiscal year, FiscalYearSettings, Period object, fiscal periods]
domain: data-model
summary: >-
  The org-level setting that defines how Salesforce divides time into fiscal years, quarters and periods, either as a
  standard Gregorian-based year with a chosen start month or as custom fiscal years, stored in the FiscalYearSettings
  and Period objects and used by reporting, forecasting, SOQL and CRM Analytics.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:date-and-date-time-fields, kt:reports-and-dashboards, kt:sql-for-crm-analytics]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:collaborative-forecasts}
  - {predicate: consumedBy, object: kt:crm-analytics}
sources:
  - id: s1
    title: "Customize Company-Wide Org Settings: Configure Regional Settings (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/company_wide_org_settings/org_settings_regional
    type: official-learning
    accessed: 2026-12-18
  - id: s2
    title: "FiscalYearSettings — Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-fiscalyearsettings.html
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Period — Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-period.html
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "Date Formats and Date Literals in WHERE — SOQL and SOSL Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_dateformats.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s5
    title: "Date Functions — SOQL and SOSL Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_date_functions.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s6
    title: "Group by a Custom Fiscal Year — CRM Analytics SAQL Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/bi-dev-guide-saql/guide/bi-saql-cfy.html
    type: official-docs
    accessed: 2026-12-18
created: 2026-12-18
---

# Fiscal Years

**Fiscal years** in Salesforce define how an org's calendar is cut into the years, quarters and periods that reports and forecasts roll up to. It is one of the company-wide settings an admin reviews at setup: Trailhead lists it as used in reporting and forecasting, with a default of a standard year that starts in January.[^s1] An org that closes its books on another cycle either keeps a **standard fiscal year** and moves the start month, or defines **custom fiscal years** whose periods do not follow the Gregorian months.[^s1][^s2]

## How it works

The setting lives in Setup under **Fiscal Year**. Trailhead's walkthrough changes the start month to July and saves; it also notes that admins can choose whether the year is named by its starting or ending month, or build a fully custom year.[^s1]

Under the hood, each fiscal year is a record of the **FiscalYearSettings** standard object, which Salesforce describes as the settings for a custom or standard fiscal year. It records whether the year is a standard calendar year or a custom one, its start and end dates, and naming choices such as the prefix and numbering scheme for periods and quarters (a "Q" prefix yields labels like "Q4") and the day each week starts.[^s2] Its child object, **Period**, holds the individual months, quarters, weeks or the year itself, each with a start and end date, a flag showing whether it is tied to Salesforce Forecasting, and a full display label such as "September FY 2016".[^s3] Both objects date from API version 7.0 and are read-only through the API: the supported calls are describe, query, retrieve, getUpdated and getDeleted.[^s2][^s3]

## Querying fiscal time

SOQL offers fiscal date literals for filters, including `THIS_FISCAL_QUARTER`, `LAST_FISCAL_YEAR`, `NEXT_N_FISCAL_QUARTERS:n` and `N_FISCAL_YEARS_AGO:n`, whose ranges come from the Fiscal Year page in Setup.[^s4] The SOQL reference says custom fiscal years must be defined before these literals are used, that a range falling outside a defined fiscal year returns an invalid date error, and that fiscal literals are not supported in mobile custom views.[^s4]

The fiscal date functions `FISCAL_MONTH()`, `FISCAL_QUARTER()` and `FISCAL_YEAR()` return numbers relative to the org's fiscal start; with a March start, March is fiscal month 1 and February is 12. Each function is unsupported once custom fiscal years are enabled.[^s5] A date function also can't be compared with a date literal in the same filter.[^s5]

## Limits and gotchas

- With custom fiscal years on, the SOQL fiscal date functions stop working, so code or reports relying on them need another approach.[^s5]
- Fiscal date literals return an invalid date error for ranges beyond the defined fiscal years, so define future years ahead of need.[^s4]
- Since Spring '20, FiscalYearSettings is limited to partner and standard users and Period to Chatter Free and standard users.[^s2][^s3]
- In API version 36.0 and earlier a query on Period returns nothing; from 37.0 it returns period records, so old integrations may see empty results.[^s3]
- CRM Analytics can't use custom fiscal year data with the `fill` or `timeseries` statements, and returns no data for dates outside an inherited fiscal year.[^s6]

## When to use it (and when not)

Keep the standard fiscal year, with an adjusted start month, when the business's quarters follow calendar months; it keeps SOQL fiscal functions available and needs no yearly maintenance.[^s1][^s5] Choose custom fiscal years only when periods genuinely differ from calendar months, such as week-based retail calendars, and plan for defining each new year and for the query limits above.[^s2][^s4][^s5]

## Connections

Fiscal years are stored as **standard objects** (FiscalYearSettings and Period) and read with **SOQL** through fiscal literals and functions.[^s2][^s3][^s4] They shape how **date and date/time fields** are grouped in **reports and dashboards** and how **Collaborative Forecasts** periods are laid out, since Period records flag the forecast periods.[^s1][^s3] **CRM Analytics** inherits custom fiscal years: it adds fields with a `_Fiscal` suffix that become usable after a dataflow runs, which matters when writing SAQL or **SQL for CRM Analytics**.[^s6]

## Sources

[^s1]: Salesforce Trailhead, "Customize Company-Wide Org Settings: Configure Regional Settings". https://trailhead.salesforce.com/content/learn/modules/company_wide_org_settings/org_settings_regional (accessed 2026-12-18)
[^s2]: Salesforce Developers, "FiscalYearSettings — Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-fiscalyearsettings.html (accessed 2026-12-18)
[^s3]: Salesforce Developers, "Period — Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-period.html (accessed 2026-12-18)
[^s4]: Salesforce Developers, "Date Formats and Date Literals in WHERE — SOQL and SOSL Reference". https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_dateformats.htm (accessed 2026-12-18)
[^s5]: Salesforce Developers, "Date Functions — SOQL and SOSL Reference". https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_date_functions.htm (accessed 2026-12-18)
[^s6]: Salesforce Developers, "Group by a Custom Fiscal Year — CRM Analytics SAQL Developer Guide". https://developer.salesforce.com/docs/analytics/bi-dev-guide-saql/guide/bi-saql-cfy.html (accessed 2026-12-18)
