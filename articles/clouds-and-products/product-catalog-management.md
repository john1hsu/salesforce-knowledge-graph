---
id: kt:product-catalog-management
type: Feature
title: Product Catalog Management
aliases: [PCM, Revenue Cloud product catalog, Agentforce Revenue Management catalog, product classifications, dynamic attributes]
domain: clouds-and-products
summary: >-
  The shared product model of Agentforce Revenue Management, where teams define catalogs, categories, reusable
  attributes, product classifications, simple products and bundles, plus the qualification rules that decide who
  can see each offer.
release: "Winter '27"
status: current
broader: [kt:revenue-cloud]
related: [kt:price-books, kt:quotes-and-quote-line-items, kt:dynamic-revenue-orchestrator]
relations:
  - {predicate: dependsOn, object: kt:products-and-product-families}
  - {predicate: dependsOn, object: kt:decision-tables}
  - {predicate: dependsOn, object: kt:context-service}
  - {predicate: consumedBy, object: kt:product-configurator}
  - {predicate: consumedBy, object: kt:salesforce-pricing}
  - {predicate: coveredBy, object: kt:revenue-management-consultant-certification}
sources:
  - id: s1
    title: "Product Catalog Management (Revenue Management Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.revenue_lifecycle_management_dev_guide.meta/revenue_lifecycle_management_dev_guide/pcm_overview.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Discover Product Catalog Management"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/product-catalog-management-quick-look/discover-product-catalog-management
    type: official-learning
    accessed: 2026-12-17
  - id: s3
    title: "Set Up Your Product Offerings (Agentforce Revenue Management Design)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/revenue-cloud-design/set-up-your-product-offerings
    type: official-learning
    accessed: 2026-12-17
  - id: s4
    title: "Create a Product Bundle"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/product-catalog-management-with-revenue-cloud/create-a-product-bundle
    type: official-learning
    accessed: 2026-12-17
  - id: s5
    title: "Product Catalog Management Limits"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.product_catalog_product_catalog_management_limits.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Create Products and Product Bundles in Revenue Management"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=ind.product_catalog_products.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s7
    title: "Product Catalog Management Objects (Revenue Management Deployment)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/revenue/revenue-management/guide/deployment-product-catalog-management-objects.html
    type: official-docs
    accessed: 2026-12-17
  - id: s8
    title: "Salesforce Certified Revenue Management Consultant Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298978&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-17
  - id: s9
    title: "Build a Simple Product"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/product-catalog-management-with-revenue-cloud/build-a-simple-product
    type: official-learning
    accessed: 2026-12-17
created: 2026-12-17
---

# Product Catalog Management

Product Catalog Management (PCM) is where Agentforce Revenue Management (formerly Revenue Cloud) defines what a company sells. It holds the product definitions that the suite's pricing and transaction features rely on.[^s2] It runs in Lightning Experience in the Enterprise, Unlimited and Developer Editions of Revenue Management.[^s1]

## How it works

The catalog is built from a few reusable parts:

- **Catalogs and categories.** A catalog is a collection of products arranged in categories and subcategories.[^s2]
- **Dynamic attributes.** These describe product features and are grouped into attribute categories. Buyers can set some at purchase, while others stay fixed.[^s2]
- **Product classifications.** A classification is a template for similar products. Products based on it inherit its attributes and can override them.[^s2]
- **Products.** A *simple* product stands alone. A *bundle* groups products into a hierarchy that is sold together. Either kind can be *static* (sold as is) or *configurable* (changed when selected).[^s2]
- **Selling models.** A product can be sold one time, for a defined term, or as an evergreen subscription.[^s2]

Trailhead recommends building in that dependency order: the catalog as a container, then attributes, classifications and finally products.[^s3]

### Bundles and cardinality

A configurable bundle has product groups under its root product. **Local cardinality** controls one component: whether it is required, included by default, and open to quantity changes. **Group cardinality** sets the minimum and maximum number of components a buyer can pick from a group. The *Validate Product Definition* action catches conflicts, such as a group minimum larger than the number of products in the group.[^s4]

### Qualification rules

By default, every product is available to everyone. Qualification rules narrow that by user or account attributes, for example showing a product only to customers in one country.[^s2] The criteria sit in objects such as `ProductQualification` and `ProductDisqualification`, with matching objects for categories. Decision tables read those records, and a qualification rule procedure runs the tables in steps. A context definition maps object data into the procedure. You simulate and activate the procedure, then select the right context definition in Product Discovery settings.[^s3]

### Data model

PCM extends the standard `Product2` object instead of replacing it. Around it sit objects such as `ProductCatalog`, `ProductCategory`, `AttributeDefinition`, `ProductClassification`, `ProductSellingModel` and `ProductRelatedComponent`. Salesforce publishes a deployment sequence because these records look up to one another: picklists and attributes load before classifications, classifications before products, and bundle components after products.[^s7] The developer guide also covers Business APIs that serve catalog data, plus Metadata API and Tooling API types.[^s1]

## Limits and gotchas

Salesforce Help listed these limits when checked on 2026-12-17; the page does not name a release.[^s5]

| Area | Limit |
|---|---|
| Dynamic attributes per simple or bundle product | 200[^s5] |
| Products created from one classification | 10,000[^s5] |
| Subclassification levels | 3, with up to 5 children per parent[^s5] |
| Bundle size | 200 lines including the root product[^s5] |
| Bundle nesting | 3 levels: root, child group, nested child group[^s5] |
| Attribute overrides per bundle | 600[^s5] |
| Category levels | 5, excluding the root category[^s5] |
| Indexed products | 1,000,000 full (Support can raise it); 2,000 partial[^s5] |
| Searchable and filterable fields and attributes | 87 combined[^s5] |

- **Catalog changes need a refresh.** After adding and pricing a product, sync pricing data and rebuild the index, partially or fully, before testing it on a quote.[^s9][^s4]
- **Static bundles are strict.** Their children must also be static, be included by default, and have quantity changes turned off.[^s6]
- **Deleting a product group cascades.** Everything beneath the group in the bundle structure is deleted with it.[^s6]
- **Configurable bundles need groups.** Components must sit in a group, not directly under the root product.[^s6]
- **Large transactions drop some security checks.** Help says field-level and record-level security are not supported for them, and data translation can't be enabled.[^s5]

## When to use it (and when not)

Use PCM when you run Agentforce Revenue Management and your products share attributes, ship as bundles, or must be hidden from some buyers. Classifications pay off when many products differ only by attribute values, because the shared attributes are defined once.[^s2] Keep attribute counts low even within the limit, since Help advises this for performance.[^s5] If you only sell a short list of fixed items, plain `Product2` records and price books may be enough, and PCM itself requires a Revenue Management edition.[^s1]

## Connections

PCM is the base layer of `kt:revenue-cloud`, its **broader** node.[^s3] It **depends on** `kt:products-and-product-families`, because each item is still a `Product2` record.[^s7] Its qualification rules **depend on** `kt:decision-tables` and on context definitions from `kt:context-service`.[^s3] It is **consumed by** `kt:product-configurator`, which handles configurable products, and by `kt:salesforce-pricing`, which prices them.[^s3] List prices sit in `kt:price-books`, and reps add catalog products to `kt:quotes-and-quote-line-items`.[^s9] `kt:dynamic-revenue-orchestrator` draws on the same catalog data.[^s3] Catalog Management makes up 16% of the exam for the `kt:revenue-management-consultant-certification`.[^s8]

## Sources
[^s1]: Salesforce Developers, "Product Catalog Management (Revenue Management Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.revenue_lifecycle_management_dev_guide.meta/revenue_lifecycle_management_dev_guide/pcm_overview.htm (accessed 2026-12-17)
[^s2]: Trailhead, "Discover Product Catalog Management". https://trailhead.salesforce.com/content/learn/modules/product-catalog-management-quick-look/discover-product-catalog-management (accessed 2026-12-17)
[^s3]: Trailhead, "Set Up Your Product Offerings (Agentforce Revenue Management Design)". https://trailhead.salesforce.com/content/learn/modules/revenue-cloud-design/set-up-your-product-offerings (accessed 2026-12-17)
[^s4]: Trailhead, "Create a Product Bundle". https://trailhead.salesforce.com/content/learn/modules/product-catalog-management-with-revenue-cloud/create-a-product-bundle (accessed 2026-12-17)
[^s5]: Salesforce Help, "Product Catalog Management Limits". https://help.salesforce.com/s/articleView?id=sf.product_catalog_product_catalog_management_limits.htm&language=en_US&type=5 (accessed 2026-12-17)
[^s6]: Salesforce Help, "Create Products and Product Bundles in Revenue Management". https://help.salesforce.com/s/articleView?id=ind.product_catalog_products.htm&language=en_US&type=5 (accessed 2026-12-17)
[^s7]: Salesforce Developers, "Product Catalog Management Objects (Revenue Management Deployment)". https://developer.salesforce.com/docs/revenue/revenue-management/guide/deployment-product-catalog-management-objects.html (accessed 2026-12-17)
[^s8]: Salesforce Help, "Salesforce Certified Revenue Management Consultant Exam Guide". https://help.salesforce.com/s/articleView?id=005298978&language=en_US&type=1 (accessed 2026-12-17)
[^s9]: Trailhead, "Build a Simple Product". https://trailhead.salesforce.com/content/learn/modules/product-catalog-management-with-revenue-cloud/build-a-simple-product (accessed 2026-12-17)
