---
id: kt:sfcc-ci
type: Tool
title: sfcc-ci
aliases: [SFCC-CI, Salesforce Commerce Cloud CLI, sfcc-ci CLI]
domain: devops-and-alm
summary: >-
  The open-source, OCAPI-based command-line tool long used to script B2C Commerce deployments, data imports, jobs
  and On-Demand Sandboxes in CI pipelines; Salesforce now marks it deprecated in favour of the B2C CLI
  (`@salesforce/b2c-cli`).
release: "Winter '27"
status: deprecated
broader: [kt:b2c-commerce, kt:application-lifecycle-management]
related: [kt:continuous-integration-for-salesforce, kt:business-manager, kt:storefront-reference-architecture, kt:sandbox-cloning]
relations:
  - {predicate: replacedBy, object: kt:b2c-cli}
  - {predicate: dependsOn, object: kt:account-manager}
  - {predicate: integratesWith, object: kt:open-commerce-api}
sources:
  - id: s1
    title: "Migrating from sfcc-ci (Agentic B2C Developer Toolkit)"
    publisher: Salesforce Commerce Cloud (GitHub)
    url: https://salesforcecommercecloud.github.io/b2c-developer-tooling/guide/sfcc-ci-migration.html
    type: official-docs
    accessed: 2026-12-20
  - id: s2
    title: "Introducing the B2C Commerce CLI and On-Demand Sandbox Cloning"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/04/introducing-the-b2c-commerce-cli-and-on-demand-sandbox-cloning
    type: official-blog
    accessed: 2026-12-20
  - id: s3
    title: "Develop With Your On-Demand Sandbox (B2C Commerce)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-develop-with-on-demand-sandbox.html
    type: official-docs
    accessed: 2026-12-20
  - id: s4
    title: "Automate Data Import and Upload in Integration Process"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/es/content/learn/modules/b2c-build-processes-and-tests-for-technical-architects/b2c-automate-import-and-upload-during-integration
    type: official-learning
    accessed: 2026-12-20
  - id: s5
    title: "Understanding Continuous Integration and Its Benefits"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/es-MX/content/learn/modules/b2c-build-processes-and-tests-for-technical-architects/b2c-explore-continuous-integration
    type: official-learning
    accessed: 2026-12-20
  - id: s6
    title: "sfcc-ci (npm package README)"
    publisher: npm
    url: https://www.npmjs.com/package/sfcc-ci
    type: community
    accessed: 2026-12-20
created: 2026-12-20
---

# sfcc-ci

sfcc-ci is a command-line client and small JavaScript API for Salesforce B2C Commerce, built to support deployment and continuous integration work against B2C Commerce instances.[^s6] Trailhead describes it as an open-source wrapper around the Open Commerce API (OCAPI) and installs it from npm.[^s4] For years it was the standard way to script code uploads, site imports, jobs and On-Demand Sandboxes from a pipeline. Salesforce's B2C developer tooling documentation now states plainly that sfcc-ci is deprecated and that the `@salesforce/b2c-cli` package replaces it; no retirement date is given.[^s1]

## How it works

**Installation.** The package installs globally with npm or runs through `npx`, and prebuilt binaries for macOS, Linux and Windows are published as release assets; it is licensed BSD-3-Clause.[^s6]

**Authentication.** Interactive users sign in with `auth:login` and an Account Manager API client, which needs `http://localhost:8080` registered as a redirect URI; automated jobs use `client:auth` with a client ID and secret.[^s6] The tool is stateful: it stores the token it obtains, and `client:auth:renew` refreshes it only if the first authentication used the `--renew` option.[^s1][^s6] Managing sandboxes requires the Sandbox API User role on the user or API client.[^s6] Settings can come from command parameters, a `dw.json` file in the working directory, a `.env` file or environment variables such as `SFCC_OAUTH_CLIENT_ID`, `SFCC_OAUTH_CLIENT_SECRET` and `SFCC_LOGIN_URL`.[^s6]

**Commands.** Command topics use colon syntax: `code:deploy`, `code:activate` and `code:list` for code versions; `instance:upload`, `instance:import` and `instance:export` for site archives; `job:run` and `job:status`; `cartridge:add`; the `sandbox:*` family; and Account Manager administration through `user:*`, `role:*`, `org:*` and `client:*`, plus `slas:*` for SLAS tenants and clients.[^s6]

**Typical pipeline.** Salesforce's On-Demand Sandbox guide still walks through sfcc-ci end to end: authenticate, run `sandbox:create`, zip the cartridges into a file named exactly like its top-level folder, run `code:deploy` then `code:activate`, upload and import a site archive, and finish with a search-index job via `job:run`.[^s3] Trailhead's CI module uses the same sequence and advises keeping the client secret in a secured pipeline variable such as a GitHub secret.[^s4]

## Limits and gotchas

- Uploads to staging require a client certificate as a second factor, and Trailhead suggests a per-user certificate that sfcc-ci can present, stored apart from its password.[^s5]
- Sandbox creation in synchronous mode polls for up to 10 minutes by default; `SFCC_SANDBOX_API_POLLING_TIMEOUT` changes the limit.[^s6]
- Trailhead's command table names `code:upload`, but its own example and the npm README use `code:deploy`; trust the latter.[^s4][^s6]
- Older docs still show sfcc-ci without a deprecation notice, so check the migration guide before building anything new on it.[^s3][^s1]

## Migrating to the B2C CLI

Salesforce says the B2C CLI follows sfcc-ci conventions and environment variables and urges sfcc-ci users to update their CI/CD systems.[^s2] The migration guide maps most commands directly: `code:deploy` becomes `b2c code deploy`, `instance:upload` becomes `b2c webdav put`, `instance:import` becomes `b2c content import`, `job:status` becomes `b2c job wait`, and `sandbox:*` becomes `b2c sandbox <verb>`; colon-style forms are accepted as aliases.[^s1] The old `SFCC_OAUTH_*` variables still work alongside new names like `SFCC_CLIENT_ID`, and `dw.json` remains supported.[^s1] The main behavioural change is authentication: the B2C CLI is stateless by default and never saves the client secret, so `client:auth:renew` has no counterpart and scripts simply re-authenticate.[^s1]

## Connections

sfcc-ci sits under **B2C Commerce** and the **application lifecycle management** toolchain, and it was a building block of **continuous integration** for B2C storefronts such as **SFRA** sites.[^s4][^s5] It **depends on Account Manager** for API clients and roles, and it **integrates with OCAPI**, which it wraps.[^s4][^s6] Much of what it automates can otherwise be done by hand in **Business Manager**.[^s4] It is **replaced by** the **B2C CLI**, which also adds On-Demand **sandbox cloning** that sfcc-ci never offered.[^s1][^s2]

## Sources

[^s1]: Salesforce Commerce Cloud, "Migrating from sfcc-ci" (Agentic B2C Developer Toolkit). https://salesforcecommercecloud.github.io/b2c-developer-tooling/guide/sfcc-ci-migration.html (accessed 2026-12-20)
[^s2]: Salesforce Developers Blog, "Introducing the B2C Commerce CLI and On-Demand Sandbox Cloning" (April 2026). https://developer.salesforce.com/blogs/2026/04/introducing-the-b2c-commerce-cli-and-on-demand-sandbox-cloning (accessed 2026-12-20)
[^s3]: Salesforce Developers, "Develop With Your On-Demand Sandbox" (B2C Commerce). https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-develop-with-on-demand-sandbox.html (accessed 2026-12-20)
[^s4]: Trailhead, "Automate Data Import and Upload in Integration Process". https://trailhead.salesforce.com/es/content/learn/modules/b2c-build-processes-and-tests-for-technical-architects/b2c-automate-import-and-upload-during-integration (accessed 2026-12-20)
[^s5]: Trailhead, "Understanding Continuous Integration and Its Benefits". https://trailhead.salesforce.com/es-MX/content/learn/modules/b2c-build-processes-and-tests-for-technical-architects/b2c-explore-continuous-integration (accessed 2026-12-20)
[^s6]: npm, "sfcc-ci" package README. https://www.npmjs.com/package/sfcc-ci (accessed 2026-12-20)
