---
id: kt:integration-environment-configuration
type: Pattern
title: Integration Environment Configuration
aliases: [per-environment integration configuration, environment-specific endpoints, sandbox vs production integration settings, integration config per org]
domain: integration
summary: >-
  The practice of keeping an integration's code and metadata identical across sandboxes and production while
  the parts that differ per org, such as endpoint URLs, credentials and tokens, live in per-org configuration
  like named credentials, protected custom metadata or deploy-time string replacement.
release: "Winter '27"
status: current
broader: [kt:environment-strategy, kt:integration-security]
related: [kt:sandbox-refresh, kt:sandboxpostcopy-interface]
relations:
  - {predicate: dependsOn, object: kt:named-credentials}
  - {predicate: configuredVia, object: kt:metadata-string-replacement}
  - {predicate: configuredVia, object: kt:custom-metadata-types}
  - {predicate: consumedBy, object: kt:second-generation-managed-packages}
sources:
  - id: s1
    title: "Named Credentials as Callout Endpoints (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_named_credentials.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Get Started with Named Credentials"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/named-credentials/guide/get-started.html
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Package Named Credentials (Named Credentials Packaging Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/named-credentials/guide/nc-package-credentials.html
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "Protect Secrets Using Platform Features (Secure Secrets Storage)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/secure-secrets-storage/protect-secrets-using-platform-features
    type: official-learning
    accessed: 2026-12-31
  - id: s5
    title: "Replace Strings in Code Before Deploying or Packaging (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-string-replace.html
    type: official-docs
    accessed: 2026-12-31
  - id: s6
    title: "Domain Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apex/apex_class_System_Domain.htm
    type: official-docs
    accessed: 2026-12-31
created: 2026-12-31
---

# Integration Environment Configuration

Integration environment configuration is the design discipline of separating what an integration *does* from *where it points*. The Apex classes, flows and External Services definitions stay the same in every org on the release path, while endpoint URLs, authentication settings and secrets are held in configuration that each sandbox and production org owns separately. On Salesforce the main tool is the named credential: Salesforce's Apex guide describes creating a named credential with the same name in each org, each holding a different endpoint, so one callout definition deploys everywhere without code that checks which environment it is running in.[^s1]

## How it works

A named credential holds the callout endpoint and transport protocol, and points to an external credential that holds the authentication protocol and principals; several named credentials can share one external credential.[^s2] Apex refers to it only by name, as `callout:Name/path`, and Salesforce performs the authentication, so code never embeds a host name or a password, and a remote site setting isn't needed for that endpoint.[^s1] Named credentials serve Apex callouts, external data sources and External Services, so the same separation covers code and declarative integrations.[^s2]

Values that aren't endpoints or credentials, such as a partner ID, a feature switch or an API version string, need another per-org store. Trailhead's secret-storage module compares the options. Protected custom metadata moves with deployments and needs no post-install step, which suits a common value that should arrive in production as it was tested. Protected custom settings package only their definitions, so their values must be filled in by Apex, an API script or by hand in each org. Custom settings are the better fit when a value changes often and must take effect at once, because metadata deployments are queued, or when a value varies by profile or user.[^s4]

When the metadata itself must differ, the Salesforce CLI can rewrite it at deploy time. `replacements` entries in `sfdx-project.json` swap a string or regex match in chosen files for an environment variable's value or a file's contents, and can be limited to runs where a given variable has a given value. Salesforce's own example swaps a test endpoint in a named credential for the production one.[^s5] The swap happens while source is converted for `project deploy start` or `package version create`, and the project files are never changed.[^s5]

When code genuinely needs to know where it runs, `System.Domain` returns the sandbox name for a sandbox domain and null for production through `getSandboxName()`.[^s6] Treat that as a guard, such as refusing to send to a live payment API from a sandbox, not as the main way to choose endpoints.[^s1]

## Limits and gotchas

- **Tokens and certificates don't travel.** External credential certificates and access tokens can't be packaged; each org's principals must be populated separately, for example through the Connect API.[^s2][^s3]
- **Packaged endpoints are locked by default.** Since February 2026, packaged named credentials default to developer control: after install the subscriber can't edit their URL or authentication unless the developer enables subscriber control (`SubscriberMode`).[^s3]
- **Namespace access.** For managed packages, a subscriber-created named credential must list the package namespace as allowed before packaged Apex can call it; credentials installed in the same package don't need this.[^s3]
- **Unset variables fail the deploy.** With `replaceWithEnv`, a missing variable is an error unless `allowUnsetEnvVariable` is true, in which case the string is removed.[^s5]
- **Replacement scope.** String replacement doesn't work with `project deploy start --metadata-dir`, and broad globs over many files can slow deployments.[^s5]
- **Legacy named credentials** are deprecated and will be discontinued, so new per-environment setups should use the extensible named and external credentials.[^s2]

## When to use it (and when not)

Use per-org named credentials whenever a callout target differs between environments; this is the default and keeps the deployable unit identical from sandbox to production.[^s1] Add protected custom metadata for non-secret settings that should be version-controlled and promoted with the release, and protected custom settings for values that operations staff rotate in place.[^s4] Reserve CLI string replacement for metadata that has no per-org slot, because it ties correct behaviour to the pipeline's environment variables.[^s5]

## Connections

The pattern sits under **environment strategy**, which defines the org landscape, and under **integration security**, because it keeps secrets out of code.[^s4] It **depends on** **named credentials**, the per-org container for endpoints and authentication.[^s1][^s2] It is **configured via** **metadata string replacement** for deploy-time differences[^s5] and via **custom metadata types** for promoted, non-secret settings.[^s4] It is **consumed by** **second-generation managed packages**, whose packaged credentials need per-org principals.[^s3] It is **related** to **sandbox refresh** and the **SandboxPostCopy interface**, the points in a sandbox's lifecycle where its per-org values need to be set again; the sandbox-name check above is one way such automation can tell the orgs apart.[^s6]

## Sources

[^s1]: Salesforce Developers, "Named Credentials as Callout Endpoints". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_named_credentials.htm (accessed 2026-12-31)
[^s2]: Salesforce Developers, "Get Started with Named Credentials". https://developer.salesforce.com/docs/platform/named-credentials/guide/get-started.html (accessed 2026-12-31)
[^s3]: Salesforce Developers, "Package Named Credentials". https://developer.salesforce.com/docs/platform/named-credentials/guide/nc-package-credentials.html (accessed 2026-12-31)
[^s4]: Trailhead, "Protect Secrets Using Platform Features". https://trailhead.salesforce.com/content/learn/modules/secure-secrets-storage/protect-secrets-using-platform-features (accessed 2026-12-31)
[^s5]: Salesforce Developers, "Replace Strings in Code Before Deploying or Packaging". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-string-replace.html (accessed 2026-12-31)
[^s6]: Salesforce Developers, "Domain Class". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apex/apex_class_System_Domain.htm (accessed 2026-12-31)
