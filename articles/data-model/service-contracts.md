---
id: kt:service-contracts
type: StandardObject
title: Service Contracts
aliases: [ServiceContract, Service Contract object, Contract Line Items, ContractLineItem, service contract hierarchy]
domain: data-model
summary: >-
  ServiceContract records a customer support agreement (such as a warranty or SLA) and ContractLineItem records each
  product it covers; both form parent-root hierarchies, line items inherit the contract's sharing, and entitlements
  attach to a contract to drive SLA milestones on cases.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:entitlement-management]
related: [kt:contracts, kt:case-object, kt:asset-hierarchy, kt:products-and-product-families, kt:field-service]
relations:
  - {predicate: partOf, object: kt:service-cloud}
  - {predicate: dependsOn, object: kt:price-books}
  - {predicate: dependsOn, object: kt:hierarchical-relationships}
  - {predicate: dependsOn, object: kt:implicit-sharing}
sources:
  - id: s1
    title: "ServiceContract | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-servicecontract.html
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "ContractLineItem | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-contractlineitem.html
    type: official-docs
    accessed: 2027-01-01
  - id: s3
    title: "Entitlement Management (implementation guide, Spring '23)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_entitlements_implementation_guide.pdf
    type: official-docs
    accessed: 2027-01-01
  - id: s4
    title: "Set Up Case Escalation with Entitlements: Enable Entitlements and Set Up Service Contracts"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/enable-entitlements-set-up-service-contracts
    type: official-learning
    accessed: 2027-01-01
  - id: s5
    title: "Set Up Case Escalation with Entitlements: Create Service Contracts with Entitlements"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-service-contracts-with-entitlements
    type: official-learning
    accessed: 2027-01-01
created: 2027-01-01
---

# Service Contracts

**Service contracts** are the Service Cloud objects that record what support a customer has bought. A `ServiceContract`
represents a customer support agreement, and each `ContractLineItem` represents one product the agreement covers.[^s1][^s2]
They are separate from the sales-side Contract object: the Entitlement Management guide stresses that
line items appear on service contracts, not on contracts.[^s3] Both objects have been in the API since version 18.0.[^s1][^s2]

## How it works

A service contract belongs to an account and, per the object reference, requires a contact. It carries start and end
dates, a term in months, an activation date (the first day it took effect, while the start date may reflect a renewal),
a price book, and pricing rollups such as subtotal, discount, tax and grand total.[^s1] `Status` is a restricted,
read-only picklist, and `LineItemCount` reports how many line items the contract has.[^s1]

A contract line item sits under its service contract in a master-detail relationship. The object reference marks the
service contract, the covered asset and a price book entry as required, and it gives each line its own quantity,
sales price, discount, dates and status.[^s2] Because a line item points at a `PricebookEntry`, line items exist only
when the org uses products and price books.[^s2][^s3]

Both objects form hierarchies. Since API version 37.0, a service contract can name a parent, and a read-only root
field points to the top of its hierarchy; contract line items have matching parent and root fields.[^s1][^s2] The
guide caps each hierarchy at 10,000 service contracts or 10,000 contract line items.[^s3]

Entitlements connect the agreement to day-to-day support. An entitlement can belong to an account, asset, contact or
service contract, and every entitlement needs an account.[^s3] In the Trailhead project, an admin adds an
entitlement to a service contract through its Entitlements related list; a case that names that entitlement then
runs the entitlement's SLA milestones.[^s4][^s5]

## Setup

Entitlement Management must be turned on in Entitlement Settings before service contracts can be used. The guide
says only standard System Administrators can enable it, and only orgs with Service Cloud can use it.[^s3] The Trailhead
project then adds the Service Contracts and Entitlements tabs to the Service app and puts the Entitlements related
list on the service contract layout below Contract Line Items.[^s4]

## Limits and gotchas

- **No sharing of their own for line items.** Contract line items inherit their service contract's sharing settings and can't be shared on their own.[^s3]
- **Line-item restrictions.** The guide says you can't build list views for line items, pick a record type when creating one, or add product schedules to them.[^s3]
- **Pricing fields.** On a line item, set either the sales price or the legacy total price, not both; when you set discount and quantity together, one of them is required.[^s2]
- **Status icon.** The Status Icon field on service contracts isn't available in Lightning Experience, per the guide.[^s3]
- **Older guide.** The implementation guide is the Spring '23 edition, so confirm its limits in a current org before designing close to them.[^s3]

## When to use it

Use service contracts when the support you owe depends on what a customer bought, such as warranties, support tiers
or per-product coverage, and you want SLAs enforced through entitlements.[^s3][^s5] For the sales agreement itself,
use the standard Contract object instead.[^s3]

## Connections

A service contract is one of the **standard objects** (`kt:standard-objects`) and a core record of **Entitlement Management** (`kt:entitlement-management`), which is **part of** Service Cloud (`kt:service-cloud`).[^s1][^s3] Its line items **depend on** `kt:price-books`, because each line points at a price book entry for a product (`kt:products-and-product-families`).[^s2][^s3] The parent and root fields make it a case of `kt:hierarchical-relationships`, and line items take their access from the parent contract, much like `kt:implicit-sharing`.[^s1][^s2][^s3] It differs from the sales-side `kt:contracts` object, and it supplies the entitlements that cases (`kt:case-object`) run SLA milestones against.[^s3][^s5] Each line covers an asset, which may sit in an `kt:asset-hierarchy`, and entitlements also apply to work orders in `kt:field-service`.[^s2][^s3]

## Sources

[^s1]: Salesforce Developers, "ServiceContract", Object Reference. https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-servicecontract.html (accessed 2027-01-01)
[^s2]: Salesforce Developers, "ContractLineItem", Object Reference. https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-contractlineitem.html (accessed 2027-01-01)
[^s3]: Salesforce, "Entitlement Management" implementation guide (Spring '23). https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_entitlements_implementation_guide.pdf (accessed 2027-01-01)
[^s4]: Trailhead, "Enable Entitlements and Set Up Service Contracts". https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/enable-entitlements-set-up-service-contracts (accessed 2027-01-01)
[^s5]: Trailhead, "Create Service Contracts with Entitlements". https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-service-contracts-with-entitlements (accessed 2027-01-01)
