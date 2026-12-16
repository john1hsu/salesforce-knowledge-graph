---
id: kt:package-installation
type: Feature
title: Package Installation
aliases: [installing a package, install a package, package install, sf package install, force:package:install, installation URL, Install for Admins Only]
domain: devops-and-alm
summary: >-
  Adding a managed, unlocked or unmanaged package version to a Salesforce org, either through an installation URL
  or AgentExchange listing in the browser or with sf package install, choosing which profiles get access and, for
  unlocked packages, how removed components are handled on upgrade.
release: "Winter '27"
status: current
broader: [kt:unlocked-packages, kt:second-generation-managed-packages, kt:first-generation-managed-packages]
related: [kt:install-request-approvals, kt:package-uninstall, kt:package-installation-keys, kt:post-install-scripts, kt:push-upgrades, kt:license-management-app]
relations:
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:remote-site-settings}
  - {predicate: dependsOn, object: kt:apex-testing}
  - {predicate: integratesWith, object: kt:agentexchange}
  - {predicate: contrastsWith, object: kt:package-uninstall}
sources:
  - id: s1
    title: "Installing Packages (Application Installation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/appexchange-install-installation.html
    type: official-docs
    accessed: 2026-12-09
  - id: s2
    title: "Install a Managed Package (First-Generation Managed Packaging Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/packaging-install.html
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "package install (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_install.html
    type: official-docs
    accessed: 2026-12-09
  - id: s4
    title: "Upgrade a Version of an Unlocked Package (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-unlocked-pkg-install-pkg-upgrade.html
    type: official-docs
    accessed: 2026-12-09
  - id: s5
    title: "Install an AgentExchange Solution (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/appexchange-solutions/install-appexchange-solution
    type: official-learning
    accessed: 2026-12-09
created: 2026-12-09
---

# Package Installation

Package installation is how a subscriber org receives a package version: the components a publisher or internal
team packaged are deployed into the org, access is granted to chosen profiles, and any licences, remote sites and
post-install steps are set up.[^s1] The same version (a `04t` ID) can be installed through a browser flow, from an
installation URL or an AgentExchange listing, or from the command line with `sf package install`, which also works
for second-generation managed and unlocked packages in CI pipelines.[^s2][^s3]

## Installing in the browser

From AgentExchange, an admin clicks **Get It Now**, picks the target environment and confirms; Get It Now targets
production, while sandboxes are reached through the listing's **Try It** path.[^s1] A package built by a team or
partner can also be installed by opening its installation URL and logging in to the target org.[^s2] The installer
needs the **Download AgentExchange Packages** permission, and the flow is available in Group, Professional,
Enterprise, Performance, Unlimited and Developer editions.[^s1] Trailhead's walkthrough follows the same path into a
Playground: Get It Now, choose production, Confirm and Install, pick a security option, then Done.[^s5]

During the wizard the installer:

- enters the publisher's password if the version is protected by an installation key;[^s1]
- reviews the package components and the API access the package's components will be granted;[^s1][^s2]
- approves any remote site settings the package needs, after checking what data will be sent to those sites;[^s2]
- for unmanaged packages, may let Salesforce resolve component naming conflicts automatically.[^s1]

## Choosing who gets access

In Enterprise, Unlimited, Performance and Developer editions the wizard asks for a security level.[^s1]
**Install for Admins Only** grants access to the installer's profile and any profile with Customize Application;
**Install for All Users** grants access to all internal custom profiles; **Install for Specific Profiles** sets Full
Access or No Access per custom profile.[^s1] Standard profiles and portal or partner profiles get no access under
these options.[^s1] Group and Professional editions skip the step, as does a package with no custom objects, and
access is then full.[^s1] Admins Only is the narrow, safe choice when only the installer needs the app, which is why
Trailhead uses it in a single-user Playground.[^s5]

## Installing from the CLI

`sf package install --package <04t ID or alias> --target-org <org>` installs a version without the browser.[^s3]
Key flags, with defaults from the command reference:

- `--security-type` takes `AdminsOnly` (default) or `AllUsers`; there is no per-profile value on the command.[^s3]
- `--installation-key` supplies the key for a protected version, and `--no-prompt` skips confirmation of remote sites and CSP sites.[^s3]
- `--wait` and `--publish-wait` default to 0 minutes; raise them so a pipeline waits for a freshly created version and for the result.[^s3]
- `--apex-compile` (`all` by default, or `package`) applies only to unlocked packages, and production orgs compile all Apex anyway.[^s3][^s4]

## Upgrades and gotchas

Installing a newer version over an older one is an upgrade. For unlocked packages, new metadata is added,
same-named components are overwritten, and components removed from the new version are handled by
`--upgrade-type`: `Delete` removes them (except custom objects and fields) when nothing depends on them,
`DeprecateOnly` leaves them in place marked deprecated, and the default `Mixed` deletes some and deprecates the
rest.[^s3][^s4] Data in custom objects and fields is always deprecated rather than deleted.[^s4] Installing a lower
version over a higher one is possible but is not a true rollback.[^s4]

Other points to plan for:

- Only one person in an org can install or upload a package at a time.[^s1]
- A package that contains Apex runs the org's unit tests during install, and failures from inactive components can block it unless the installer proceeds anyway.[^s1]
- Afterwards, assign the package's permission sets and, for managed packages, licences via Manage Licenses, which needs Salesforce Classic.[^s1][^s2]

## Connections

Installation is the subscriber-side step of **unlocked**, **second-generation** and **first-generation managed
packages**, and its reverse is **package uninstall**.[^s1][^s4] Protected versions require **package installation
keys**.[^s3] The flow approves **remote site settings** and depends on passing **Apex tests**, and managed packages
add licences that the installer manages afterwards.[^s1][^s2] Publishers have their own routes to subscribers,
such as **post-install scripts**, **push upgrades** and the **License Management App**, which complement this
subscriber-side step. **AgentExchange** is the storefront most public installs
start from, and **Salesforce CLI** drives scripted installs.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "Installing Packages" (Application Installation Guide). https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/appexchange-install-installation.html (accessed 2026-12-09)
[^s2]: Salesforce Developers, "Install a Managed Package" (First-Generation Managed Packaging Developer Guide). https://developer.salesforce.com/docs/platform/pkg1-dev/guide/packaging-install.html (accessed 2026-12-09)
[^s3]: Salesforce Developers, "package install" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_install.html (accessed 2026-12-09)
[^s4]: Salesforce Developers, "Upgrade a Version of an Unlocked Package" (Salesforce DX Developer Guide). https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-unlocked-pkg-install-pkg-upgrade.html (accessed 2026-12-09)
[^s5]: Trailhead, "Install an AgentExchange Solution". https://trailhead.salesforce.com/content/learn/modules/appexchange-solutions/install-appexchange-solution (accessed 2026-12-09)
