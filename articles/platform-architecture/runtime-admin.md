---
id: kt:runtime-admin
type: Tool
title: Runtime Admin
aliases: [Runtime Admin console, MRT console, Managed Runtime console, runtime.commercecloud.com]
domain: platform-architecture
summary: >-
  The web console at runtime.commercecloud.com where B2C Commerce teams manage Managed Runtime organizations, projects,
  user permissions, certificates, redirects, notifications and bundle deployments for headless storefronts.
release: "Winter '27"
status: current
broader: [kt:managed-runtime]
related: [kt:pwa-kit, kt:storefront-next, kt:principle-of-least-privilege]
relations:
  - {predicate: partOf, object: kt:managed-runtime}
  - {predicate: alternativeTo, object: kt:managed-runtime-api}
  - {predicate: alternativeTo, object: kt:business-manager}
  - {predicate: dependsOn, object: kt:account-manager}
  - {predicate: dependsOn, object: kt:role-based-access-control}
sources:
  - id: s1
    title: "Managed Runtime Overview"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/mrt-overview.html
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Managed Runtime Administration"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/managed-runtime-administration
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "Managed Runtime Administration in Runtime Admin and Business Manager"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/sfnext-mrt-administration.html
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Managed Runtime Overview for Business Manager"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/sfnext-mrt-overview.html
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "Deploy Your Code"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfra/guide/pushing-and-deploying-bundles.html
    type: official-docs
    accessed: 2026-12-17
created: 2026-12-17
---

# Runtime Admin

Runtime Admin is the point-and-click console for Managed Runtime (MRT), the service that hosts headless B2C Commerce storefronts. It lives at `runtime.commercecloud.com` and covers routine work such as deploying a bundle, adding a teammate or editing a redirect, while the Managed Runtime API is meant for scripted control.[^s1] This article covers the console and its permission model; the hosting service itself is described in **Managed Runtime**.

## How it works

**Two gates for access.** A B2C Commerce administrator must first give the person the Managed Runtime User or Managed Runtime Admin role in Account Manager. That makes them an organization user, but they still need a role on each project they work on.[^s2] Organization admins see every project, and assigning an admin goes through Salesforce Support.[^s1] Two extra organization permissions can be set per user: one for TLS certificates, and View All Projects, which is read-only.[^s2]

**Project roles.** Each user holds one role per project:[^s1]

- **Admin** has every ability in the role table and is the only role that manages the project team.[^s1]
- **Developer** can deploy bundles, tail logs, and manage redirects and environment variables.[^s1]
- **Marketer** can manage redirects, but can't deploy, read logs or change environment variables.[^s1]
- **Viewer** can only browse the project in the console.[^s1]

**Deploying.** Open the project, pick the environment, click Deploy next to a bundle and confirm.[^s5] Bundles are immutable and the history is kept, so the Deploy ability also covers reverting an environment to an older bundle.[^s1] Project Settings can email chosen addresses when a deployment starts, succeeds or fails, per environment.[^s2]

**Certificates.** A user with certificate permission requests a TLS certificate for one or more hostnames or wildcards, then adds the supplied CNAME records within 72 hours. Renewal is automatic as long as those records stay in place and at least one environment uses the certificate.[^s2]

**Redirects.** Each environment has a URL Redirects page for 301 (the default) or 302 rules, with optional query-string forwarding and a trailing `*` wildcard. Standard rules run before wildcard rules.[^s2]

**API keys.** Account Settings is where a user generates or resets the personal API key that lets command-line tools push bundles. The full key can't be viewed again after leaving the page.[^s5]

## Runtime Admin or Business Manager?

Creating or linking a Storefront Next storefront in Business Manager automatically creates a matching Runtime Admin project.[^s4] Where each task happens then depends on whether the Storefront Developer Workspace beta is on:[^s3]

- **With the beta,** environments, their settings and variables, deployments and redirects are handled from the storefront page in Business Manager.[^s3]
- **Without it,** Business Manager holds the environments, and the remaining tasks are done in Runtime Admin.[^s3]
- **Either way,** the project can still be managed in Runtime Admin, and deployment notifications are only configured there during the beta.[^s3]

Beta users in Business Manager also need a matching MRT project role.[^s3]

## Limits and gotchas

- The PWA Kit overview gives each organization at most 100 environments, 10 of them production; Support handles increases.[^s1]
- Storefront Next organizations start with no production environments, so request an allocation from Support before go-live.[^s4]
- Since September 29, 2026, an environment can be marked as production only if it is associated with a staging or production B2C Commerce instance.[^s4]
- The console can't clear the CDN cache. Use the API's invalidation call or redeploy the bundle.[^s2]
- Clone Redirects replaces every redirect in the destination environment; it doesn't merge the two sets.[^s2]
- Removing someone's Managed Runtime role in Account Manager cuts their access to all projects in the organization.[^s2]
- A bundle that is deployed to an environment can't be deleted, and deletion runs asynchronously.[^s2]
- Changing a project's default server architecture leaves existing environments as they are, so switch each x86 environment yourself before x86 retires on January 31, 2027.[^s2]

## When to use it (and when not)

Use the console for occasional, human-reviewed changes: a manual production deploy, a revert, a marketing redirect or a certificate request.[^s1][^s2] For CI/CD, use the API or the B2C CLI, typically with a bot user that has its own key.[^s1] The role split supports least privilege: give merchandisers Marketer rather than Developer. Salesforce still advises care over who gets redirect access, since redirects carry security risk.[^s1][^s2]

## Connections

- **broader / partOf → `kt:managed-runtime`**: the console administers that service's organizations, projects and environments.[^s1]
- **alternativeTo → `kt:managed-runtime-api`**: the API does the same administration in code, and is the only one of the two that can clear the CDN cache directly.[^s1][^s2]
- **alternativeTo → `kt:business-manager`**: for Storefront Next, Business Manager takes over environment work, and more of it under the beta.[^s3]
- **dependsOn → `kt:account-manager`, `kt:role-based-access-control`**: Account Manager roles open the door, and project roles decide what a user can do.[^s1][^s2]
- **related → `kt:pwa-kit`, `kt:storefront-next`**: the two storefront frameworks whose bundles are deployed here.[^s4][^s5]
- **related → `kt:principle-of-least-privilege`**: the Marketer and Viewer roles let teams avoid handing out deploy rights.[^s1]

## Sources
[^s1]: Salesforce Developers, "Managed Runtime Overview". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/mrt-overview.html (accessed 2026-12-17)
[^s2]: Salesforce Developers, "Managed Runtime Administration". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/managed-runtime-administration (accessed 2026-12-17)
[^s3]: Salesforce Developers, "Managed Runtime Administration in Runtime Admin and Business Manager". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/sfnext-mrt-administration.html (accessed 2026-12-17)
[^s4]: Salesforce Developers, "Managed Runtime Overview for Business Manager". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/sfnext-mrt-overview.html (accessed 2026-12-17)
[^s5]: Salesforce Developers, "Deploy Your Code". https://developer.salesforce.com/docs/commerce/sfra/guide/pushing-and-deploying-bundles.html (accessed 2026-12-17)
