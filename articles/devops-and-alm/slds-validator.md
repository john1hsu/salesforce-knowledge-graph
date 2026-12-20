---
id: kt:slds-validator
type: Tool
title: SLDS Validator
aliases: [Salesforce Lightning Design System Validator, SLDS Validator for VS Code, Lightning Design System Validator]
domain: devops-and-alm
summary: >-
  A Salesforce VS Code extension, shipped in the Salesforce Extension Pack, that checks HTML, CSS and component
  markup inline against Salesforce Lightning Design System (SLDS 1 and SLDS 2) guidelines, offering quick fixes,
  autocomplete, mobile-readiness checks and SARIF reports; Salesforce now recommends SLDS Linter for SLDS 2 work.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management, kt:salesforce-lightning-design-system]
related: [kt:lightning-web-components, kt:aura-components, kt:salesforce-dx, kt:salesforce-mobile-app]
relations:
  - {predicate: partOf, object: kt:salesforce-extensions-for-vs-code}
  - {predicate: alternativeTo, object: kt:slds-linter}
  - {predicate: dependsOn, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "SLDS Validator Overview"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-validator/guide/overview.html
    type: official-docs
    accessed: 2026-12-20
  - id: s2
    title: "Set Up SLDS Validator"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-validator/guide/set-up.html
    type: official-docs
    accessed: 2026-12-20
  - id: s3
    title: "Scan Your Code with SLDS Validator"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-validator/guide/scan-your-code.html
    type: official-docs
    accessed: 2026-12-20
  - id: s4
    title: "Customize SLDS Validator"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-validator/guide/customize.html
    type: official-docs
    accessed: 2026-12-20
  - id: s5
    title: "Interpret Your Results (SLDS Validator)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-validator/guide/interpret-your-results.html
    type: official-docs
    accessed: 2026-12-20
  - id: s6
    title: "SLDS Validator Release Notes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-validator/guide/release-notes.html
    type: official-docs
    accessed: 2026-12-20
  - id: s7
    title: "Use Mobile Validation with Salesforce Lightning Design System"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-offline/guide/ux-extensions-slds-validation.html
    type: official-docs
    accessed: 2026-12-20
  - id: s8
    title: "Get Started with SLDS Linter"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-linter/guide/get-started-intro.html
    type: official-docs
    accessed: 2026-12-20
created: 2026-12-20
---

# SLDS Validator

SLDS Validator is a Visual Studio Code extension from Salesforce that scans code as you type and checks it against a database of Salesforce Lightning Design System (SLDS) guidelines.[^s1] It looks at HTML, CSS and component markup (`.cmp`) files and supports both SLDS 1 and SLDS 2, suggesting recommended design tokens, styling hooks and utility classes instead of hard-coded values.[^s1] It is not a standalone download: you get it by installing the Salesforce Extension Pack.[^s2]

## How it works

Setup needs Salesforce CLI, a Salesforce DX project (with an `sfdx-project.json` for the full feature set), a Java Development Kit (version 11, 17, 21 or later) and VS Code 1.90.0 or later; a SARIF viewer extension is needed to read its bulk reports.[^s2] Once installed, it underlines recommendations in your files. Hovering over one shows a description with **View Problem** and **Quick Fix** links, and a quick fix lets you pick a replacement value.[^s3] Typing `--slds`, `.slds` or `slds-` triggers autocomplete for SLDS hooks and classes.[^s3] Other listed features are syntax highlighting, context awareness and bulk report generation.[^s1]

Results fall into recommendation categories. For SLDS 2 uplift, it flags `--lwc` custom properties to migrate to global styling hooks, Aura design tokens (`t(...)`, `token(...)`) that SLDS 2 doesn't support, older `--sds` hooks to replace with `--slds` equivalents, and BEM-style class names, which SLDS no longer uses.[^s5] Release 2.0.12 (March 2025) split BEM, deprecated and density findings into separate categories in VS Code and in SARIF reports.[^s6]

## Configuration

Settings live under **Settings > SLDS Validator**, or in the Command Palette by searching "SLDS:".[^s4] SLDS 2 checks are off until you run **SLDS: Enable SLDS 2 validation**. To cut noise, you can switch off the Deprecated and Design Token suggestions.[^s4] Other documented settings include Auto Suggest, BEM Naming, Color Contrast, Density, Invalid, Mobile Validation, Override and an option to scan only Salesforce DX files.[^s4]

**Mobile validation** (version 1.4.7 or later) checks HTML and CSS for mobile readiness. It warns about font sizes below 14 px (or the equivalent token, pt, em/rem or percentage), truncated labels that should wrap instead, and missing labels on clickable images, button icons and form elements.[^s7] Release 2.0.11 (February 2025) turned this rule back on.[^s6]

## Limits and gotchas

- It is an editor extension, so it gives inline feedback to one developer at a time. Unlike SLDS Linter, it is not an npm package you can run in a CI pipeline.[^s1][^s8]
- The Java and DX-project prerequisites come from the Extension Pack. Without a DX project, some features are not available.[^s2]
- SLDS 2 validation is opt-in. A clean result with the default settings does not mean the code is ready for SLDS 2.[^s4]
- Salesforce's mobile validation guide now recommends SLDS Linter, which it calls the latest code analysis tool for SLDS 2.[^s7]

## SLDS Validator vs. SLDS Linter

Salesforce documents both tools as scanners for SLDS code. It lists SLDS Linter's advantages as quicker setup, bulk fixes with one command, integration with Salesforce Code Analyzer, and support for moving code to SLDS 2.[^s8] In practice, the Validator helps with hover hints and autocomplete while you write markup. The Linter is better for checking a whole repository or migrating to SLDS 2 at scale.[^s8] No formal retirement notice for the Validator was found, so it is still listed as current.[^s1][^s6]

## Connections

SLDS Validator is a tool for the **Salesforce Lightning Design System** and part of **application lifecycle management** as a quality check during development.[^s1] It is **part of** the **Salesforce Extensions for VS Code** pack and **depends on** **Salesforce CLI** and a **Salesforce DX** project.[^s2] It checks the markup and CSS of **Lightning Web Components** and **Aura components**, and its mobile rules target the **Salesforce mobile app**.[^s1][^s7] It is an **alternative to** **SLDS Linter**, the tool Salesforce now recommends for SLDS 2.[^s7][^s8]

## Sources

[^s1]: Salesforce Developers, "SLDS Validator Overview". https://developer.salesforce.com/docs/platform/slds-validator/guide/overview.html (accessed 2026-12-20)
[^s2]: Salesforce Developers, "Set Up SLDS Validator". https://developer.salesforce.com/docs/platform/slds-validator/guide/set-up.html (accessed 2026-12-20)
[^s3]: Salesforce Developers, "Scan Your Code with SLDS Validator". https://developer.salesforce.com/docs/platform/slds-validator/guide/scan-your-code.html (accessed 2026-12-20)
[^s4]: Salesforce Developers, "Customize SLDS Validator". https://developer.salesforce.com/docs/platform/slds-validator/guide/customize.html (accessed 2026-12-20)
[^s5]: Salesforce Developers, "Interpret Your Results". https://developer.salesforce.com/docs/platform/slds-validator/guide/interpret-your-results.html (accessed 2026-12-20)
[^s6]: Salesforce Developers, "SLDS Validator Release Notes". https://developer.salesforce.com/docs/platform/slds-validator/guide/release-notes.html (accessed 2026-12-20)
[^s7]: Salesforce Developers, "Use Mobile Validation with Salesforce Lightning Design System". https://developer.salesforce.com/docs/platform/mobile-offline/guide/ux-extensions-slds-validation.html (accessed 2026-12-20)
[^s8]: Salesforce Developers, "Get Started with SLDS Linter". https://developer.salesforce.com/docs/platform/slds-linter/guide/get-started-intro.html (accessed 2026-12-20)
