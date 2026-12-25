---
id: kt:sandbox-refresh
type: Feature
title: Sandbox Refresh
aliases: [refresh a sandbox, refreshing a sandbox, sandbox refresh interval, sf org refresh sandbox, Auto Activate sandbox]
domain: devops-and-alm
summary: >-
  Re-copying an existing sandbox from its source org (production or another sandbox) so it matches the source again,
  subject to a per-type minimum interval, with optional auto-activation and a new org ID each time.
release: "Winter '27"
status: current
broader: [kt:sandbox-types, kt:environment-strategy]
related: [kt:sandbox-cloning, kt:sandbox-templates, kt:sandboxpostcopy-interface, kt:single-sign-on-saml, kt:data-mask-and-seed]
relations:
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:sandbox-types}
sources:
  - id: s1
    title: "Refresh Your Sandbox"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.data_sandbox_refresh.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "org refresh sandbox (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_org_refresh_sandbox.html
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "SSO (Single Sign-On) SAML Settings Behavior During Sandbox Refresh — What Is Copied and What Changes"
    publisher: Salesforce Help (Knowledge Article 000385851)
    url: https://help.salesforce.com/s/articleView?id=000385851&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "What is a Salesforce Sandbox?"
    publisher: Salesforce
    url: https://www.salesforce.com/platform/sandboxes-environments/salesforce-sandbox-guide/
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
exam_checked: 2026-12-25
---

# Sandbox Refresh

A sandbox refresh re-copies an existing sandbox from its source org so that it matches the source again, instead of deleting the sandbox and creating a new one.[^s1] For a sandbox copied from production the refresh brings over current metadata; for a sandbox built from a template or cloned from another sandbox, data is refreshed along with metadata.[^s1] Teams use it to pull production changes back into development, test and staging environments, which drift as soon as they are created.[^s4]

## Refresh intervals

Each sandbox type has a minimum gap between refreshes, counted from when the previous create or refresh was requested.[^s1]

| Sandbox type | Minimum interval[^s1] |
|---|---|
| Developer | 1 day |
| Developer Pro | 1 day |
| Partial Copy | 5 days |
| Full | 29 days |

The 29-day cadence of Full sandboxes is the constraint that shapes most release calendars, because a staging environment can only be brought back in line with production roughly once a month.[^s4][^s1]

## How it works

In Setup, an admin searches Quick Find for **Sandboxes** and clicks **Refresh** next to the sandbox.[^s1] The refresh dialog repeats the creation options: name and description, the **Create From** source, the sandbox type (a cloned sandbox cannot change type), and the data to copy.[^s1] Partial Copy needs a sandbox template; Full can copy all object data or a template-based subset, with optional field history and Chatter data, and Developer and Developer Pro can take a storage upgrade.[^s1] The same dialog accepts a `SandboxPostCopy` Apex class and a public group that controls who gets access.[^s1] Refreshing requires the Manage Sandboxes permission, or Manage Dev Sandboxes for Developer and Developer Pro sandboxes only.[^s1]

Activation is the step that swaps the new copy in. With **Auto Activate** selected, the refreshed sandbox is activated as soon as the copy finishes and no activation email is sent; without it, Salesforce emails the requester when the copy is ready to activate.[^s1] A refreshed copy that is never activated is deleted after 30 days, with at least two warning emails first.[^s1]

From the command line, `sf org refresh sandbox --name <sandbox> --target-org <production>` requests the refresh; the target org is the production org that owns the sandbox licence.[^s2] Auto-activation is the CLI default and `--no-auto-activate` turns it off.[^s2] A `--definition-file` can change configuration such as the licence type or template on the way, and `--source-sandbox-name` or `--source-id` (mutually exclusive) repoints the sandbox at another sandbox of the same production org.[^s2] The command polls for 30 minutes by default; `--async` returns a job ID that `sf org resume sandbox` can pick up later.[^s2] A sandbox cannot be renamed by refreshing it; it must be deleted and recreated.[^s2]

## Gotchas

- **New org ID every time.** The org ID changes on each refresh, so hard-coded IDs and anything keyed to the old org ID break.[^s1][^s3]
- **Instance can move.** A refresh can land the sandbox on a different instance, so Trust notification subscriptions may need updating.[^s1]
- **SAML SSO is switched off.** SAML settings and certificates are copied, but the recipient URL now points at the sandbox My Domain, so SAML is disabled until an admin re-enables it and updates the identity provider.[^s3]
- **Admin lockout recovery.** If SSO users are locked out, they can log in at test.salesforce.com with their production password as of the refresh.[^s3]
- **Emails are invalidated.** Copied user emails get an `.invalid` suffix, which an admin removes for users who need password resets.[^s3]
- **Copy time grows with access scope.** Granting sandbox access to all active users, an option for Partial Copy and Full, can lengthen the copy.[^s1]
- **Hyperforce copy method.** On Hyperforce a refresh may use Quick Create or fall back to the legacy copy method.[^s1]

## When to use it

Refresh when a sandbox should mirror its source again: before a UAT cycle, after a major production release, or to reset a polluted test environment.[^s4] Plan Full refreshes around the 29-day limit and pair them with a post-copy script and data masking so the refreshed copy is safe and usable without manual steps.[^s1] When a team needs an additional environment rather than a reset one, cloning or creating a new sandbox is the alternative, since a refresh replaces the existing copy.[^s1][^s2]

## Connections

- **broader → Sandbox Types, Environment Strategy:** a refresh is an operation on one of the sandbox types and a recurring step in keeping an environment strategy in line with production.[^s1][^s4]
- **dependsOn → Sandbox Types:** the sandbox's type sets its minimum refresh interval and the data options offered.[^s1]
- **configuredVia → Salesforce CLI:** `sf org refresh sandbox` requests, re-sources and monitors refreshes outside Setup.[^s2]
- **related → Sandbox Cloning, Sandbox Templates:** a cloned sandbox refreshes from its source sandbox, and templates pick the data for Partial Copy and template-based Full refreshes.[^s1][^s2]
- **related → SandboxPostCopy Interface, Data Mask & Seed:** a post-copy class automates setup after each refresh, and masking keeps refreshed data safe.[^s1]
- **related → Single Sign-On (SAML):** SAML is disabled by a refresh and must be re-enabled and pointed at the new sandbox.[^s3]

## Sources

[^s1]: Salesforce Help, "Refresh Your Sandbox." https://help.salesforce.com/s/articleView?language=en_US&id=platform.data_sandbox_refresh.htm&amp=&type=5 (accessed 2026-12-11)
[^s2]: Salesforce Developers, "org refresh sandbox" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_org_refresh_sandbox.html (accessed 2026-12-11)
[^s3]: Salesforce Help, "SSO (Single Sign-On) SAML Settings Behavior During Sandbox Refresh — What Is Copied and What Changes" (KB 000385851). https://help.salesforce.com/s/articleView?id=000385851&language=en_US&type=1 (accessed 2026-12-11)
[^s4]: Salesforce, "What is a Salesforce Sandbox?" https://www.salesforce.com/platform/sandboxes-environments/salesforce-sandbox-guide/ (accessed 2026-12-11)
