---
id: kt:headless-commerce
type: Pattern
title: Headless Commerce
aliases: [headless commerce architecture, decoupled commerce, headless storefront]
domain: platform-architecture
summary: >-
  An architecture pattern that decouples the shopper- or buyer-facing front end from the commerce back end, with
  APIs as the only contract between them; on Salesforce it means building a custom storefront on the B2C Commerce
  API (SCAPI) or the B2B Commerce Connect REST APIs instead of a Salesforce-rendered storefront.
release: "Winter '27"
status: concept
broader: [kt:commerce-cloud, kt:microservices-architecture]
related: [kt:composable-storefront, kt:b2b-commerce, kt:b2c-commerce, kt:content-delivery-network, kt:heroku]
relations:
  - {predicate: dependsOn, object: kt:salesforce-commerce-api}
  - {predicate: contrastsWith, object: kt:storefront-reference-architecture}
  - {predicate: alternativeTo, object: kt:experience-builder}
  - {predicate: hasPart, object: kt:composable-storefront}
sources:
  - id: s1
    title: "Understanding Headless Commerce Benefits (Headless Commerce Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-headless-commerce-basics/b2c-explore-headless-commerce
    type: official-learning
    accessed: 2026-12-10
  - id: s2
    title: "Explore Headless Roles: Architect (Headless Implementation Strategies)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-headless-implementation-strategies/b2c-explore-headless-roles-architect
    type: official-learning
    accessed: 2026-12-10
  - id: s3
    title: "B2B Commerce Headless API Architecture"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/salesforce-commerce/guide/b2b-comm-headless-api-architecture.html
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "B2B Commerce Headless Storefront Implementation Overview"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/salesforce-commerce/guide/b2b-comm-headless-journey-overview.html
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "B2C Commerce API Overview"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/overview
    type: official-docs
    accessed: 2026-12-10
  - id: s6
    title: "Headless Commerce"
    publisher: Salesforce
    url: https://www.salesforce.com/commerce/headless/
    type: news
    accessed: 2026-12-10
created: 2026-12-10
---

# Headless Commerce

Headless commerce is an architecture in which the experience layer that shoppers see (the "head") is separated from the commerce services behind it, and APIs are the only bridge between the two.[^s1] The back end owns business processes and data such as search, pricing, promotions, inventory and checkout; the front end owns presentation and can be any website, app, kiosk, watch or other connected device.[^s1] Trailhead puts the core idea simply: "The front and back ends operate independently."[^s1]

## How it works on Salesforce

On B2C Commerce, the head calls the B2C Commerce API (SCAPI), which Salesforce positions as the toolset for headless storefronts, social channels and commerce apps, with a JavaScript and Node.js runtime, a deployable sample app, and CDN caching.[^s5] Salesforce says API rate limits plus CDN caching are what give headless sites predictable performance and reliability.[^s5] The communication style is RESTful: stateless HTTP calls such as GET and POST, which Trailhead contrasts with heavier SOAP payloads.[^s1]

On B2B Commerce, the head is built on the Commerce Connect REST APIs, which cover authentication, product search and discovery, category navigation, product detail, pricing and promotions, cart and checkout orchestration, order placement and history, and account management.[^s3] Salesforce documents an end-to-end registered-buyer journey with these APIs and publishes a reference app whose source lives in the trailheadapps GitHub organization.[^s4] Developers may use "any frontend framework" for the head.[^s3]

The pattern itself is framework-neutral: a custom head can be built from open-source tools, home-grown frameworks, or Salesforce-guided options such as Heroku.[^s2] Salesforce's packaged B2C head, Composable Storefront, is one implementation rather than a requirement.

## A typical reference architecture

Trailhead's architect walkthrough shows how much of the stack the merchant takes on. Requests pass through a merchant CDN and a merchant back-end-for-front-end (BFF) layer before reaching Salesforce's CDN and the commerce service.[^s2] In that example the front end uses a GraphQL client that sends queries to a single GraphQL server, which fronts the back-end systems so the head makes fewer requests and learns one API.[^s2] A BFF gives each experience its own tailored back end and reduces direct client-to-service traffic.[^s2] The same module warns that many of these pieces (CDN, caching, middleware, networking, observability) do not come out of the box and must be built or bought.[^s2]

## Benefits

- Independent release cycles: storefront changes ship without touching the back end, enabling smaller and more frequent deployments.[^s3][^s6]
- One set of APIs reused across web, mobile, social and in-store channels, with each tier scaled separately.[^s3]
- Free choice of front-end technology, plus pre-integrated back-end services such as tax and payments.[^s1]
- Better control over performance and SEO, and easier personalization from unified customer data.[^s1]

## Trade-offs and when to use it

Headless moves responsibility to the merchant. Compared with a template-driven Experience Builder storefront, where Salesforce manages hosting and scaling, a headless B2B store needs custom development and the merchant owns hosting, deployment pipelines and integration layers.[^s3] Salesforce notes headless is usually the best fit for organizations with large, digitally mature development teams.[^s6] The move need not be all at once: Trailhead's example keeps the main site on Storefront Reference Architecture (SFRA) while new touchpoints such as mobile, social and connected vehicles go headless, with full headless as a later goal.[^s2][^s1] A headless team typically includes a solutions architect, front-end, back-end or full-stack developers, QA, security, site reliability and operations engineers.[^s2]

Choose headless when several channels must share commerce logic, when release speed of the experience layer is a bottleneck, or when the brand needs UI control a template cannot give. Stay with SFRA or Experience Builder when the team is small and Salesforce-managed hosting matters more than front-end freedom.[^s3][^s6]

## Connections

Headless commerce is an application of **microservices architecture** thinking within **Commerce Cloud**: services sit behind APIs and each tier evolves on its own.[^s3] It **depends on the Salesforce Commerce API** (SCAPI) for B2C and on Commerce Connect REST APIs for **B2B Commerce**.[^s5][^s3] **Composable Storefront** is Salesforce's packaged implementation of the pattern for **B2C Commerce**. It **contrasts with Storefront Reference Architecture**, the cartridge-based storefront that hybrid projects keep alongside a headless head, and it is the **alternative to Experience Builder** storefronts for B2B.[^s2][^s3] Performance depends on a **content delivery network** in front of the APIs, and **Heroku** is one hosting option for a custom head.[^s5][^s2]

## Sources

[^s1]: Trailhead, "Understanding Headless Commerce Benefits" (Headless Commerce Basics). https://trailhead.salesforce.com/content/learn/modules/b2c-headless-commerce-basics/b2c-explore-headless-commerce (accessed 2026-12-10)
[^s2]: Trailhead, "Explore Headless Roles: Architect" (Headless Implementation Strategies). https://trailhead.salesforce.com/content/learn/modules/b2c-headless-implementation-strategies/b2c-explore-headless-roles-architect (accessed 2026-12-10)
[^s3]: Salesforce Developers, "B2B Commerce Headless API Architecture". https://developer.salesforce.com/docs/commerce/salesforce-commerce/guide/b2b-comm-headless-api-architecture.html (accessed 2026-12-10)
[^s4]: Salesforce Developers, "B2B Commerce Headless Storefront Implementation Overview". https://developer.salesforce.com/docs/commerce/salesforce-commerce/guide/b2b-comm-headless-journey-overview.html (accessed 2026-12-10)
[^s5]: Salesforce Developers, "B2C Commerce API Overview". https://developer.salesforce.com/docs/commerce/commerce-api/overview (accessed 2026-12-10)
[^s6]: Salesforce, "Headless Commerce". https://www.salesforce.com/commerce/headless/ (accessed 2026-12-10)
