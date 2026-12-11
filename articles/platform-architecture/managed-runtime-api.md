---
id: kt:managed-runtime-api
type: API
title: Managed Runtime API
aliases: [MRT API, MRT Admin API, Managed Runtime Admin API]
domain: platform-architecture
summary: >-
  The REST administration API for Salesforce Managed Runtime, authenticated with a per-user API key, that scripts
  projects, environments, proxies, B2C instance links, deployments and CDN cache invalidation for headless storefronts.
release: "Winter '27"
status: current
broader: [kt:managed-runtime]
related: [kt:pwa-kit, kt:storefront-next, kt:continuous-integration-for-salesforce, kt:business-manager]
relations:
  - {predicate: partOf, object: kt:managed-runtime}
  - {predicate: dependsOn, object: kt:account-manager}
  - {predicate: integratesWith, object: kt:b2c-commerce}
  - {predicate: consumedBy, object: kt:b2c-cli}
  - {predicate: alternativeTo, object: kt:runtime-admin}
sources:
  - id: s1
    title: "Managed Runtime API (Composable Storefront)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/using-the-managed-runtime-api.html
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Automate Environment Administration with the API (Storefront Next)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/sfnext-mrt-api.html
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "Managed Runtime Overview"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/mrt-overview.html
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "MRT Commands (B2C Developer Tooling CLI)"
    publisher: Salesforce Commerce Cloud (GitHub)
    url: https://salesforcecommercecloud.github.io/b2c-developer-tooling/cli/mrt.md
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
---

# Managed Runtime API

The Managed Runtime API is the programmatic control plane for Managed Runtime (MRT), the service that hosts PWA Kit and Storefront Next storefronts. Anything an administrator does in the Runtime Admin console, such as creating environments, editing proxies or linking a B2C Commerce instance, can be scripted against it, which makes it the basis for repeatable environment setup and deployment pipelines.[^s1][^s3] It is strictly an administration API: Salesforce says storefront code must never call it, because traffic over its limits is blocked, and server code should read configuration from `process.env` instead.[^s1]

## How it works

**Endpoint and authentication.** Requests go to `https://cloud.mobify.com/api`; the legacy `mobify.com` host is retained for now. Each call carries a personal API key as a bearer token in the `Authorization` header. The key is generated in Runtime Admin under Account Settings, and CLI tooling reads it from the `MRT_API_KEY` variable.[^s1][^s4] Salesforce publishes two OpenAPI schemas: the MRT Admin schema at `/api/schema.json` and a separate B2C configuration schema at `/api/cc/b2c/schema.json`.[^s1]

**Resources.** Projects sit at `/api/projects/`, and a POST there can create a project together with its first environment. Environments are called *targets* in the API, so listing, creating, reading and patching them happens under `/api/projects/{id}/target/`. A PATCH can change settings such as `ssr_proxy_configs`, and marking a target as production uses the `is_production` flag.[^s1][^s3] Linking an environment to a B2C Commerce instance and its sites is a PUT to the `cc/b2c/.../b2c-target-info/{target}/` path.[^s1] Deploys and cache invalidation are POSTs under a target's `deploy/` and `invalidation/` paths.[^s1]

**Tooling on top.** The B2C CLI (`@salesforce/b2c-cli`) wraps the API in `b2c mrt` commands for projects, members, environments, environment variables, redirects, bundles and log tailing. It also offers commands the console does not make obvious, such as cloning an environment or pushing a `.env` file as variables.[^s4] An alternative SCAPI backend in that CLI authenticates with OAuth client-credentials or JWT bearer tokens and `sfcc.storefront.*` scopes instead of an API key.[^s4]

## Limits and gotchas

Rate limits below are as documented for Winter '27. They apply per user, cannot be raised, and an exceeded limit returns HTTP 429 with a `Retry-After` header:[^s1]

- Project and environment writes, builds and deploys share one bucket: 10 requests per minute and 100 per hour.[^s1]
- Cache invalidation allows 15 requests per 5 minutes and 100 per hour.[^s1]
- All other GET endpoints together allow 1,000 per minute; other POST, PATCH and DELETE calls together allow 100 per minute.[^s1]

During MRT maintenance, write calls fail with HTTP 503 and the error code `service_read_only`, while reads keep working; the CLI blocks writes the same way.[^s2][^s4] Editing proxy configuration redeploys the current bundle, and a proxy path defined both in the API and in the bundle's `ssrParameters.proxyConfigs` makes the deploy fail.[^s1] For Storefront Next, environments created through the API are not configured with eCDN, so Salesforce recommends creating them in Business Manager instead.[^s2] Organization-wide caps also bound automation: 100 environments in total and 10 production environments unless Support raises them.[^s3]

## When to use it (and when not)

Use the API, usually through the B2C CLI, when environment creation, proxy changes and deploys must be repeatable in CI/CD. Salesforce recommends a dedicated Account Manager user, ideally on a shared mailbox, with only the Managed Runtime User role and its own key, rather than a person's credentials.[^s1] For one-off changes, Runtime Admin is simpler, and for Storefront Next environments Business Manager is the preferred creation path.[^s2][^s3] On developer machines, the CLI's `save-credentials` command stores the key in `~/.mobify`, so treat that file as a secret.[^s4]

## Connections

- **broader / partOf → `kt:managed-runtime`**: the API is MRT's administration interface, alongside the console.[^s1][^s3]
- **alternativeTo → `kt:runtime-admin`**: the web console covers the same operations interactively.[^s3]
- **dependsOn → `kt:account-manager`**: keys belong to Account Manager users holding a Managed Runtime role.[^s1][^s3]
- **integratesWith → `kt:b2c-commerce`**: the B2C config endpoints bind environments to instances and sites.[^s1]
- **consumedBy → `kt:b2c-cli`**: the `b2c mrt` command set is a client of this API.[^s4]
- **related → `kt:pwa-kit`, `kt:storefront-next`, `kt:continuous-integration-for-salesforce`, `kt:business-manager`**: the hosted frameworks, the pipelines that script deploys, and the Storefront Next setup path.[^s2][^s3]

## Sources
[^s1]: Salesforce Developers, "Managed Runtime API (Composable Storefront)". https://developer.salesforce.com/docs/commerce/commerce-api/guide/using-the-managed-runtime-api.html (accessed 2026-12-11)
[^s2]: Salesforce Developers, "Automate Environment Administration with the API (Storefront Next)". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/sfnext-mrt-api.html (accessed 2026-12-11)
[^s3]: Salesforce Developers, "Managed Runtime Overview". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/mrt-overview.html (accessed 2026-12-11)
[^s4]: Salesforce Commerce Cloud, "MRT Commands". https://salesforcecommercecloud.github.io/b2c-developer-tooling/cli/mrt.md (accessed 2026-12-11)
