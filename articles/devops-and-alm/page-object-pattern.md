---
id: kt:page-object-pattern
type: Pattern
title: Page Object Pattern
aliases: [Page Object Model, POM, page objects pattern, Window Driver, page component objects]
domain: devops-and-alm
summary: >-
  A UI test design pattern in which each page, or significant fragment of a page, is wrapped in an object that
  exposes the services a user can perform there, so tests call that API instead of touching locators and DOM
  details; Salesforce's UTAM framework applies it to Lightning UIs.
release: "Winter '27"
status: concept
broader: [kt:testing-strategy]
related: [kt:ui-test-automation-model, kt:devops-testing, kt:continuous-integration-for-salesforce, kt:lwc-jest-testing]
relations:
  - {predicate: dependsOn, object: kt:shadow-dom}
  - {predicate: consumedBy, object: kt:webdriverio}
sources:
  - id: s1
    title: "Page object models"
    publisher: Selenium Project
    url: https://selenium.dev/documentation/test_practices/encouraged/page_object_models
    type: community
    accessed: 2026-12-14
  - id: s2
    title: "Page Object"
    publisher: martinfowler.com (Martin Fowler)
    url: https://martinfowler.com/bliki/PageObject.html
    type: community
    accessed: 2026-12-14
  - id: s3
    title: "What Is UTAM?"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/utam/guide/what-is-utam.html
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "Design Page Objects"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/utam/guide/page-objects.html
    type: official-docs
    accessed: 2026-12-14
created: 2026-12-14
---

# Page Object Pattern

The Page Object pattern is a way to structure automated UI tests. Instead of letting each test find buttons and fields by selector, you write one object per page (or per meaningful piece of a page) that offers an application-specific API: "log in as this user", "open the related list", "read the error banner". Tests call that API, and only the page object knows how the UI is built.[^s1][^s2] Martin Fowler, who first described the idea as "Window Driver", notes that Selenium is what made the name "page object" popular, and that the same approach has been used to hide the details of desktop UIs such as Java Swing.[^s2]

## How it works

Selenium's documentation lists two main gains: a clean split between test code and page-specific code such as locators and layout, and a single place that holds the services a page offers rather than spreading them across tests.[^s1] When the markup changes, you fix the page object once and the tests that use it keep working.[^s1]

Several guidelines recur in both the Selenium docs and Fowler's write-up:

- **Model services, not widgets.** Public methods stand for things a user can do; locators and the WebDriver instance stay hidden inside the object and are seldom exposed.[^s1][^s2]
- **Keep assertions in tests.** Selenium says page objects should never make verifications themselves; the accepted exception is a check, when the object is created, that the right page loaded.[^s1] Fowler likewise prefers no assertions, apart from checks of page or application invariants.[^s2]
- **Return types that describe navigation.** Operations return basic values (strings, dates) or another page object, so a test reads like the user's journey from one screen to the next.[^s1][^s2]
- **Don't map one class to one URL.** Fowler calls the "page" name misleading: build objects for the significant elements, which Selenium calls page component objects (for example a navigation bar reused across screens).[^s1][^s2]

## Applying it to Salesforce

Hand-coding page objects for Lightning Experience is hard to sustain, because Salesforce's DOM changes from release to release and components are nested inside shadow roots.[^s3] Salesforce's UI Test Automation Model (UTAM) is built on the Page Object pattern but changes how page objects are written: authors describe each page or component in JSON using the UTAM grammar, and a compiler generates Java and JavaScript page objects from that single definition.[^s3] The grammar has a `shadow` construct, and the generated methods cross the shadow boundary for you; elements are located with CSS selectors rather than XPath.[^s3] Salesforce plans to ship UTAM page objects for its own UI each release, so updating a page object when a component changes takes far less effort than rewriting tests.[^s3]

UTAM's design guide turns the general rules into concrete conventions. Each page or component gets its own JSON page object, ideally named `componentName.utam.json` in a `__utam__` folder beside the component.[^s4] Only the outermost element is marked as a root, and a component that loads only inside its parent should not be; treating a non-root object as a root breaks tests if it later moves into a shadow root.[^s4] The guide also says to declare a public method for a use case rather than making an element public, to use compose methods and explicit waits, and to treat imperative extensions as a last resort.[^s4]

## When to use it (and when not)

Use page objects for any browser-level suite that must survive UI changes: the payoff is that a markup change means one page-object edit instead of many test edits.[^s1][^s3] Fowler cites research finding that page objects improve test maintainability.[^s2] Fowler notes that UI designs such as Presentation Model or Passive View can reduce the need for page objects, and that a test DSL such as Cucumber can sit on top of them.[^s2]

## Connections

The pattern sits under a Salesforce **testing strategy** as the structuring technique for its end-to-end layer, and complements component-level **LWC Jest testing** rather than replacing it.[^s3] The **UI Test Automation Model** implements it with declarative, compiled page objects, and runs JavaScript tests through **WebdriverIO**.[^s3] Salesforce page objects depend on traversing the **shadow DOM** of Lightning web components.[^s3][^s4] Suites built this way run as stages in **continuous integration for Salesforce** and feed **DevOps testing** quality gates, where stable page objects reduce flaky failures.[^s1][^s4]

## Sources

[^s1]: Selenium Project, "Page object models". https://selenium.dev/documentation/test_practices/encouraged/page_object_models (accessed 2026-12-14)
[^s2]: Martin Fowler, "Page Object" (2013). https://martinfowler.com/bliki/PageObject.html (accessed 2026-12-14)
[^s3]: Salesforce Developers, "What Is UTAM?". https://developer.salesforce.com/docs/platform/utam/guide/what-is-utam.html (accessed 2026-12-14)
[^s4]: Salesforce Developers, "Design Page Objects". https://developer.salesforce.com/docs/platform/utam/guide/page-objects.html (accessed 2026-12-14)
