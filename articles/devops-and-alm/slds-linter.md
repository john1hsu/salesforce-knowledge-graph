---
id: kt:slds-linter
type: Tool
title: SLDS Linter
aliases: ["@salesforce-ux/slds-linter", Salesforce Lightning Design System Linter, eslint-plugin-slds]
domain: devops-and-alm
summary: >-
  Salesforce's npm-distributed linting tool that checks Lightning Web Component and Aura markup and CSS against
  Salesforce Lightning Design System 2 (SLDS 2) rules, reports violations as SARIF or CSV, bulk-fixes many of them,
  and ships its rules inside Salesforce Code Analyzer.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management, kt:salesforce-lightning-design-system]
related: [kt:lightning-web-components, kt:aura-components, kt:continuous-integration-for-salesforce, kt:technical-debt-in-salesforce]
relations:
  - {predicate: integratesWith, object: kt:code-analyzer}
  - {predicate: integratesWith, object: kt:salesforce-extensions-for-vs-code}
  - {predicate: alternativeTo, object: kt:slds-validator}
sources:
  - id: s1
    title: "Get Started with SLDS Linter"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-linter/guide/get-started-intro.html
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Release Notes for SLDS Linter"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-linter/guide/get-started-release-notes.html
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "SLDS Linter Reference: Commands"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-linter/guide/reference-commands.html
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "SLDS Linter Reference: Rules"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-linter/guide/reference-rules.html
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Use SLDS Linter Rules with Salesforce Code Analyzer"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-linter/guide/use-work-with-code-analyzer.html
    type: official-docs
    accessed: 2026-12-03
  - id: s6
    title: "SLDS Linter FAQ"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/slds-linter/guide/support-faq.html
    type: official-docs
    accessed: 2026-12-03
created: 2026-12-03
---

# SLDS Linter

SLDS Linter is an npm package from Salesforce that scans component code against the rules of Salesforce Lightning Design System 2 (SLDS 2) and can apply many fixes across a whole repository in one pass.[^s1] Salesforce positions it for three jobs: keeping SLDS 1 code clean, writing new SLDS 2 code, and migrating SLDS 1 components to SLDS 2. It is the successor-style alternative to the older SLDS Validator. Its documented advantages are quick setup, single-command bulk fixes and integration with Salesforce Code Analyzer.[^s1]

## How it works

The tool runs through `npx @salesforce-ux/slds-linter@latest <command>`, so no global install is required.[^s3] The `lint` command applies the rules to HTML, `.cmp` and CSS files. It accepts a folder or glob such as `"**/{aura,lwc}/**"`, and the `--fix` flag applies automatic fixes.[^s3] The `report` command writes results as SARIF (the default) or CSV, with `-o` choosing the output directory, and `emit` generates configuration files that teams can customise.[^s3] For in-editor feedback, the FAQ says to install the ESLint extension for VS Code and run `emit`, after which violations appear as squiggly underlines.[^s6] Salesforce says the tool works best on Node.js 18.4.0 or later and supports Windows, macOS and Linux.[^s6]

Under the hood the rules are ESLint rules. Release 0.5.0 (August 2025) added support for ESLint 9 flat configuration through the `@salesforce-ux/eslint-plugin-slds` package. Release 1.0.1 (September 2025) moved ten earlier Stylelint-based rules to ESLint, because ESLint 9 can lint CSS.[^s2] Validation draws on Salesforce's `@salesforce-ux/sds-metadata` package, which lists valid hooks and classes.[^s2]

## Rules

The rules reference lists fifteen rules. Fourteen are on by default, and `no-important-tag` must be enabled explicitly.[^s4] Errors mean the code will not work as intended, while warnings flag code that still works but is deprecated.[^s4] The main groups are:

- **Markup rules**: `enforce-bem-usage` replaces double-dash BEM modifiers with the underscore form, and `modal-close-button-issue` corrects modal close-button variants.[^s4]
- **Hook migration**: `lwc-token-to-slds-hook` swaps `--lwc` design tokens for `--slds` global styling hooks, keeping the token as fallback. `enforce-sds-to-slds-hooks` renames `--sds` hooks.[^s4]
- **Hardcoded values**: `no-hardcoded-values-slds2` flags literal colours, spacing, sizing, borders, shadows and font values on a fixed list of CSS properties and suggests a hook with the literal as fallback.[^s4]
- **Hygiene**: rules forbid overriding SLDS classes, using private or unsupported hooks, putting custom hooks in the `--slds` namespace, and leaving `@sldsValidatorAllow` annotations.[^s4]

## Limits and gotchas

- The documentation pages disagree with each other on some details, so check the installed version's own output before relying on them. Examples are the name of the file `emit` writes and the severity of a few rules.[^s3][^s2][^s4]
- Releases are frequent, and running `@latest` means a CI pipeline can pick up new rules without notice. Pin a version when builds must be reproducible.[^s1][^s2]
- Autofix rewrites styles to hooks with fallbacks. It does not redesign components, so visual review under the Cosmos theme is still needed.[^s1][^s4]

## When to use it (and when not)

Use SLDS Linter before moving an org to SLDS 2, and in pull-request checks for any repository with custom LWC or Aura CSS. The `report` command produces a SARIF or CSV file that a pipeline can keep as a build artifact.[^s1][^s3] Teams that already run Code Analyzer usually don't need a separate step. Since release 1.0.2 the SLDS rules ship in Code Analyzer's default ESLint configuration, tagged `SLDS`. You can list them with `sf code-analyzer rules --rule-selector SLDS` and run them with `--rule-selector eslint:slds`.[^s2][^s5] Use the standalone npx tool when you want its bulk `--fix` and the dedicated SARIF or CSV report.[^s3]

## Connections

SLDS Linter is part of the tooling around the Salesforce Lightning Design System (`kt:salesforce-lightning-design-system`) and sits in application lifecycle management (`kt:application-lifecycle-management`) as a quality gate.[^s1] It checks the styling of Lightning Web Components (`kt:lightning-web-components`) and Aura components (`kt:aura-components`) by linting `lwc` and `aura` folders.[^s3] Its rules run inside Salesforce Code Analyzer (`kt:code-analyzer`) from the CLI or the VS Code extension (`kt:salesforce-extensions-for-vs-code`).[^s5] SLDS Validator (`kt:slds-validator`) is the older alternative it is compared with.[^s1] Its reports fit continuous integration pipelines (`kt:continuous-integration-for-salesforce`), and burning down its warnings is one concrete way to pay down UI technical debt (`kt:technical-debt-in-salesforce`).[^s3][^s4]

## Sources
[^s1]: Salesforce Developers, "Get Started with SLDS Linter". https://developer.salesforce.com/docs/platform/slds-linter/guide/get-started-intro.html (accessed 2026-12-03)
[^s2]: Salesforce Developers, "Release Notes for SLDS Linter". https://developer.salesforce.com/docs/platform/slds-linter/guide/get-started-release-notes.html (accessed 2026-12-03)
[^s3]: Salesforce Developers, "SLDS Linter Reference: Commands". https://developer.salesforce.com/docs/platform/slds-linter/guide/reference-commands.html (accessed 2026-12-03)
[^s4]: Salesforce Developers, "SLDS Linter Reference: Rules". https://developer.salesforce.com/docs/platform/slds-linter/guide/reference-rules.html (accessed 2026-12-03)
[^s5]: Salesforce Developers, "Use SLDS Linter Rules with Salesforce Code Analyzer". https://developer.salesforce.com/docs/platform/slds-linter/guide/use-work-with-code-analyzer.html (accessed 2026-12-03)
[^s6]: Salesforce Developers, "SLDS Linter FAQ". https://developer.salesforce.com/docs/platform/slds-linter/guide/support-faq.html (accessed 2026-12-03)
