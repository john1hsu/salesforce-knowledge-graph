---
id: kt:business-manager
type: Tool
title: Business Manager
aliases: [B2C Commerce Business Manager, Agentforce Commerce for B2C Business Manager, Commerce Cloud Business Manager]
domain: clouds-and-products
summary: >-
  The browser-based administration and merchandising console that every B2C Commerce (now Agentforce Commerce for B2C)
  instance hosts, split into Merchant Tools for site-level work such as catalogs, content, search and promotions, and
  Administration for organization-wide settings, sites, cartridge paths, code versions, replication and roles.
release: "Winter '27"
status: current
exam_checked: 2027-01-01
broader: [kt:b2c-commerce]
related: [kt:storefront-reference-architecture, kt:composable-storefront, kt:salesforce-commerce-api, kt:page-designer, kt:b2c-commerce-architect-certification]
relations:
  - {predicate: partOf, object: kt:b2c-commerce}
  - {predicate: dependsOn, object: kt:role-based-access-control}
  - {predicate: hasPart, object: kt:page-designer}
sources:
  - id: s1
    title: "Get Started with Agentforce Commerce Business Manager (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cc-digital-for-developers/cc-business-manager
    type: official-learning
    accessed: 2026-12-01
  - id: s2
    title: "Manage Your Storefront Effectively with Business Manager (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cc-digital/learn-about-digital-features
    type: official-learning
    accessed: 2026-12-01
  - id: s3
    title: "Configuring B2C Commerce Sites (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/architecture-of-commerce-cloud-digital/cc-digital-configuration
    type: official-learning
    accessed: 2026-12-01
  - id: s4
    title: "Create and Manage Sites for Development"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfnext/guide/b2c-managing-sites-for-dev.html
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "Code Deployment"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-code-deployment.html
    type: official-docs
    accessed: 2026-12-01
  - id: s6
    title: "Customize Business Manager"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-customize-business-manager.html
    type: official-docs
    accessed: 2026-12-01
created: 2026-12-01
---

# Business Manager

Business Manager is the web console through which merchandisers, administrators and developers run a B2C Commerce storefront. Trailhead now presents it as the Agentforce Commerce for B2C Business Manager, because Commerce Cloud has been renamed Agentforce Commerce and B2C Commerce Agentforce Commerce for B2C; older names still appear in the product and docs.[^s1][^s2] It is not a Salesforce Setup page: it runs on the B2C Commerce instance itself, and it is not available in a Trailhead Playground, so you need access to a real instance.[^s1]

## How it works

Each instance in a realm hosts its own Business Manager, and sites are managed through it. A realm has one primary instance group (production, staging and development) and one secondary group of on-demand sandboxes, so the same console appears on every one of those instances with different data.[^s3] Settings live at two levels: organization-level preferences apply to every site on the instance, while site-level settings affect one site.[^s3]

The console has two top-level areas:[^s1]

- **Merchant Tools** holds site-scoped work: products and catalogs, content, search, campaigns, promotions and SEO, plus Page Designer, content slots and Reports & Dashboards.[^s1][^s2]
- **Administration** holds organization-wide work: site import and export, moving data and code between instances, customer lists, content libraries, and global preferences such as locales, time zones, password and lockout policies.[^s1]

Developer tasks also sit in Administration. Sites are created under Administration > Sites > Manage Sites, where a site ID of up to 32 alphanumeric characters, a currency and a Net or Gross taxation model are set; a new site starts with no products, prices or content.[^s4] The site's cartridge list is assigned there too.[^s5][^s6] Code versions uploaded over WebDAV are activated, rolled back, renamed or deleted under Administration > Site Development > Code Deployment, and the active version supplies every template, script and image the storefront runs.[^s5] Code replication then copies the active version from staging to production.[^s5]

Access is role-based. An administrator creates roles and grants module permissions, which give read or write access to areas such as Products and Catalogs, and functional permissions such as Manage_Site_Catalog.[^s1]

## Limits and gotchas

- Code version retention is configurable from 3 to 20 versions (default 10); the oldest are pruned automatically, but never the active or previously active version.[^s5]
- Production refuses uploads into the active code version, so you upload to an inactive version and activate it; staging, development and sandboxes allow uploads into the active one.[^s5]
- Rollback only works while the previously active version still exists, and the active version cannot be deleted.[^s5]
- A site's Business Manager Hostnames tab accepts up to ten hostnames in its allowlist.[^s4]
- For development, set page-cache TTL to 0 and turn page caching off, usually only on sandboxes; sandboxes have fewer resources than production, so import a subset of production data.[^s4]

## Extending Business Manager

Developers can add their own menu items, menu actions, dialog actions and form extensions. They are declared in a `bm_extensions.xml` file inside a custom cartridge, which is read at server startup and must be added to the cartridge path of the Business Manager site (Sites-Site).[^s6] New menu actions need permissions granted after deployment, and their IDs shouldn't change once granted. Only a listed set of stock ISML templates can be overridden, and custom menus shouldn't link to core Business Manager URLs, which can change without notice.[^s6]

## When to use it (and when not)

Use Business Manager for anything that changes a site's configuration, merchandising or deployed code by hand. Teams moving to scripted delivery can do the same code steps from the B2C CLI: deploy, activate and watch code versions, and list or add a site's cartridges. Business Manager stays the place to review what is active.[^s4][^s5] Storefront shoppers never see it. Headless storefronts reach commerce data through APIs, but they still depend on the catalogs, search indexes and sites configured in Business Manager.[^s4]

## Connections

- **partOf → `kt:b2c-commerce`**: every B2C Commerce instance ships with its own Business Manager, and it is the console used to manage that instance's sites.[^s3]
- **dependsOn → `kt:role-based-access-control`**: what each user can see and change is decided by roles carrying module and functional permissions.[^s1]
- **hasPart → `kt:page-designer`**: Page Designer, the drag-and-drop page and template builder for merchandisers, runs inside Merchant Tools.[^s1][^s2]
- **related → `kt:storefront-reference-architecture`, `kt:composable-storefront`**: whichever storefront architecture a site uses, its cartridges and code versions are assigned and activated here.[^s5]
- **related → `kt:salesforce-commerce-api`, `kt:b2c-commerce-architect-certification`**: the APIs serve data that is configured in Business Manager, and architects designing realms and sites work across both.[^s3][^s4]

## Sources
[^s1]: Trailhead, "Get Started with Agentforce Commerce Business Manager". https://trailhead.salesforce.com/content/learn/modules/cc-digital-for-developers/cc-business-manager (accessed 2026-12-01)
[^s2]: Trailhead, "Manage Your Storefront Effectively with Business Manager". https://trailhead.salesforce.com/content/learn/modules/cc-digital/learn-about-digital-features (accessed 2026-12-01)
[^s3]: Trailhead, "Configuring B2C Commerce Sites". https://trailhead.salesforce.com/content/learn/modules/architecture-of-commerce-cloud-digital/cc-digital-configuration (accessed 2026-12-01)
[^s4]: Salesforce Developers, "Create and Manage Sites for Development". https://developer.salesforce.com/docs/commerce/sfnext/guide/b2c-managing-sites-for-dev.html (accessed 2026-12-01)
[^s5]: Salesforce Developers, "Code Deployment". https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-code-deployment.html (accessed 2026-12-01)
[^s6]: Salesforce Developers, "Customize Business Manager". https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-customize-business-manager.html (accessed 2026-12-01)
