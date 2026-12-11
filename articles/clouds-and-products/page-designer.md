---
id: kt:page-designer
type: Tool
title: Page Designer
aliases: [B2C Commerce Page Designer, Commerce Cloud Page Designer]
domain: clouds-and-products
summary: >-
  The visual, drag-and-drop page editor in B2C Commerce Business Manager where merchandisers design, schedule and
  publish storefront pages from page types and component types that developers define in a custom cartridge as JSON
  meta definitions paired with render scripts.
release: "Winter '27"
status: current
broader: [kt:b2c-commerce, kt:business-manager]
related: [kt:storefront-reference-architecture, kt:pwa-kit, kt:storefront-next, kt:managed-runtime]
relations:
  - {predicate: partOf, object: kt:business-manager}
  - {predicate: consumedBy, object: kt:storefront-reference-architecture}
  - {predicate: consumedBy, object: kt:storefront-next}
  - {predicate: integratesWith, object: kt:pwa-kit}
sources:
  - id: s1
    title: "Page Designer (B2C Commerce developer guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-dev-for-page-designer.html
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Page Designer (Storefront Next developer guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfnext/guide/b2c-dev-for-page-designer.html
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "No-Code Page Designer for Merchandisers and Teams (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-page-designer-merchandiser/b2c-page-designer-explore
    type: official-learning
    accessed: 2026-12-11
  - id: s4
    title: "Page Designer: Build Pages, Components, and Regions (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-b2c-commerce-page-designer-for-sfra-developers/explore-pages-components-and-development-elements
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Page Designer

Page Designer is the visual editor inside B2C Commerce Business Manager that lets merchants design, schedule and publish custom storefront pages by dragging building blocks onto a canvas. The building blocks are page types and component types that developers create; merchants then assemble pages from them without writing code.[^s1] The split of labour is deliberate: developers package the types in a custom cartridge and upload it to the site, while merchandisers configure content, set schedules and publish, and are not expected to build components from scratch.[^s3]

## How it works

A page is made of **regions**, regions hold **components**, and a component can itself be a layout that defines further regions, so pages nest.[^s4] Developers describe each page type with a JSON meta definition under `cartridge/experience/pages` and each component type under `cartridge/experience/components`. Page types declare the regions where merchants may drop components; component types declare the attributes merchants can set and may define regions of their own. Every JSON file needs a script of the same name with a `.js` extension in the same folder, and that script exports a `render` function that returns markup, usually by calling an ISML template.[^s1] A type's ID is its path below `experience/` written with dots, so `pages/promotions/promopage.json` becomes `promotions.promopage`.[^s1]

Region definitions can cap the number of rendered components (for example one component in a header region), exclude specific component types, or prepopulate the region with default components.[^s1] Merchant-editable attributes come in a fixed set of types, including boolean, category, product, image (with a focal point), markup (rich text), enum, page, URL, Salesforce CMS record and a `custom` type backed by a developer-supplied editor.[^s1] Pages and components are stored as content assets, but they do not appear in the ordinary content asset list and cannot be edited there.[^s4]

Merchants control when and to whom content appears. Page scheduling sets go-live and expiry dates and can limit a page to customer groups; components get visibility rules by customer group, date and time, or locale. When a page is created in the base language, Page Designer adds a variation for each locale in the fallback hierarchy so text, images and links can be localized.[^s3] Reusable compositions can be saved as content blocks, managed under Merchant Tools, where editing a block changes it on every page that uses it.[^s3]

**Dynamic pages** cover product list and product detail templates. A developer creates an aspect type, such as Product List or Product Details, assigns it to a page type, and the merchant builds a template page and assigns it to categories; component attributes can look up their values from the aspect at run time.[^s1] Assigning a category to a template page implicitly includes its subcategories unless the merchant changes that.[^s3]

## Storefront support

SFRA ships with ready-made Page Designer pages and components grouped as commerce assets, commerce layouts and content, which developers adapt rather than build from zero.[^s4] For headless storefronts, the meta definition can declare a `headless` architecture type so pages and components render as React instead of ISML, with a `route` field for page URLs; Page Designer works with PWA Kit only for pages deployed to Managed Runtime.[^s1] Storefront Next goes further: components are React components annotated with TypeScript decorators, and the build generates the cartridge JSON metadata that is deployed to B2C Commerce while the storefront itself deploys to Managed Runtime.[^s2]

## Limits and gotchas

- Changing the type of an existing component attribute breaks stored data; create a new component type and deprecate the old one instead.[^s1]
- File and subdirectory names allow only alphanumerics and underscores, and the persisted `page.` or `component.` prefix plus ID can't exceed 256 characters.[^s1]
- Pages aren't cached while being edited or previewed in Business Manager, and Page Designer sets no cache lifetime of its own: caching is whatever developers set in their scripts.[^s1]
- Salesforce recommends keeping component nesting to five levels or fewer for performance.[^s1]
- A merchant needs the Manage_All_Libraries or Manage_Site_Library permission to create and manage pages.[^s3]

## When to use it (and when not)

Use Page Designer for merchandiser-owned pages on a B2C Commerce site: home and campaign landing pages, and category or product templates through aspects.[^s3] Trailhead states that Page Designer pages load faster than comparable pages built with older content tooling, and the developer workflow assumes a planning step where merchandisers and developers agree on the pages and components needed before any types are built.[^s4] If a team has no developer capacity to build and maintain component types, merchandisers are limited to whatever sample types the reference storefront provides.[^s4]

## Connections

- **partOf / broader → `kt:business-manager`, `kt:b2c-commerce`**: Page Designer is a Business Manager tool for B2C Commerce sites, and its types live in cartridges uploaded to those sites.[^s1][^s3]
- **consumedBy → `kt:storefront-reference-architecture`**: SFRA includes sample Page Designer pages and components and the hooks that make pages searchable.[^s4]
- **integratesWith → `kt:pwa-kit`; consumedBy → `kt:storefront-next`; related → `kt:managed-runtime`**: headless storefronts render Page Designer content as React and must run on Managed Runtime.[^s1][^s2]

## Sources

[^s1]: Salesforce Developers, "Page Designer" (B2C Commerce developer guide). https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-dev-for-page-designer.html (accessed 2026-12-11)
[^s2]: Salesforce Developers, "Page Designer" (Storefront Next developer guide). https://developer.salesforce.com/docs/commerce/sfnext/guide/b2c-dev-for-page-designer.html (accessed 2026-12-11)
[^s3]: Trailhead, "No-Code Page Designer for Merchandisers and Teams". https://trailhead.salesforce.com/content/learn/modules/b2c-page-designer-merchandiser/b2c-page-designer-explore (accessed 2026-12-11)
[^s4]: Trailhead, "Page Designer: Build Pages, Components, and Regions". https://trailhead.salesforce.com/content/learn/modules/salesforce-b2c-commerce-page-designer-for-sfra-developers/explore-pages-components-and-development-elements (accessed 2026-12-11)
