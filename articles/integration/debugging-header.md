---
id: kt:debugging-header
type: Feature
title: DebuggingHeader
aliases: [DebuggingHeader SOAP header, Debugging Header, DebuggingInfo output header, setDebuggingHeader, API debug log header]
domain: integration
summary: >-
  The SOAP header that asks Salesforce to return an Apex debug log in the DebuggingInfo response header for
  API calls that run Apex (compileAndTest, executeAnonymous, runTests) and for Metadata API deploy(). Log detail is
  set per category with LogInfo entries; the older debugLevel field is deprecated.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:apex-logging-and-debug-logs, kt:sforce-limit-info-header, kt:apex-testing, kt:apex-replay-debugger, kt:session-header]
relations:
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: consumedBy, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:apex}
  - {predicate: governedBy, object: kt:api-request-limits}
sources:
  - id: s1
    title: "DebuggingHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_debuggingheader.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s2
    title: "DebuggingHeader (SOAP Headers, Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-headers/meta-debuggingheader.html
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "Debugging Apex API Calls (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_debugging_API_calls.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s4
    title: "executeanonymous() (Apex-Related Calls, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_executeanonymous.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "Debug Log (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_debugging_debug_log.htm
    type: official-docs
    accessed: 2026-12-27
created: 2026-12-27
---

# DebuggingHeader

`DebuggingHeader` is a SOAP request header that tells Salesforce to send back the debug log of the Apex an API call ran, and how much detail to put in it.[^s1] The log comes back in a matching response header, `DebuggingInfo`, so the client sees what its Apex did without setting up trace flags in Setup or pulling log records afterwards.[^s1][^s3] The Apex Developer Guide describes it as the debug facility that every API call that invokes Apex supports.[^s3]

## Where it applies

In SOAP API the header is honoured by three Apex-related calls: `compileAndTest()`, `executeanonymous()` and `runTests()`.[^s1] The `executeanonymous()` reference confirms that the call supports `DebuggingHeader` alongside `SessionHeader`.[^s4] Metadata API has its own `DebuggingHeader`, available in all API versions, which applies only to `deploy()`: the debug output of the Apex run during the deployment, such as tests, is returned in the `debugLog` field of the `DebuggingInfo` header on the `checkDeployStatus()` response.[^s2]

## Fields

- **categories** (`LogInfo[]`): the current way to set detail. Each `LogInfo` pairs a `category` with a `level`.[^s1]
- **Categories**: `Db`, `Workflow`, `Validation`, `Callout`, `Apex_code`, `Apex_profiling`, `Visualforce`, `System` and `All`.[^s1][^s3]
- **Levels**, from least to most detail: `NONE`, `ERROR`, `WARN`, `INFO`, `DEBUG`, `FINE`, `FINER`, `FINEST`.[^s1][^s3]
- **debugLevel** (string enum): deprecated. Values are `None`, `Debugonly`, `Db`, `Profiling`, `Callout` and `Detail`; if both fields are sent, `categories` wins.[^s1][^s2]

The legacy levels remain for backward compatibility. `PROFILE` appends profiling information to the end of the log, `CALLOUT` adds the request and response XML of callouts, and `DETAIL` adds variable declarations, loop starts and thrown exceptions.[^s3] The Metadata API Java sample builds a single `LogInfo` for `Apex_code` at `Fine` and passes it to `setDebuggingHeader` before calling `deploy()`.[^s2]

## Limits and gotchas

- **Daily cap.** Calls that include `DebuggingHeader` are limited to 1,000 in a 24-hour period; they keep working even after the org reaches its total API request limit.[^s1]
- **Log size.** A debug log can be at most 20 MB; larger logs are cut by dropping older lines, such as earlier `System.debug` output, so a very chatty `FINEST` run may lose its beginning.[^s5]
- **Sensitive data.** At `FINEST`, Apex logs every variable assignment, so the returned log can hold field values the caller would not otherwise see; session IDs are masked as `SESSION_ID_REMOVED`.[^s5]
- **Packaged callers.** Salesforce blocks every `executeanonymous()` request issued from a managed-package component, and from unmanaged or unlocked package components with restricted API access, so debugging through that call is not an ISV runtime option.[^s4]
- **Prefer categories.** New clients should send `categories`, not the deprecated `debugLevel`; mixing them silently ignores `debugLevel`.[^s1][^s2]

## When to use it (and when not)

Use the header in tooling and CI scripts that run anonymous Apex, run tests or deploy through SOAP and need the log inline, for example to print the failing test's `System.debug` output in a pipeline log.[^s1][^s2] For investigating production behaviour, user transactions or long-running jobs, trace flags and stored debug logs are the better fit, because they capture code the API client did not invoke and keep logs for later review (24 hours for system logs, seven days for monitoring logs).[^s5] Keep levels as low as the question allows: the 20 MB cap and the 1,000-call daily cap both reward targeted categories over `All` at `FINEST`.[^s1][^s5]

## Connections

The header sits under `kt:salesforce-apis` as a per-call request option and is **consumed by** `kt:soap-api` (for Apex calls) and `kt:metadata-api` (for `deploy()`).[^s1][^s2] It **depends on** `kt:apex`, since it only reports on Apex the call executes, and it is **governed by** `kt:api-request-limits` through its own 1,000-calls-per-day cap.[^s1][^s3] It is **related** to `kt:apex-logging-and-debug-logs`, which shares its categories, levels and size limits; to `kt:apex-testing`, whose `runTests()` and deploy-time tests it can log; to `kt:apex-replay-debugger`, which works from saved logs instead; to `kt:sforce-limit-info-header`, another diagnostic header; and to `kt:session-header`, the other header `executeanonymous()` accepts.[^s3][^s4][^s5]

## Sources

[^s1]: Salesforce Developers, "DebuggingHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_debuggingheader.htm (accessed 2026-12-27)
[^s2]: Salesforce Developers, "DebuggingHeader", Metadata API Developer Guide. https://developer.salesforce.com/docs/platform/api-metadata/references/meta-headers/meta-debuggingheader.html (accessed 2026-12-27)
[^s3]: Salesforce Developers, "Debugging Apex API Calls", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_debugging_API_calls.htm (accessed 2026-12-27)
[^s4]: Salesforce Developers, "executeanonymous()", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_executeanonymous.htm (accessed 2026-12-27)
[^s5]: Salesforce Developers, "Debug Log", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_debugging_debug_log.htm (accessed 2026-12-27)
