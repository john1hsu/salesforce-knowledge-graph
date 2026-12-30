---
id: kt:live-preview
type: Tool
title: Live Preview
aliases: [Local Dev, LWC Local Dev, Lightning Local Dev, Live Component Preview, sf lightning dev, Lightning Preview, Local Dev (Beta)]
domain: devops-and-alm
summary: >-
  Salesforce CLI tooling (formerly Local Dev) that serves Lightning web components from a local dev server and
  hot-swaps saved changes into a running Lightning Experience app, Experience Cloud LWR site, mobile app or
  isolated component preview, without deploying to the org.
release: "Winter '27"
status: current
exam_checked: 2026-12-30
broader: [kt:salesforce-dx, kt:lightning-web-components]
related: [kt:salesforce-extensions-for-vs-code, kt:lwc-jest-testing, kt:scratch-orgs, kt:experience-cloud, kt:salesforce-mobile-app, kt:static-resources]
relations:
  - {predicate: dependsOn, object: kt:salesforce-cli}
  - {predicate: alternativeTo, object: kt:lwc-local-development-server}
sources:
  - id: s1
    title: "Run a Live Component Preview (Lightning Web Components Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/get-started-test-components.html
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "lightning dev app (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_lightning_dev_app.html
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "lightning dev component (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_lightning_dev_component.html
    type: official-docs
    accessed: 2026-12-04
  - id: s4
    title: "lightning dev site (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_lightning_dev_site.html
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Test Your Component Using Live Preview (Trailhead project step)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/set-up-your-lightning-web-components-developer-tools/preview-your-component-using-local-dev
    type: official-learning
    accessed: 2026-12-04
  - id: s6
    title: "Develop LWC at Lightning Speed with the New Local Dev Experience"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/10/develop-lwc-at-lightning-speed-with-the-new-local-dev-experience
    type: official-blog
    accessed: 2026-12-04
  - id: s7
    title: "The Salesforce Developer's Guide to the Winter '26 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/09/winter26-developers
    type: official-blog
    accessed: 2026-12-04
  - id: s8
    title: "Set Up LWC Local Development (Salesforce Extensions for Visual Studio Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/set-up-lwc-local-dev.html
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
---

# Live Preview

**Live Preview** is Salesforce's real-time preview tooling for Lightning web components (LWC). A developer edits component source locally, saves, and sees the change in the browser without running a deploy or reloading the page. It previews components in three contexts: on their own, inside a Lightning Experience app, or inside an Experience Cloud site built on Lightning Web Runtime (LWR).[^s1] The feature was launched as **Local Dev (beta)** at Dreamforce 2024 and was renamed Live Preview in Spring '26. The CLI reference pages still use the Local Dev name, so expect both in documentation.[^s1][^s6]

## How it works

Opening a preview loads the app in a dev preview mode that includes a hot module replacement (HMR) client. A local dev server watches the project's LWC folders, and the browser talks to it over an authenticated WebSocket. When a file changes, the server recompiles the affected components and pushes them to the page. The page is not fully reloaded, so component state survives, and HMR activity is logged to the browser console. Salesforce's launch post estimated a saving of three to ten seconds per component update compared with deploying.[^s6]

Live Preview ships with Salesforce CLI, which installs its plugin automatically. Run `sf update` first to get current commands. The project needs an `lwc` directory, normally under `force-app/main/default`. The first run asks whether to enable the feature in the org, and enabling it needs the View Setup and Customize Application permissions.[^s1] For scratch orgs the launch post also documents an `enableLightningPreviewPref` setting in the scratch org definition file.[^s6]

## Commands and targets

- `sf lightning dev app` previews a Lightning Experience app. `--device-type` chooses desktop, ios or android, and `--device-id` chooses a simulator.[^s1][^s2]
- `sf lightning dev site` previews an Experience Builder LWR site on desktop only. The site must be published, and `--get-latest` refreshes the locally cached copy.[^s1][^s4]
- `sf lightning dev component` opens one component in isolation, with resizing, a Performance Mode and a sidebar of project components.[^s1][^s3]
- In VS Code, the command **SFDX: Open in Lightning Preview** previews a single LWC or React component through an extension.[^s1]

Every CLI command takes `--target-org`, which is required unless a default org is configured, plus an optional `--name`. Without `--name`, the command lists the apps, sites or components in the project and asks you to pick one.[^s2][^s3][^s4] Mobile preview works for Lightning apps only. iOS needs Xcode and simulators, Android needs Android Studio, and the CLI can offer to install the Salesforce mobile app on the simulator.[^s1][^s5] Isolated component preview was first released in Winter '26, labeled beta, with support for Lightning Data Service wire adapters, `@salesforce` scoped modules and Apex controllers.[^s7]

## What hot-swaps and what does not

According to the guide, saving these changes updates the preview automatically: basic HTML and CSS edits, new component references, CSS-only library imports, and JavaScript changes inside methods that leave the public API unchanged.[^s1] The `lightning dev component` reference adds internal dependency changes and edits to static resources the component uses.[^s3] Since Spring '25, adding or deleting files in a component is also detected without a restart.[^s1]

Some changes still need a deploy. These include new `@api` properties or methods, any change to `@wire` configuration or GraphQL queries, new `@salesforce` module imports, `.js-meta.xml` edits and service component library changes. For an app or site preview, run `sf project deploy start` and restart the server; a site must also be republished. For an isolated component, refreshing the browser is enough.[^s1][^s4] Changes made in the org itself, such as component properties saved in a builder, reach the live app automatically. Use `sf project retrieve start` to bring them into the local project.[^s2]

## Limits and gotchas

- Live Preview covers Lightning web components only. Aura components and Experience Cloud Landing Pages cannot be previewed.[^s1]
- It runs in production, sandbox and scratch orgs, but Salesforce recommends using only sandboxes and scratch orgs.[^s1]
- The `--ssr` site flag is unsupported from Spring '26.[^s1]
- Before Spring '25, built copies of previewed apps and sites were saved as static resources and counted toward the org's 250 MB static resource limit. Live Preview no longer saves them.[^s1]
- In Trailhead's walkthrough, the iOS simulator sometimes behaves better on an older iPhone model.[^s5]

## When to use it (and when not)

Use Live Preview for the inner loop of UI work, where markup, styling and handler logic change many times an hour. It does not replace unit tests: Jest still checks component behavior in CI. It also does not replace a deploy for changes to a component's public API or wiring.[^s1][^s3] Live Preview supersedes the older LWC Local Development Server, which was scheduled for retirement on 5 September 2025.[^s8]

## Connections

Live Preview is part of the **Salesforce DX** toolchain. It **depends on Salesforce CLI**, which distributes it, and it is opened from **Salesforce Extensions for VS Code** in the editor.[^s1] Its subject is **Lightning web components**, previewed in Lightning Experience apps, **Experience Cloud** LWR sites and the **Salesforce mobile app**.[^s2][^s4][^s5] It complements **LWC Jest testing** and is safest against **scratch orgs** or sandboxes.[^s1] It is the **alternative to**, and successor of, the **LWC Local Development Server**.[^s6][^s8] Its earlier versions interacted with **static resources** storage.[^s1]

## Sources

[^s1]: Salesforce Developers, "Run a Live Component Preview" (Lightning Web Components Developer Guide). https://developer.salesforce.com/docs/platform/lwc/guide/get-started-test-components.html (accessed 2026-12-04)
[^s2]: Salesforce Developers, "lightning dev app" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_lightning_dev_app.html (accessed 2026-12-04)
[^s3]: Salesforce Developers, "lightning dev component" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_lightning_dev_component.html (accessed 2026-12-04)
[^s4]: Salesforce Developers, "lightning dev site" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_lightning_dev_site.html (accessed 2026-12-04)
[^s5]: Trailhead, "Test Your Component Using Live Preview". https://trailhead.salesforce.com/content/learn/projects/set-up-your-lightning-web-components-developer-tools/preview-your-component-using-local-dev (accessed 2026-12-04)
[^s6]: Salesforce Developers Blog, "Develop LWC at Lightning Speed with the New Local Dev Experience" (22 Oct 2024). https://developer.salesforce.com/blogs/2024/10/develop-lwc-at-lightning-speed-with-the-new-local-dev-experience (accessed 2026-12-04)
[^s7]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Winter '26 Release" (8 Sep 2025). https://developer.salesforce.com/blogs/2025/09/winter26-developers (accessed 2026-12-04)
[^s8]: Salesforce Developers, "Set Up LWC Local Development" (Salesforce Extensions for Visual Studio Code). https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/set-up-lwc-local-dev.html (accessed 2026-12-04)
