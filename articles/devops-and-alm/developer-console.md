---
id: kt:developer-console
type: Tool
title: Developer Console
aliases: [Salesforce Developer Console, Dev Console, Force.com Developer Console]
domain: devops-and-alm
summary: >-
  Salesforce's legacy browser-based IDE, opened from inside an org, for editing Apex and other code, running
  Execute Anonymous scripts and SOQL queries, and inspecting debug logs and checkpoints; Web Console is now its
  recommended in-browser successor.
release: "Winter '27"
status: current
broader: [kt:salesforce-platform]
related: [kt:apex-logging-and-debug-logs, kt:apex-testing, kt:soql, kt:query-optimizer-selectivity, kt:salesforce-extensions-for-vs-code]
relations:
  - {predicate: alternativeTo, object: kt:web-console}
  - {predicate: alternativeTo, object: kt:agentforce-vibes-ide}
  - {predicate: contrastsWith, object: kt:apex-interactive-debugger}
  - {predicate: contrastsWith, object: kt:apex-replay-debugger}
  - {predicate: dependsOn, object: kt:api-access-control}
sources:
  - id: s1
    title: "Salesforce Platform: Developer Console Access with API Access Control Enabled"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005132451&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Debug and Run Diagnostics (Apex & .NET Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/apex_basics_dotnet/debugging_diagnostics
    type: official-learning
    accessed: 2026-12-03
  - id: s3
    title: "Working with Logs in the Developer Console (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-debugging-system-log-console.html
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Debug Log (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-debugging-debug-log.html
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Announcing General Availability: Web Console – Your Modern In-Browser IDE"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/09/announcing-general-availability-web-console-your-modern-in-browser-ide
    type: official-blog
    accessed: 2026-12-03
  - id: s6
    title: "Introduction to Web Console"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/webconsole/guide/what-is-web-console.html
    type: official-docs
    accessed: 2026-12-03
created: 2026-12-03
---

# Developer Console

The **Developer Console** is the web-based integrated development environment that runs inside a Salesforce org, used to write, debug and test Apex code and queries without installing anything locally.[^s1] For years it was the quickest way to try a snippet of Apex, run a SOQL query or read a debug log straight from the org. Salesforce now positions **Web Console** as the modern alternative to the "aging Developer Console", but the older tool remains available.[^s5][^s6]

## What it does

The console bundles a code editor with diagnostic tools that share the same session and the same debug log settings:

- **Execute Anonymous**: Debug > Open Execute Anonymous Window runs ad-hoc Apex, and selecting *Open Log* shows the resulting debug log at once.[^s2]
- **Logs tab and Log Inspector**: the Logs tab opens debug logs in Log Inspector, a context-sensitive viewer of what ran, what triggered it and what followed.[^s3]
- **Raw logs**: right-clicking a log and choosing *Open Raw Log* shows elapsed time, which the Execution Log view omits.[^s3]
- **Perspectives**: the Perspective Manager switches between predefined panel layouts such as one with Timeline and Executed Units tabs.[^s2]
- **Checkpoints**: clicking the editor margin sets a checkpoint that captures variables and heap at that line in the next run.[^s2]

Checkpoints are deliberately not breakpoints. They record detailed state but never pause execution, because holding a transaction and its database connections open is a problem on shared multitenant infrastructure.[^s2] Inspecting a checkpoint shows a Symbols tab of keys and values and a Heap tab of object counts and total size.[^s2]

## Log levels and categories

What the console captures is driven by debug log levels. Debug > Change Log Levels edits the trace setting for the current user.[^s2] Each **log category** is a type of information, for example Database, Workflow, Validation, Callout, Apex Code, Apex Profiling, Visualforce or System. Each **log level** sets how much is logged, from NONE through ERROR, WARN, INFO, DEBUG, FINE and FINER up to FINEST.[^s3] Levels are cumulative, so FINE also includes DEBUG and everything below it.[^s3]

## Limits and gotchas

- While the console is open, its log levels apply to all logs, including those written during deployments.[^s3]
- The Apex guide therefore advises checking that the Apex Code level is not FINEST before a deployment.[^s3]
- At FINEST, logs record every Apex variable assignment, which can expose sensitive data.[^s4]
- Each debug log must be 20 MB or smaller; above that, older lines such as earlier `System.debug` output are removed.[^s4]
- System debug logs are kept for 24 hours and monitoring debug logs for seven days.[^s4]
- Generating more than 1,000 MB of logs in 15 minutes disables trace flags; above 1,000 MB stored, trace flags cannot be added or edited.[^s4]
- With API Access Control on, the console needs "Use Any API Client" granted outside a session-based permission set, or it won't open.[^s1]

## When to use it (and when not)

The console still suits a quick look inside an org: rerunning a script, reading one log, or checking a query. For heavier work Salesforce now points developers elsewhere.[^s6] Web Console, which reached general availability in September 2026, is built on VS Code for the Web with the Salesforce extensions. It offers the same core functions plus LWC editing, an Org Browser and SOQL Builder, and it is enabled by default for admins.[^s5] Its production guardrail makes Apex read-only there, while sandboxes allow inline edits.[^s5] Teams that still want the old console can switch it back on under Setup > Development > Web Console with the *Enable Developer Console* toggle.[^s5]

## Connections

The Developer Console is a client of the platform's debug log machinery, so it sits next to **Apex logging and debug logs** and shares their limits.[^s4] It is an **alternative to** Web Console, its in-browser successor, and to the paid Agentforce Vibes IDE.[^s5][^s6] Its checkpoints, which capture state without pausing, **contrast with** debuggers that halt execution, such as the Apex Interactive Debugger, and with the Apex Replay Debugger's log-based approach.[^s2] Running SOQL there connects it to **SOQL** and query selectivity, and opening it **depends on** API Access Control permissions when that feature is on.[^s1]

## Sources
[^s1]: Salesforce Help, "Salesforce Platform: Developer Console Access with API Access Control Enabled". https://help.salesforce.com/s/articleView?id=005132451&language=en_US&type=1 (accessed 2026-12-03)
[^s2]: Trailhead, "Debug and Run Diagnostics (Apex & .NET Basics)". https://trailhead.salesforce.com/en/apex_basics_dotnet/debugging_diagnostics (accessed 2026-12-03)
[^s3]: Salesforce Developers, "Working with Logs in the Developer Console". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-debugging-system-log-console.html (accessed 2026-12-03)
[^s4]: Salesforce Developers, "Debug Log". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-debugging-debug-log.html (accessed 2026-12-03)
[^s5]: Salesforce Developers Blog, "Announcing General Availability: Web Console – Your Modern In-Browser IDE" (2026-09-08). https://developer.salesforce.com/blogs/2026/09/announcing-general-availability-web-console-your-modern-in-browser-ide (accessed 2026-12-03)
[^s6]: Salesforce Developers, "Introduction to Web Console". https://developer.salesforce.com/docs/platform/webconsole/guide/what-is-web-console.html (accessed 2026-12-03)
