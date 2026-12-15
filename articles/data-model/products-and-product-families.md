---
id: kt:products-and-product-families
type: StandardObject
title: Products and Product Families
aliases: [Product2, product object, product family, product families, Product Family field]
domain: data-model
summary: >-
  Product2 is the standard object that defines each item or service a company sells, and its Product Family picklist
  groups those products into categories that reports, quotas and forecasts can use; prices sit apart in price book
  entries.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:sales-cloud]
related: [kt:opportunity-products, kt:quotes-and-quote-line-items, kt:product-configurator, kt:product-catalog-management, kt:lookup-vs-master-detail, kt:recycle-bin]
relations:
  - {predicate: enables, object: kt:price-books}
  - {predicate: consumedBy, object: kt:collaborative-forecasts}
  - {predicate: consumedBy, object: kt:revenue-cloud}
  - {predicate: dependsOn, object: kt:picklist-fields}
sources:
  - id: s1
    title: "Product2 | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object%5Freference.meta/object%5Freference/sforce_api_objects_product2.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Organize Products with Product Families"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sales.customize_productfamily.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Considerations for Removing Products and Price Books"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=products_del.htm&type=0
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Set Up Products"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.products_setup.htm&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Manage Products, Prices, Quotes, and Orders: Create and Customize Products"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-customize-products
    type: official-learning
    accessed: 2026-12-15
  - id: s6
    title: "Create and Configure Simple Products"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/product-catalog-management-with-revenue-cloud/build-a-simple-product
    type: official-learning
    accessed: 2026-12-15
created: 2026-12-15
---

# Products and Product Families

A **product** is a record of something a company sells, stored in the standard object `Product2`. It holds the default facts about the item, such as its name, code and description, but not its price. Prices live in `PricebookEntry` records that link the product to one or more price books.[^s1] A **product family** is a value in the product's Product Family picklist (`Family`), used to sort the catalog into categories such as hardware and software.[^s2]

## How it works

An admin defines the families first, by editing the Product Family picklist values on the Product object. Each new product then gets a name, a product code and a family. In Trailhead's solar example, the families are "Panels" and "Service Packages", and codes such as SPG-01 follow a pattern the company chose.[^s5] The last step is a standard price in each currency the company sells in, added from the product's Related tab.[^s5]

Product is customizable like other objects. The same project adds a "Ground-mount" checkbox to it and shows the new field on the layout and in a list view.[^s5]

The fields that matter most in integrations and reports are:

- **Product code and SKU**: the org sets its own naming pattern for codes, and a separate SKU field can be used with the code or instead of it.[^s1]
- **Active**: false by default, so API loads must set it. Inactive products are hidden in many parts of the user interface.[^s1]
- **Quantity unit of measure**: a picklist that ships with a single value, Each, so add units such as kilograms or cases yourself.[^s1]
- **Product class**: a read-only value (Simple, Bundle, Set, Variation or VariationParent) that Salesforce derives from the product type.[^s1]

### Families in forecasting

Families do more than label records. In an org that uses forecasting, each user can have a separate quota for each family, and forecasts for hardware opportunities can be viewed apart from those for software.[^s2] Editing the family list requires the Customize Application permission.[^s2]

### Default schedules

If schedules are enabled, a product can carry default quantity and revenue schedules. Salesforce uses them to create schedule rows when the product is added to an opportunity. Each default sets a type (Divide or Repeat), a period from daily to yearly, and 1 to 150 installments. Set all three or none, because a partial definition is rejected with an error.[^s1]

## Retiring a product

Deactivating, archiving and removing a product have different effects:[^s3]

| Action | Effect |
|---|---|
| Deactivate | Users can no longer pick the product. Existing line items keep their history, and you can reactivate it later.[^s3] |
| Archive | The product still shows on opportunities and quotes that contain it, but it can't be recovered, because it never goes to the Recycle Bin.[^s3] |
| Remove | Also removes the related price book entries. Blocked while opportunities, quotes, service contracts or contract line items use the product.[^s3] |

Salesforce recommends deactivation for products already on an opportunity or quote.[^s3] An org setting can also activate or deactivate a product's prices whenever the product itself changes.[^s4]

## Limits and gotchas

- An API delete fails if any opportunity uses the product. Deleting it in the user interface offers the option to archive it instead.[^s1]
- A product tied to an approval process or a pending workflow action can't be removed, even if no deal uses it.[^s3]
- Custom lookup fields that point to `Product2` can't be required or use the "Don't Allow Deletion" option, since the platform would treat them as master-detail.[^s1]
- A product can appear several times in one price book in different currencies, but only one price per currency is allowed in each book.[^s1]
- `Product2` exists only where the products feature is on, and schedule fields only where schedules are on. Otherwise code can't describe or query them.[^s1]

## When to use it (and when not)

Use families for a small, stable set of categories that match how the business sets quotas, because the picklist gives each product one value.[^s2] Put other attributes, such as installation type, in custom fields.[^s5] Plain products suit items sold as they are. When buyers choose attribute values, or an offer is a bundle with a hierarchy of items, look at Product Catalog Management in Revenue Cloud. It adds configurable and bundled products, and selling models such as one-time or yearly terms.[^s6]

## Connections

Products are **standard objects** (`kt:standard-objects`) in **Sales Cloud** (`kt:sales-cloud`). They **enable** `kt:price-books`, since every entry prices a product, and they reach deals through `kt:opportunity-products` and `kt:quotes-and-quote-line-items`.[^s1][^s3] Families **depend on** `kt:picklist-fields` and are **consumed by** `kt:collaborative-forecasts` for quotas.[^s2] `kt:revenue-cloud` builds on products through `kt:product-catalog-management`, while `kt:product-configurator` handles choices at the time of sale.[^s6] The lookup restriction follows from `kt:lookup-vs-master-detail`, and archiving bypasses the `kt:recycle-bin`.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "Product2 | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object%5Freference.meta/object%5Freference/sforce_api_objects_product2.htm (accessed 2026-12-15)
[^s2]: Salesforce Help, "Organize Products with Product Families". https://help.salesforce.com/s/articleView?id=sales.customize_productfamily.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s3]: Salesforce Help, "Considerations for Removing Products and Price Books". https://help.salesforce.com/s/articleView?language=en_US&id=products_del.htm&type=0 (accessed 2026-12-15)
[^s4]: Salesforce Help, "Set Up Products". https://help.salesforce.com/s/articleView?language=en_US&id=sales.products_setup.htm&type=5 (accessed 2026-12-15)
[^s5]: Trailhead, "Manage Products, Prices, Quotes, and Orders: Create and Customize Products". https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-customize-products (accessed 2026-12-15)
[^s6]: Trailhead, "Create and Configure Simple Products". https://trailhead.salesforce.com/content/learn/modules/product-catalog-management-with-revenue-cloud/build-a-simple-product (accessed 2026-12-15)
