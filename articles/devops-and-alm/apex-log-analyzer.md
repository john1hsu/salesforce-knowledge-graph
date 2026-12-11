---
id: kt:apex-log-analyzer
type: Tool
title: Apex Log Analyzer
aliases: [Certinia Apex Log Analyzer, FinancialForce Apex Log Analyzer, debug-log-analyzer, financialforce.lana]
domain: devops-and-alm
summary: >-
  A free, open-source VS Code extension from Certinia (formerly FinancialForce), recommended in the Salesforce
  Extensions docs, that turns an Apex debug log into a flame-chart timeline, call tree, method analysis and SOQL/DML
  breakdown for performance troubleshooting.
release: "Winter '27"
status: current
broader: [kt:salesforce-extensions-for-vs-code]
related: [kt:developer-console, kt:governor-limits, kt:soql, kt:web-console]
relations:
  - {predicate: dependsOn, object: kt:apex-logging-and-debug-logs}
  - {predicate: contrastsWith, object: kt:apex-replay-debugger}
  - {predicate: integratesWith, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "Extensions We Recommend (Salesforce Extensions for Visual Studio Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/recommended-extensions.html
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Generate and View Apex Debug Logs (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.sfdx_dev.meta/sfdx_dev/sfdx_dev_develop_view_apex_debug_logs.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "Find Problems Faster with the Apex Log Analyzer"
    publisher: Salesforce Developers Blog (Stephanie Maddox, 2020-12-10)
    url: https://developer.salesforce.com/blogs/2020/12/find-problems-faster-with-the-apex-log-analyzer
    type: official-blog
    accessed: 2026-12-11
  - id: s4
    title: "Find Problems Faster with the Apex Log Analyzer (v1.5)"
    publisher: Salesforce Developers Blog (2022-09-15)
    url: https://developer.salesforce.com/blogs/2022/09/find-problems-faster-with-the-apex-log-analyzer-2
    type: official-blog
    accessed: 2026-12-11
  - id: s5
    title: "Apex Log Analyzer for Salesforce"
    publisher: Certinia
    url: https://certinia.github.io/debug-log-analyzer
    type: partner
    accessed: 2026-12-11
  - id: s6
    title: "Getting Started | Apex Log Analyzer for Salesforce"
    publisher: Certinia
    url: https://certinia.github.io/debug-log-analyzer/docs/gettingstarted
    type: partner
    accessed: 2026-12-11
created: 2026-12-11
---

# Apex Log Analyzer

**Apex Log Analyzer** is a Visual Studio Code extension that reads a Salesforce debug log and presents it visually, so a developer can see where a transaction spent its time instead of scrolling through thousands of raw log lines. Salesforce lists it on the "Extensions We Recommend" page of the Salesforce Extensions for VS Code documentation, describing it as an analyzer aimed at making performance analysis much easier and quicker; its Marketplace id is `financialforce.lana`.[^s1] It was built by FinancialForce, now Certinia, and Salesforce's developer blog introduced it to the community in December 2020.[^s3] Certinia publishes it free and open source under the BSD-3-Clause license.[^s5]

## How it works

The extension does not connect a live debugger; it parses a log file that already exists. Logs come from the normal debug log machinery: a developer enables debug logging, runs the code, and then lists and downloads logs, for example with `sf apex list log` and `sf apex get log --log-id <id>` in the Salesforce CLI.[^s2] Inside VS Code, the **Log: Show Apex Log Analysis** command (also offered as a code lens at the top of a `.log` file) opens the analysis, and **Log: Retrieve Apex Log And Show Analysis** downloads a log from the connected org first.[^s6] Certinia states it needs VS Code 1.102 or later and also runs in VS Code for the Web.[^s6]

The analysis is organised into views:

- **Timeline:** a flame chart of the whole transaction; hovering shows details and clicking jumps to the matching node in the call tree.[^s3][^s5]
- **Call Tree:** an expandable tree of every log event; clicking a method opens its source, but only if the code is available locally.[^s3]
- **Analysis:** a sortable summary of methods by total duration, net (self) duration and call count.[^s3]
- **Database:** every SOQL query and DML statement with execution and row counts, plus the call tree that led to each query.[^s3][^s4]

Recent releases add a governor-limits view, heap figures and an Inspector panel, and Certinia notes it also works in vscode.dev, github.dev and the Salesforce Web Console.[^s5] The 2022 update (v1.5) brought zooming to 0.001 ms precision, faster parsing, broader event support and configurable timeline colours.[^s4]

## Debug levels and gotchas

What the analyzer can show is bounded by what the log captured. Certinia recommends `APEX_CODE` at `FINE` or higher, with `DB` at `FINEST` for full query detail; variable inspection needs `APEX_CODE` at `FINEST`, and Flow details need `WORKFLOW` at `FINER` or higher.[^s6] Higher log levels add their own timing overhead, so durations are best compared within a single log rather than across logs captured at different levels.[^s6] Truncated logs should be avoided, because the analysis can only cover what the log contains.[^s6]

## When to use it

Use Apex Log Analyzer when the question is "why is this slow?" or "which code path burns my limits?": long CPU time, repeated SOQL inside loops, or unexpectedly deep trigger and Flow recursion. The Database view makes repeated queries obvious, and the Analysis view ranks methods by self time.[^s3] When the question is instead "what value did this variable hold at line 40?", step-through debugging with the Apex Replay Debugger is the better fit; both start from the same debug logs.[^s2] The Developer Console's log inspector remains available in the browser, but the analyzer adds a flame chart, aggregated analysis and editor navigation to local source.[^s3][^s5]

## Connections

- **broader → Salesforce Extensions for VS Code:** Salesforce recommends it alongside the official extension pack.[^s1]
- **dependsOn → Apex Logging and Debug Logs:** it only analyses logs produced by debug logging, at the levels configured.[^s2][^s6]
- **contrastsWith → Apex Replay Debugger:** both consume debug logs, but the debugger steps through state while the analyzer profiles performance.[^s2][^s3]
- **integratesWith → Salesforce CLI:** CLI log commands retrieve the logs the extension opens.[^s2]
- **related → Governor Limits, SOQL, Developer Console, Web Console:** it surfaces limit usage and query counts, offers a richer alternative to the console log inspector, and runs in the Web Console.[^s3][^s5]

## Sources

[^s1]: Salesforce Developers, "Extensions We Recommend" (Salesforce Extensions for VS Code). https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/recommended-extensions.html (accessed 2026-12-11)
[^s2]: Salesforce Developers, "Generate and View Apex Debug Logs" (Salesforce DX Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.264.0.sfdx_dev.meta/sfdx_dev/sfdx_dev_develop_view_apex_debug_logs.htm (accessed 2026-12-11)
[^s3]: Salesforce Developers Blog, "Find Problems Faster with the Apex Log Analyzer" (2020-12-10). https://developer.salesforce.com/blogs/2020/12/find-problems-faster-with-the-apex-log-analyzer (accessed 2026-12-11)
[^s4]: Salesforce Developers Blog, "Find Problems Faster with the Apex Log Analyzer" (2022-09-15). https://developer.salesforce.com/blogs/2022/09/find-problems-faster-with-the-apex-log-analyzer-2 (accessed 2026-12-11)
[^s5]: Certinia, "Apex Log Analyzer for Salesforce". https://certinia.github.io/debug-log-analyzer (accessed 2026-12-11)
[^s6]: Certinia, "Getting Started | Apex Log Analyzer for Salesforce". https://certinia.github.io/debug-log-analyzer/docs/gettingstarted (accessed 2026-12-11)
