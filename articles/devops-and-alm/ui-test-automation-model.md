---
id: kt:ui-test-automation-model
type: Tool
title: UI Test Automation Model
aliases: [UTAM, UTAM page objects, salesforce-pageobjects, UTAM Chrome extension]
domain: devops-and-alm
summary: >-
  Salesforce's open-source framework for end-to-end UI tests, in which page objects are written once in a JSON
  grammar and compiled into JavaScript or Java, with Salesforce shipping ready-made page objects for Lightning
  Experience and base components.
release: "Winter '27"
status: current
broader: [kt:testing-strategy, kt:devops-testing]
related: [kt:lwc-jest-testing, kt:lightning-web-components, kt:aura-components, kt:continuous-integration-for-salesforce]
relations:
  - {predicate: implements, object: kt:page-object-pattern}
  - {predicate: integratesWith, object: kt:webdriverio}
  - {predicate: dependsOn, object: kt:shadow-dom}
  - {predicate: contrastsWith, object: kt:lwc-jest-testing}
sources:
  - id: s1
    title: "What is UTAM?"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/utam/guide/what-is-utam.html
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Test Salesforce Applications"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/utam/guide/test-sf-applications.html
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Find Salesforce Page Objects"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/utam/guide/find-sf-page-objects.html
    type: official-docs
    accessed: 2026-12-08
  - id: s4
    title: "Design Page Objects"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/utam/guide/page-objects.html
    type: official-docs
    accessed: 2026-12-08
  - id: s5
    title: "Run End-to-End Tests with the UI Test Automation Model (UTAM)"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/05/run-end-to-end-tests-with-the-ui-test-automation-model-utam
    type: official-blog
    accessed: 2026-12-08
  - id: s6
    title: "Build End-to-End Tests Fast with the UTAM Chrome Extension"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/01/build-end-to-end-tests-fast-with-the-utam-chrome-extension
    type: official-blog
    accessed: 2026-12-08
created: 2026-12-08
---

# UI Test Automation Model

The UI Test Automation Model (UTAM) is a Salesforce-built, open-source framework for writing end-to-end (E2E) browser tests against Salesforce and other web UIs.[^s5] It applies the Page Object pattern familiar from Selenium testing, but instead of hand-coding page object classes, authors describe each page or component in JSON using the UTAM grammar.[^s1] A compiler turns that JSON into page objects for JavaScript or Java, so one declarative definition serves as the single source of truth for tests written in either language.[^s1][^s4] UTAM does not replace a UI test runner; it supplements one by decoupling test code from the underlying DOM.[^s5]

## How it works

A UTAM page object declares a component's elements (located by CSS selectors rather than XPath), the actions allowed on them, and the child page objects it contains.[^s1] From this the compiler generates methods, including chainable element getters, so a test reads as a navigation from a root page object down to the element it needs.[^s1][^s3] For JavaScript, UTAM provides an adapter to the browser API that WebdriverIO exposes, and the documentation describes a WebdriverIO service for running UTAM tests.[^s1][^s2]

Shadow DOM is the main reason UTAM exists on Salesforce. Lightning web components encapsulate their markup behind shadow roots, which plain selectors cannot pierce; the UTAM grammar has a `shadow` object, and the compiler generates methods that cross the shadow boundary for you.[^s1] Because of those boundaries, you usually cannot jump straight to a deeply nested element and must walk down through getters from a root object.[^s3]

## Salesforce page objects

Salesforce publishes ready-made page objects for Lightning Experience and Lightning base components as the `salesforce-pageobjects` package, on npm for JavaScript and on Maven for Java.[^s2] The Chrome extension post counted 727 base page objects as of the Winter '24 release.[^s6] Salesforce says product teams update these objects whenever they change the DOM in a release, so you pick the package version that matches your org's production release, as listed in the UTAM recipes repositories or the npm README.[^s2][^s6] To find the right object manually, inspect the page: Aura components carry a `data-aura-class` attribute and Lightning web components have a custom tag such as `lightning-input`, which map to page object names.[^s3]

The UTAM Chrome extension makes this visual. You load the base package (plus any custom page objects), let it detect the root object on the current page, drill down through compatible objects while it highlights the covered elements, and then copy the generated Java or JavaScript into your test.[^s6]

## Limits and gotchas

- E2E tests are slow and fragile compared with unit tests; Salesforce advises prioritizing unit tests, then integration tests, and adding E2E tests last.[^s5]
- Imperative extensions (custom code inside a page object) break UTAM's declarative model and must be written once per language, so treat them as a last resort.[^s4]
- Making elements public, or marking a nested object as a root, makes page objects harder to evolve and can break tests when components move inside a shadow root.[^s4]
- The full list of Salesforce page objects is only available by downloading the package's Javadoc archive from Maven Central.[^s2]

## When to use it (and when not)

Use UTAM when you need tests that click through real Lightning pages, such as regression suites run in a sandbox by a CI pipeline, and want them to survive Salesforce UI changes across releases. Updating one page object when a component's markup changes takes far less effort than rewriting many tests, and adding a wrapper `div` only needs a JSON change if the component's interface is unchanged.[^s1][^s6] For logic inside a single component, a unit test is cheaper and faster.[^s5]

## Connections

UTAM sits at the top of a Salesforce `kt:testing-strategy`, above component unit tests such as `kt:lwc-jest-testing`, which exercise one component in isolation, whereas UTAM drives the assembled UI in a browser.[^s5] It is an implementation of the `kt:page-object-pattern` and runs through `kt:webdriverio` in JavaScript.[^s1] Its page objects model `kt:lightning-web-components` and `kt:aura-components` and depend on traversing the `kt:shadow-dom`.[^s1][^s3] UTAM suites can run as a stage in `kt:continuous-integration-for-salesforce` or alongside `kt:devops-testing` quality gates.[^s5]

## Sources
[^s1]: Salesforce Developers, "What is UTAM?". https://developer.salesforce.com/docs/platform/utam/guide/what-is-utam.html (accessed 2026-12-08)
[^s2]: Salesforce Developers, "Test Salesforce Applications". https://developer.salesforce.com/docs/platform/utam/guide/test-sf-applications.html (accessed 2026-12-08)
[^s3]: Salesforce Developers, "Find Salesforce Page Objects". https://developer.salesforce.com/docs/platform/utam/guide/find-sf-page-objects.html (accessed 2026-12-08)
[^s4]: Salesforce Developers, "Design Page Objects". https://developer.salesforce.com/docs/platform/utam/guide/page-objects.html (accessed 2026-12-08)
[^s5]: Philippe Ozil, "Run End-to-End Tests with the UI Test Automation Model (UTAM)", Salesforce Developers Blog, 2022. https://developer.salesforce.com/blogs/2022/05/run-end-to-end-tests-with-the-ui-test-automation-model-utam (accessed 2026-12-08)
[^s6]: Philippe Ozil, "Build End-to-End Tests Fast with the UTAM Chrome Extension", Salesforce Developers Blog, 2024. https://developer.salesforce.com/blogs/2024/01/build-end-to-end-tests-fast-with-the-utam-chrome-extension (accessed 2026-12-08)
