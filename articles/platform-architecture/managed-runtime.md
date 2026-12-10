---
id: kt:managed-runtime
type: Feature
title: Managed Runtime
aliases: [MRT, Commerce Managed Runtime, Salesforce Managed Runtime]
domain: platform-architecture
summary: >-
  The Salesforce-operated serverless hosting service for B2C Commerce headless storefronts, which runs PWA Kit and
  Storefront Next app servers behind a CDN and is administered through Runtime Admin or the Managed Runtime API.
release: "Winter '27"
status: current
broader: [kt:composable-storefront, kt:serverless-computing]
related: [kt:pwa-kit, kt:storefront-next, kt:content-delivery-network, kt:continuous-integration-for-salesforce]
relations:
  - {predicate: partOf, object: kt:composable-storefront}
  - {predicate: dependsOn, object: kt:account-manager}
  - {predicate: integratesWith, object: kt:salesforce-commerce-api}
  - {predicate: integratesWith, object: kt:b2c-commerce}
  - {predicate: configuredVia, object: kt:managed-runtime-api}
sources:
  - id: s1
    title: "Managed Runtime Administration"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/managed-runtime-administration.html
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "Managed Runtime API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/using-the-managed-runtime-api.html
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "Deploy Your Code"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pushing-and-deploying-bundles.html
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Proxy Requests"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/proxying-requests.html
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "Environment Variables"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/environment-variables.html
    type: official-docs
    accessed: 2026-12-10
created: 2026-12-10
---

# Managed Runtime

Managed Runtime (MRT) is the hosting layer of Salesforce's headless B2C Commerce stack. Merchants build a storefront app with PWA Kit or Storefront Next, upload it as a bundle, and Salesforce runs the server-side rendering, CDN and proxies; the merchant never provisions servers. Day-to-day operation happens in **Runtime Admin**, a web console for organizations, projects, environments and bundles, and everything it does can also be scripted through the Managed Runtime API.[^s1][^s2] Access is granted through B2C Commerce Account Manager, where a user needs the Managed Runtime User or Managed Runtime Admin role before any project-level role applies; removing the organization-level role revokes access to every project in it.[^s1]

## How it works

**Projects and environments.** A project groups the environments for one storefront. Creating a project provisions infrastructure, which Salesforce says can take up to 40 minutes. Each environment is created in a region (US East, N. Virginia, by default) that has a paired failover region, and its settings cover cookies, source maps, access-control headers, proxies, and observability.[^s1] In the API, environments are called *targets*, and project IDs are globally unique, up to 20 characters.[^s2]

**Bundles and deploys.** Developers authenticate the CLI with a personal API key from Runtime Admin's Account Settings, set the `name` in `package.json` to the project ID, and upload with `npm run push`. Pushing only stores the bundle; deploying it to an environment is a separate step.[^s3] Each environment runs one bundle at a time, and only bundles that are not deployed can be deleted.[^s1] The first deploy to a new environment can take up to an hour, later deploys take about a minute, and changes that alter the CDN, such as proxy or request-processor changes, add about 15 minutes.[^s3]

**Proxies.** Storefront code calls `/mobify/proxy/<path>/...` on its own origin, and MRT forwards the request to the configured host. This sidesteps CORS preflights and lets the CDN log the traffic. MRT strips the prefix, adds an `X-Mobify: true` header, and rewrites redirect locations and cookie domains back to the storefront host.[^s4] In deployed environments, proxies come from environment settings (up to 8) or the API, not from the project's `config/default.js`, which only applies locally.[^s4]

**Environment variables.** Server code reads variables through `process.env`. They are set only through the API, and changing them triggers a redeploy of the environment.[^s5]

## Limits and gotchas

Figures below are as documented when checked for Winter '27:

- Bundles are capped at 400 MB, with all `ssr_only` and `ssr_shared` files limited to 249 MB together; an oversized push fails with HTTP 413.[^s3]
- An environment holds up to 100 environment variables, 32 KB of total values, and names of up to 512 characters; prefixes such as `MRT`, `AWS`, `NODE` and `SSR_PROXY` are reserved.[^s5]
- Proxied requests must use HTTPS with TLS 1.2 or later, finish within 30 seconds (else HTTP 504), and target a publicly addressable host.[^s4]
- The default proxy path is not cached. The `/mobify/caching/` variant caches GET, HEAD and OPTIONS only, drops cookies, and Salesforce says not to use it for the B2C Commerce API.[^s4]
- Managed Runtime API calls are rate-limited per user and return HTTP 429 when exceeded; project and environment writes allow 10 per minute and 100 per hour.[^s2]
- ARM is the default architecture for new projects, and x86 retires on January 31, 2027, after which x86 environments cannot be deployed.[^s1]
- Node 20 reached end of life on April 30, 2026, so bundles should target Node 22 or 24.[^s3]

Two ordering rules catch teams out. To add a proxy in production, configure it in the environment first and deploy code second; to remove one, reverse the order.[^s4] A new environment variable must be set and its redeploy finished before code that reads it ships.[^s5] Secrets in variables stay server-side by default, but Salesforce warns against serializing them into page data or returning them from data-fetching hooks.[^s5]

## When to use it (and when not)

MRT exists to run headless storefront bundles, so the decision that leads to it is choosing headless over the cartridge-based Storefront Reference Architecture. It suits teams that want a React storefront without running Node infrastructure.[^s1] For CI/CD, Salesforce recommends a dedicated Account Manager user with only the Managed Runtime User role, and its API key, rather than a person's credentials.[^s2] Clearing the CDN cache requires the API or a redeploy, and log and metric forwarding needs the environment linked to a B2C Commerce instance, so plan for both in operations runbooks.[^s1]

## Connections

- **partOf / broader → `kt:composable-storefront`**: MRT is the hosting half of Composable Storefront, alongside the PWA Kit framework (`kt:pwa-kit`); it also hosts `kt:storefront-next` apps.[^s1][^s3]
- **broader → `kt:serverless-computing`**: merchants upload code and Salesforce runs and scales the app servers, the serverless model.[^s1]
- **dependsOn → `kt:account-manager`**: every MRT user and automation account is provisioned with an Account Manager role.[^s1][^s2]
- **integratesWith → `kt:salesforce-commerce-api`, `kt:b2c-commerce`**: default projects proxy the `api` path to the Commerce API, and environments link to B2C instances for logs and production status.[^s1][^s4]
- **configuredVia → `kt:managed-runtime-api`**: the REST API for scripting projects, environments, variables and cache invalidation.[^s2][^s5]
- **related → `kt:content-delivery-network`, `kt:continuous-integration-for-salesforce`**: proxies and caching run through MRT's CDN, and pipelines push and deploy bundles with scoped API keys.[^s2][^s4]

## Sources
[^s1]: Salesforce Developers, "Managed Runtime Administration". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/managed-runtime-administration.html (accessed 2026-12-10)
[^s2]: Salesforce Developers, "Managed Runtime API". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/using-the-managed-runtime-api.html (accessed 2026-12-10)
[^s3]: Salesforce Developers, "Deploy Your Code". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pushing-and-deploying-bundles.html (accessed 2026-12-10)
[^s4]: Salesforce Developers, "Proxy Requests". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/proxying-requests.html (accessed 2026-12-10)
[^s5]: Salesforce Developers, "Environment Variables". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/environment-variables.html (accessed 2026-12-10)
