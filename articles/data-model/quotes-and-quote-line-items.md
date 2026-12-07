---
id: kt:quotes-and-quote-line-items
type: StandardObject
title: Quotes and Quote Line Items
aliases: [Salesforce Quotes, Quote object, QuoteLineItem, quote line item, quote syncing, synced quote]
domain: data-model
summary: >-
  The standard Sales Cloud objects for proposing prices to a customer: a Quote is a child of an opportunity that
  holds proposed prices, and each QuoteLineItem prices one product from the quote's price book; one quote per
  opportunity can be synced back to the opportunity's products, and quotes can be emailed as PDFs.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:sales-cloud]
related: [kt:opportunity-products, kt:roll-up-summary-field, kt:approval-processes]
relations:
  - {predicate: dependsOn, object: kt:price-books}
  - {predicate: dependsOn, object: kt:multiple-currencies}
  - {predicate: alternativeTo, object: kt:salesforce-cpq}
sources:
  - id: s1
    title: "Quote | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_quote.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "QuoteLineItem | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_quotelineitem.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "Manage Products, Prices, Quotes, and Orders: Create Multiple Quotes"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-multiple-quotes
    type: official-learning
    accessed: 2026-12-07
  - id: s4
    title: "Sync Quotes and Opportunities"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.quotes_synch.htm&type=5
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Considerations for Creating and Managing Quotes and Quote Line Items"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.quotes_considerations_for_creating.htm&type=5
    type: official-docs
    accessed: 2026-12-07
  - id: s6
    title: "Set Up Quotes"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=quotes_enable.htm
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# Quotes and Quote Line Items

**Quotes** are the Sales Cloud records a rep uses to show a customer proposed prices for products and services. The `Quote` object sits on a master-detail relationship to `Opportunity`, can be synced with that opportunity, and can be emailed to the customer as a PDF.[^s1] Each priced product on a quote is a `QuoteLineItem`, which is the detail side of a master-detail relationship to `Quote` and points to a `PricebookEntry` in the quote's price book.[^s2] Both objects have been in the API since version 17.0.[^s1][^s2]

## Setting it up

Quotes are available in Professional, Enterprise, Unlimited, Performance and Developer editions, and an admin with Customize Application enables them in Setup under Quote Settings.[^s6] The same page offers an optional setting to create quotes without a related opportunity, and lets the admin add the Quotes related list to the standard opportunity layout or append it to users' customized layouts.[^s6] With that option on, the `QuoteAccount` field links such a quote to an account instead.[^s1] Turning quotes off later is blocked while formulas, triggers, workflow rules or approval processes reference quote objects, or while any quote is still synced.[^s6]

## How it works

A rep creates a quote from an opportunity; using New Quote from the Quotes related list copies the opportunity's products onto the new quote as line items.[^s5] Price books, products and list prices on the opportunity must be active first.[^s5] A line item can exist only when its quote has a `Pricebook2` and the product is in that book, and the API checks for a matching entry on every insert or update.[^s2] Each line carries a required `Quantity` and `UnitPrice`, a read-only `ListPrice` copied from the price book entry, a percentage `Discount` from 0 to 100, and a `SortOrder` that controls the order in the related list and the PDF.[^s2] The quote's `Status` picklist ships with values running from Draft through Needs Review, Approved and Presented to Accepted or Denied, which suits an approval process.[^s1]

**Syncing** links a quote to its opportunity so that edits on one show up on the other.[^s4] An opportunity can have many quotes, but only one is synced at a time; starting sync on another quote ends sync on the previous one.[^s3][^s4] The opportunity's Amount maps to the quote's total price and its price book to the quote's price book, while line items sync quantity, sales price, service date and discount with the matching opportunity products.[^s4] Adding a line to a synced quote copies it to the opportunity's products, and deleting a synced quote line deletes the matching opportunity product.[^s5]

## Limits and gotchas

- Custom fields are not synced between quotes and opportunities, so they need automation or a managed tool.[^s4][^s5]
- `GrandTotal` can't be referenced in a custom formula field; Salesforce suggests a roll-up or calculation on the line items instead.[^s1]
- The UI sorts at most 200 quote lines; beyond that, set `SortOrder` through the API.[^s5]
- A quote created through the API does not copy opportunity lines onto the quote, and custom buttons or quick actions don't either.[^s5]
- Default product schedules aren't created when a line is added to a quote, and a discounted line's Discount field can't be edited when its product has a default schedule.[^s5]
- Under multicurrency, a line item's `CurrencyIsoCode` always matches its parent quote and can't be changed.[^s2]
- Lines with a revenue schedule ignore updates to the total price, and lines with a quantity schedule ignore updates to quantity; the API skips these updates without an error.[^s2]

## When to use it (and when not)

Standard quotes fit teams that need a few priced versions of a deal, a customer-ready PDF and a sync back to the pipeline, as in the Trailhead project that compares two panel configurations and saves a PDF to the quote.[^s3] When pricing needs bundles, configuration rules or subscription terms, the extra fields on `QuoteLineItem` only appear with Subscription Management or Revenue Cloud, which signals that a dedicated quoting product is the better fit.[^s2]

## Connections

Quotes are **standard objects** (`kt:standard-objects`) in **Sales Cloud** (`kt:sales-cloud`).[^s1] They **depend on** `kt:price-books`, because every line must reference an entry in the quote's book, and on `kt:multiple-currencies` when an org prices in several currencies.[^s2] Syncing ties them to `kt:opportunity-products`.[^s4] The GrandTotal formula limit points designers to a `kt:roll-up-summary-field` on the lines, and the Status picklist pairs naturally with `kt:approval-processes`.[^s1] `kt:salesforce-cpq` is the **alternative** when pricing needs configuration and rules beyond list price and discount.

## Sources

[^s1]: Salesforce Developers, "Quote | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_quote.htm (accessed 2026-12-07)
[^s2]: Salesforce Developers, "QuoteLineItem | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_quotelineitem.htm (accessed 2026-12-07)
[^s3]: Trailhead, "Manage Products, Prices, Quotes, and Orders: Create Multiple Quotes". https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-multiple-quotes (accessed 2026-12-07)
[^s4]: Salesforce Help, "Sync Quotes and Opportunities". https://help.salesforce.com/s/articleView?language=en_US&id=sales.quotes_synch.htm&type=5 (accessed 2026-12-07)
[^s5]: Salesforce Help, "Considerations for Creating and Managing Quotes and Quote Line Items". https://help.salesforce.com/s/articleView?language=en_US&id=sales.quotes_considerations_for_creating.htm&type=5 (accessed 2026-12-07)
[^s6]: Salesforce Help, "Set Up Quotes". https://help.salesforce.com/apex/HTViewHelpDoc?id=quotes_enable.htm (accessed 2026-12-07)
