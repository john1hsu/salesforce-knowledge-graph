---
id: kt:webdriverio
type: Tool
title: WebdriverIO
aliases: [WDIO, wdio, WebdriverIO testrunner, "@wdio/cli"]
domain: devops-and-alm
summary: >-
  An open-source Node.js browser and mobile automation framework that drives browsers over WebDriver BiDi or
  classic WebDriver; it is the JavaScript runtime Salesforce's UTAM framework plugs into for end-to-end tests of
  Lightning UIs.
release: "Winter '27"
status: current
broader: [kt:devops-testing, kt:testing-strategy]
related: [kt:page-object-pattern, kt:continuous-integration-for-salesforce, kt:lightning-web-components, kt:shadow-dom]
relations:
  - {predicate: integratesWith, object: kt:ui-test-automation-model}
  - {predicate: implements, object: kt:webdriver-bidi}
  - {predicate: contrastsWith, object: kt:lwc-jest-testing}
sources:
  - id: s1
    title: "Automation Protocols"
    publisher: WebdriverIO (OpenJS Foundation project)
    url: https://webdriver.io/docs/automationProtocols
    type: community
    accessed: 2026-12-14
  - id: s2
    title: "Setup Types"
    publisher: WebdriverIO (OpenJS Foundation project)
    url: https://webdriver.io/docs/setuptypes
    type: community
    accessed: 2026-12-14
  - id: s3
    title: "Selectors"
    publisher: WebdriverIO (OpenJS Foundation project)
    url: https://webdriver.io/docs/selectors
    type: community
    accessed: 2026-12-14
  - id: s4
    title: "Guide for JavaScript"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/utam/guide/js-guide.html
    type: official-docs
    accessed: 2026-12-14
  - id: s5
    title: "What is UTAM?"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/utam/guide/what-is-utam.html
    type: official-docs
    accessed: 2026-12-14
  - id: s6
    title: "WebDriver BiDi (W3C Working Draft, 8 August 2025)"
    publisher: W3C Browser Testing and Tools Working Group
    url: https://www.w3.org/TR/2025/WD-webdriver-bidi-20250808/
    type: standards-body
    accessed: 2026-12-14
created: 2026-12-14
---

# WebdriverIO

WebdriverIO (often shortened to WDIO) is an open-source automation framework for Node.js that controls web browsers, and through Appium also mobile and desktop apps, from JavaScript or TypeScript test code.[^s1][^s2] In the Salesforce ecosystem it matters mainly as the runtime behind JavaScript end-to-end tests written with the UI Test Automation Model (UTAM): Salesforce's documentation describes UTAM's JavaScript support as an adapter between UTAM page objects and the browser API that WebdriverIO exposes.[^s5][^s4]

## How it works

WebdriverIO speaks standard browser-automation protocols rather than injecting scripts into the page. By default it tries to open a session over WebDriver BiDi, and it can also use classic WebDriver through a browser driver such as ChromeDriver, Geckodriver, Edge Driver or SafariDriver, or through a cloud grid.[^s1] WebDriver BiDi is a W3C draft that extends classic WebDriver's strict command-and-response model with bidirectional messaging over WebSocket, so events can stream from the browser back to the test.[^s6] For mobile and native desktop targets, WebdriverIO relies on Appium, which uses the WebDriver protocol underneath.[^s1]

The project ships in three layers.[^s2]

- The `webdriver` package is a thin protocol binding with raw commands and no automatic waiting or smart selectors.[^s2]
- The `webdriverio` package adds higher-level commands, auto-waits and smart selectors for standalone Node scripts or custom libraries.[^s2]
- The testrunner (`@wdio/cli`) is the usual choice for end-to-end suites: it manages sessions, splits spec files for concurrent runs, and wraps the Mocha, Jasmine or Cucumber frameworks.[^s2]

Element lookup uses CSS selectors by default, with alternatives such as link text, XPath, accessible name (`aria/`) and role selectors.[^s3] Since version 9 the `$` and `$$` commands pierce open shadow roots automatically, so the older `>>>` deep selector is treated as legacy; closed declarative shadow roots are still not searched.[^s3] Version 10 added a strict mode in which `$` throws an error when a selector matches more than one element.[^s3]

## Using it with Salesforce and UTAM

A UTAM JavaScript project adds the `utam` compiler as a development dependency and registers `wdio-utam-service` (the `UtamWdioService` class) in the `services` array of the WebdriverIO configuration file.[^s4] WebdriverIO creates the browser driver, and the service exposes a global `utam` loader that tests call to load a root page object before navigating down to child elements.[^s4] Salesforce's guide and sample repository use WebdriverIO's Jasmine framework plugin, and the guide says it does not yet document integration with other test frameworks.[^s4] The guide also shows setting the service's implicit timeout to zero while WebdriverIO's own wait timeout governs explicit waits.[^s4]

## Limits and gotchas

- Automatic shadow-root piercing helps with Lightning web components, but raw selectors still couple tests to internal markup; UTAM page objects exist to absorb those DOM changes between Salesforce releases.[^s3][^s5]
- Strict selector mode in version 10 can break older suites whose `$` selectors matched several elements and silently took the first.[^s3]
- WebDriver BiDi is still a Working Draft that browser vendors are implementing, so behavior can differ by browser; classic WebDriver remains available as a fallback.[^s6][^s1]
- The UTAM guide gives no minimum WebdriverIO version, so pin versions from Salesforce's boilerplate or recipes projects rather than assuming the latest major works.[^s4]

## When to use it (and when not)

Choose WebdriverIO when Salesforce UI tests are written in JavaScript, especially with UTAM, and need to run headless in a CI pipeline against a sandbox or scratch org.[^s4][^s2] WebdriverIO is not required for UTAM in general, because the UTAM compiler also generates Java page objects for teams that write tests in Java.[^s5]

## Connections

WebdriverIO `integratesWith` `kt:ui-test-automation-model` through the UTAM WebdriverIO service, and it is the usual way to apply the `kt:page-object-pattern` to Lightning pages in JavaScript.[^s4][^s5] It `implements` `kt:webdriver-bidi`, the W3C protocol it prefers by default.[^s1][^s6] Its shadow-root piercing relates it to `kt:shadow-dom` and `kt:lightning-web-components`.[^s3] It sits under `kt:devops-testing` and `kt:testing-strategy` as the browser-level layer, `contrastsWith` component unit tests in `kt:lwc-jest-testing`, and runs as a stage in `kt:continuous-integration-for-salesforce`.[^s2][^s5]

## Sources
[^s1]: WebdriverIO, "Automation Protocols". https://webdriver.io/docs/automationProtocols (accessed 2026-12-14)
[^s2]: WebdriverIO, "Setup Types". https://webdriver.io/docs/setuptypes (accessed 2026-12-14)
[^s3]: WebdriverIO, "Selectors". https://webdriver.io/docs/selectors (accessed 2026-12-14)
[^s4]: Salesforce Developers, "Guide for JavaScript" (UTAM). https://developer.salesforce.com/docs/platform/utam/guide/js-guide.html (accessed 2026-12-14)
[^s5]: Salesforce Developers, "What is UTAM?". https://developer.salesforce.com/docs/platform/utam/guide/what-is-utam.html (accessed 2026-12-14)
[^s6]: W3C Browser Testing and Tools Working Group, "WebDriver BiDi", W3C Working Draft, 8 August 2025. https://www.w3.org/TR/2025/WD-webdriver-bidi-20250808/ (accessed 2026-12-14)
