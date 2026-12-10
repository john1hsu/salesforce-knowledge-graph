---
id: kt:contracts
type: StandardObject
title: Contracts
aliases: [Contract object, Salesforce Contract, contract activation, ContractStatus, Contract Status Category]
domain: data-model
summary: >-
  The standard Contract object records a business agreement with an account: a start date and term in months drive a
  calculated end date, a status picklist rolls up to the Draft, In Approval and Activated categories, and an activated
  contract can't be deleted or moved back out of activation through the API.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:sales-cloud]
related: [kt:orders, kt:quotes-and-quote-line-items, kt:approval-processes, kt:salesforce-contracts]
relations:
  - {predicate: dependsOn, object: kt:price-books}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: consumedBy, object: kt:salesforce-cpq}
sources:
  - id: s1
    title: "Contract | Object Reference for Salesforce and Lightning Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.228.0.object_reference.meta/object_reference/sforce_api_objects_contract.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "ContractStatus | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contractstatus.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "ContractSettings | Metadata API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_contractsettings.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Manage Products, Prices, Quotes, and Orders: Create Orders with Products"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-order-with-products
    type: official-learning
    accessed: 2026-12-10
  - id: s5
    title: "Create Orders, Contracts, and Assets with Salesforce CPQ"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/simplify-home-security-subscription-renewals/generate-orders-assets-contracts-subscriptions
    type: official-learning
    accessed: 2026-12-10
  - id: s6
    title: "Salesforce Contracts Foundations: Dive into Salesforce Contracts Capabilities"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-contracts-foundations/dive-into-salesforce-contracts-capabilities
    type: official-learning
    accessed: 2026-12-10
created: 2026-12-10
---

# Contracts

The **Contract** standard object represents a business agreement tied to an account. `AccountId` is required when a contract is created, and the object supports the usual create, update, delete, upsert, query, search and undelete calls.[^s1] Contracts are the lightweight, built-in way to record that an agreement exists, when it starts and ends, who signed it, and where it is in its approval life cycle.[^s1]

## How it works

A contract's dates come from two inputs. `StartDate` is entered by the user, `ContractTerm` is an integer number of months, and `EndDate` is read-only because Salesforce derives it by adding the term to the start date.[^s1] In the Metadata API, the org-wide `ContractSettings` type (a single `Contract.settings` file, available since API version 27.0) holds the contract preferences, including whether end dates are calculated automatically and whether account and contract owners get an email when a contract expires.[^s3] On each record, `OwnerExpirationNotice` lets the owner choose to be reminded 15, 30, 45, 60, 90 or 120 days before the end date.[^s1]

Signature and pricing details live on the record too. `CompanySignedId` points to the internal user who signed, `CustomerSignedId` points to the customer contact who signed, `Pricebook2Id` can reference an optional price book, and `SpecialTerms` holds free-text terms.[^s1] `ActivatedDate` and `ActivatedById` record when and by whom the contract was activated.[^s1]

### Status and status categories

The `Status` field is an admin-defined picklist, but every value maps to a **status category** stored in `StatusCode`. Through the API a contract can be in the Draft, InApproval or Activated category; Terminated and Expired categories exist but can't be set through the API.[^s1][^s2] The picklist values themselves are `ContractStatus` records, each with a label, default flag, sort order and category, so an org can have several Activated values such as stages of fulfilment.[^s1][^s2] Code that needs to know whether a contract is active should check the category, not a specific label.[^s2]

## Limits and gotchas

- Contracts must be created in a non-activated status; activation is a separate update that sets `Status` to an Activated value.[^s1]
- When activating, `Status` is the only field you may change in that update, so field edits must happen first.[^s1]
- Once activated, the status can't be moved back through the API; only Draft and In Approval contracts can move between each other there.[^s1]
- Draft and In Approval contracts can be deleted, but an activated contract can't be deleted.[^s1]
- `EndDate` can't be written directly; change `StartDate` or `ContractTerm` instead.[^s1]

## When to use it (and when not)

Use the standard object when the business needs to record agreements, their terms and their renewal dates against accounts, and to tie fulfilment to them. In the Trailhead orders project, an order needs a contract number, so the contract is created first and then chosen on the new order.[^s4] Revenue processes often generate contracts rather than keying them: in Salesforce CPQ, checking **Contracted** on an order creates the contract and its subscription records, which carry products, quantities and dates, and the contract is then activated.[^s5]

When legal teams need authoring and negotiation, the **Salesforce Contracts** product goes further, adding template-based document generation, a clause library, Word and DocuSign integration, contract types with their own state models, version management and obligation tracking across authoring, negotiation, approval, signature and activation.[^s6] The plain Contract object is the record; Salesforce Contracts is the lifecycle tool built around agreements.[^s6]

## Connections

A contract is one of the **standard objects** (`kt:standard-objects`) used by **Sales Cloud** (`kt:sales-cloud`), and it is the parent that **orders** (`kt:orders`) reference.[^s1][^s4] It **depends on** `kt:price-books` when a price book is set on the contract.[^s1] Its preferences are **configured via** the `kt:metadata-api` through `ContractSettings`.[^s3] **Salesforce CPQ** (`kt:salesforce-cpq`) **consumes** the object, generating contracts from orders, and quotes (`kt:quotes-and-quote-line-items`) usually precede those orders.[^s5] The In Approval category pairs with `kt:approval-processes`, and `kt:salesforce-contracts` is the lifecycle product layered on top.[^s2][^s6]

## Sources

[^s1]: Salesforce Developers, "Contract | Object Reference for Salesforce and Lightning Platform". https://developer.salesforce.com/docs/atlas.en-us.228.0.object_reference.meta/object_reference/sforce_api_objects_contract.htm (accessed 2026-12-10)
[^s2]: Salesforce Developers, "ContractStatus | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contractstatus.htm (accessed 2026-12-10)
[^s3]: Salesforce Developers, "ContractSettings | Metadata API Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_contractsettings.htm (accessed 2026-12-10)
[^s4]: Trailhead, "Manage Products, Prices, Quotes, and Orders: Create Orders with Products". https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-order-with-products (accessed 2026-12-10)
[^s5]: Trailhead, "Create Orders, Contracts, and Assets with Salesforce CPQ". https://trailhead.salesforce.com/content/learn/projects/simplify-home-security-subscription-renewals/generate-orders-assets-contracts-subscriptions (accessed 2026-12-10)
[^s6]: Trailhead, "Salesforce Contracts Foundations: Dive into Salesforce Contracts Capabilities". https://trailhead.salesforce.com/content/learn/modules/salesforce-contracts-foundations/dive-into-salesforce-contracts-capabilities (accessed 2026-12-10)
