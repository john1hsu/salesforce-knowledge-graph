---
id: kt:webdriver-bidi
type: ExternalConcept
title: WebDriver BiDi
aliases: [WebDriver Bidirectional Protocol, BiDirectional WebDriver Protocol, W3C BiDi, Selenium BiDi]
domain: devops-and-alm
summary: >-
  The W3C draft protocol for controlling browsers over a two-way WebSocket connection, so tests can both send
  commands and receive live browser events; it underlies newer versions of tools used for Salesforce UI tests.
release: "Winter '27"
status: concept
broader: [kt:devops-testing]
related: [kt:shadow-dom, kt:ui-test-automation-model, kt:continuous-integration-for-salesforce, kt:page-object-pattern, kt:json]
relations:
  - {predicate: consumedBy, object: kt:webdriverio}
  - {predicate: contrastsWith, object: kt:lwc-jest-testing}
sources:
  - id: s1
    title: "WebDriver BiDi (W3C Working Draft, 11 December 2026)"
    publisher: W3C Browser Testing and Tools Working Group
    url: https://www.w3.org/TR/webdriver-bidi/
    type: standards-body
    accessed: 2026-12-15
  - id: s2
    title: "webSocketUrl capability (WebDriver reference)"
    publisher: MDN Web Docs
    url: https://developer.mozilla.org/en-US/docs/Web/WebDriver/Reference/Capabilities/webSocketUrl
    type: community
    accessed: 2026-12-15
  - id: s3
    title: "WebDriver BiDi (Selenium documentation)"
    publisher: Selenium project
    url: https://www.selenium.dev/documentation/webdriver/bidi/
    type: community
    accessed: 2026-12-15
  - id: s4
    title: "A look back in time: the evolution of test automation"
    publisher: Chrome for Developers
    url: https://developer.chrome.com/blog/test-automation-evolution.md.txt
    type: community
    accessed: 2026-12-15
  - id: s5
    title: "WebDriver BiDi production-ready in Firefox, Chrome and Puppeteer"
    publisher: Chrome for Developers
    url: https://developer.chrome.com/blog/firefox-support-in-puppeteer-with-webdriver-bidi
    type: community
    accessed: 2026-12-15
  - id: s6
    title: "WebdriverIO v9 Release"
    publisher: WebdriverIO (OpenJS Foundation project)
    url: https://webdriver.io/blog/2024/08/15/webdriverio-v9-release
    type: community
    accessed: 2026-12-15
  - id: s7
    title: "End-to-End Tests (Lightning Web Components Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/testing-dom-api.html
    type: official-docs
    accessed: 2026-12-15
  - id: s8
    title: "Conduct End-to-End Testing for Salesforce Omnistudio-based UIs"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/05/conduct-end-to-end-testing-for-salesforce-omnistudio-based-uis
    type: official-blog
    accessed: 2026-12-15
created: 2026-12-15
---

# WebDriver BiDi

WebDriver BiDi (short for "bidirectional") is a W3C protocol for remotely controlling web browsers. It extends classic WebDriver so that the browser can stream events back to the controlling script instead of only answering requests.[^s1] It is not a Salesforce technology, and none of the Salesforce testing pages cited here mentions it. It matters to Salesforce teams because WebdriverIO, a common runner for Lightning end-to-end tests, uses it by default from version 9.[^s6]

## Why it exists

Two older approaches each had a gap.[^s4]

- **Classic WebDriver** is a W3C standard that all major browsers support. It sends each command as an HTTP request to a driver, can be slow, and lacks low-level controls such as capturing console messages or intercepting network requests.[^s4]
- **Chrome DevTools Protocol (CDP)** is fast, two-way and low-level, but it works only with Chromium-based browsers and is not an open standard.[^s4]

BiDi aims to combine the strengths of both.[^s4] Selenium's documentation calls it the cross-browser replacement for CDP and describes its own CDP support as temporary.[^s3]

## How it works

**Connection.** A client opts in by requesting the `webSocketUrl` capability with the value `true` when it creates a session.[^s1] The browser starts a WebSocket server, and the response returns its address in the same capability, for example a `ws://localhost` URL ending in the session ID.[^s2] The specification also allows BiDi-only sessions, created with `session.new`, which cannot be reached over HTTP.[^s1]

**Messages.** The encoding resembles JSON-RPC. Each command carries an `id`, a `module.command` method name and parameters. The browser replies with a success or error message, or sends an event. Commands can run at the same time and finish out of order, so clients match replies by ID.[^s1]

**Modules.** Commands and events are grouped by area.[^s1] The ones most useful for UI tests are:

- `browsingContext`: opens and navigates tabs, takes screenshots, and finds elements by CSS, XPath, inner text or accessibility role and name.[^s1]
- `network`: reports requests and responses, and can pause them through intercepts so a test can continue, change, fail or answer them.[^s1]
- `script`: runs JavaScript, optionally in a sandbox, and registers preload scripts that run before any of the page's own scripts.[^s1]
- `log`: emits an `entryAdded` event for log entries, so a test can react to console output and JavaScript errors.[^s1][^s3]
- `browser`: manages windows and user contexts, which tests can use to separate one user's tabs from another's.[^s1]

**Subscriptions.** Events arrive only after `session.subscribe`. A subscription can cover a whole module or one event, and can be global or limited to certain tabs or user contexts.[^s1]

## Limits and gotchas

- **Still a draft.** The version checked for this article is a Working Draft dated 11 December 2026, and the W3C asks readers to treat it as work in progress. Some parts, such as the sandbox window proxy, are placeholders.[^s1]
- **Tool defaults differ.** In its 2024 announcement, Puppeteer used BiDi by default for Firefox but kept CDP as the default for Chrome, where BiDi must be requested explicitly.[^s5]
- **The remote environment must support it.** WebdriverIO's BiDi features are unavailable on a grid or browser without BiDi. Check `browser.isBidi`, or opt out with the `wdio:enforceWebDriverClassic` capability.[^s6]
- **Forgotten intercepts stall pages.** An intercepted request waits until the client resumes it, and removing the intercept does not release requests it has already blocked.[^s1]
- **Shadow roots need care.** By default, serialized nodes leave out shadow trees; `includeShadowTree` must be set to `open` or `all`. Don't assume a raw BiDi CSS locator reaches inside a Lightning web component.[^s1]

## What it means for Salesforce UI tests

BiDi improves the channel between test and browser; it does not make Lightning markup stable. Salesforce says the HTML, CSS and DOM of Lightning Experience can change at any time and are not a stable API. It advises Jest for unit tests and tools such as Selenium WebDriver only for end-to-end tests.[^s7] Its 2026 Omnistudio testing guide likewise blames dynamic element IDs and shadow DOM for fragile selectors, and recommends UTAM page objects.[^s8]

In practice, most teams should get BiDi through a framework rather than write protocol messages by hand. Selenium itself steers users to its high-level APIs and does not document the low-level ones.[^s3] BiDi is worth enabling when a Lightning test must mock a callout made by the browser, wait for a specific network response, or fail on console errors. It cannot intercept Apex callouts, because those leave from Salesforce's servers and never pass through the browser. For simple click-through checks, classic WebDriver remains a sound choice with broad browser support.[^s4]

## Connections

WebDriver BiDi sits under `kt:devops-testing` as the protocol layer beneath browser tests. It is consumed by `kt:webdriverio`, which made it the default in version 9.[^s6] Through that runner it can also carry tests written with `kt:ui-test-automation-model`, whose page objects apply the `kt:page-object-pattern`.[^s8] It relates to `kt:shadow-dom`, which hides component internals from ordinary DOM queries, and it contrasts with `kt:lwc-jest-testing`, the unit-test layer.[^s7] Its messages use a `kt:json` encoding similar to JSON-RPC.[^s1] Browser tests that depend on it usually run in `kt:continuous-integration-for-salesforce`, where the grid's BiDi support needs checking.[^s6]

## Sources
[^s1]: W3C Browser Testing and Tools Working Group, "WebDriver BiDi (W3C Working Draft, 11 December 2026)". https://www.w3.org/TR/webdriver-bidi/ (accessed 2026-12-15)
[^s2]: MDN Web Docs, "webSocketUrl capability (WebDriver reference)". https://developer.mozilla.org/en-US/docs/Web/WebDriver/Reference/Capabilities/webSocketUrl (accessed 2026-12-15)
[^s3]: Selenium project, "WebDriver BiDi (Selenium documentation)". https://www.selenium.dev/documentation/webdriver/bidi/ (accessed 2026-12-15)
[^s4]: Chrome for Developers, "A look back in time: the evolution of test automation". https://developer.chrome.com/blog/test-automation-evolution.md.txt (accessed 2026-12-15)
[^s5]: Chrome for Developers, "WebDriver BiDi production-ready in Firefox, Chrome and Puppeteer". https://developer.chrome.com/blog/firefox-support-in-puppeteer-with-webdriver-bidi (accessed 2026-12-15)
[^s6]: WebdriverIO (OpenJS Foundation project), "WebdriverIO v9 Release". https://webdriver.io/blog/2024/08/15/webdriverio-v9-release (accessed 2026-12-15)
[^s7]: Salesforce Developers, "End-to-End Tests (Lightning Web Components Developer Guide)". https://developer.salesforce.com/docs/platform/lwc/guide/testing-dom-api.html (accessed 2026-12-15)
[^s8]: Salesforce Developers Blog, "Conduct End-to-End Testing for Salesforce Omnistudio-based UIs". https://developer.salesforce.com/blogs/2026/05/conduct-end-to-end-testing-for-salesforce-omnistudio-based-uis (accessed 2026-12-15)
