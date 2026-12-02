---
id: kt:apex-interactive-debugger
type: Tool
title: Apex Interactive Debugger
aliases: [Apex Debugger, Interactive Apex Debugger, salesforcedx-vscode-apex-debugger, Launch Apex Debugger]
domain: devops-and-alm
summary: >-
  A licensed, real-time Apex debugger in the Salesforce Extensions for VS Code (and Agentforce Vibes IDE) that pauses
  live requests in a sandbox or scratch org at breakpoints so a developer can step through code and inspect variables
  and the call stack.
release: "Winter '27"
status: current
broader: [kt:salesforce-extensions-for-vs-code, kt:apex]
related: [kt:scratch-orgs, kt:asynchronous-apex, kt:apex-testing, kt:agentforce-vibes-ide]
relations:
  - {predicate: hasPart, object: kt:isv-customer-debugger}
  - {predicate: alternativeTo, object: kt:apex-replay-debugger}
  - {predicate: contrastsWith, object: kt:apex-logging-and-debug-logs}
  - {predicate: dependsOn, object: kt:dev-hub}
  - {predicate: dependsOn, object: kt:permission-sets}
sources:
  - id: s1
    title: "Apex Interactive Debugger (Salesforce Extensions for Visual Studio Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/interactive-debugger.html
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Apex Interactive Debugger (Agentforce Vibes IDE)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/code-builder/guide/interactive-debugger.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Debug Apex (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_develop_apex_debugger.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Debug Apex Code"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/apex-debugging.html
    type: official-docs
    accessed: 2026-12-02
created: 2026-12-02
---

# Apex Interactive Debugger

The **Apex Interactive Debugger** (often just "Apex Debugger") is Salesforce's traditional, live debugger for Apex: it pauses real requests in a sandbox or scratch org at breakpoints and lets a developer inspect state in real time, with VS Code as the client.[^s1] It ships as the `salesforce.salesforcedx-vscode-apex-debugger` extension in the Salesforce Extension Pack, separate from the free Replay Debugger extension.[^s3] The same debugger is documented for Agentforce Vibes IDE, the browser-based counterpart of the desktop tooling.[^s2]

## What it can do

While a request is paused, the debugger exposes the things a log file cannot show interactively:[^s1]

- Line breakpoints in Apex classes and triggers, set by clicking the editor gutter of a `.cls` or `.trigger` file.[^s1]
- Variable views covering sObjects, collections and Apex system types, plus the full call stack, including triggers fired by DML and method-to-method calls.[^s1]
- Step into, step over, step out and run to the next breakpoint, with output sent to the Debug Console.[^s1]
- Exception breakpoints, configured with **SFDX: Configure Apex Debug Exceptions**, set to always or never break for System exceptions and project exception classes.[^s1]
- Visibility into global classes, exceptions and triggers of installed managed packages, where only global variables are shown for hidden managed types.[^s1]

## Licensing and setup

The debugger is licensed by session, not free. Performance and Unlimited Edition orgs include one Apex Debugger session, Enterprise Edition orgs can buy sessions, and Developer Edition and trial orgs cannot use it.[^s3][^s4] To debug a scratch org, add the `DebugApex` feature to the scratch org definition file; the Dev Hub that creates it must hold an available Apex Debugger session.[^s3][^s4] The default license in a License Management Org works only for the ISV Customer Debugger, and teams without a license are pointed to the Replay Debugger instead.[^s1]

Each debugging user needs the **Debug Apex** system permission, typically granted through a permission set with no user license; Salesforce adds the permissions it depends on automatically.[^s1] The project then needs a `.vscode/launch.json` entry of type `apex` with request `launch` and `sfdxProject` pointing at the workspace root.[^s1] Optional filters narrow what pauses: `userIdFilter`, `requestTypeFilter` and a regular-expression `entryPointFilter`; with no user filter, every event in the org can trigger debugging.[^s1] A session is stopped with **SFDX: Stop Apex Debugger Session**, and administrators manage Dev Hub sessions under **Setup > Apex Debugger**.[^s1]

## Limits and gotchas

- Only sandboxes and scratch orgs are supported, and up to two threads can be debugged at a time.[^s1]
- No conditional breakpoints, no variable watches and no eval; Execute Anonymous code cannot be stepped through.[^s1]
- Asynchronous entry points are not supported: Batch, Queueable, Scheduled and future Apex, async tests and inbound email.[^s1]
- Code between `Test.startTest()` and `Test.stopTest()` runs synchronously, so that block of an async test can still be debugged.[^s1]
- There is no hot swapping: saving Apex, Visualforce, Lightning, permission, preference or schema changes is blocked during a session.[^s1]
- Installing or uninstalling a package, or any save that recompiles org metadata, ends the active session.[^s1]
- Closing VS Code without stopping the session orphans it, and no new session can start until that orphan is cleared.[^s1]
- The unofficial third-party "Salesforce Apex Debug" extension conflicts with it and should be disabled.[^s1]

## When to use it (and when not)

Salesforce positions three debuggers side by side. The Interactive Debugger suits reproducible issues where stepping through live code is fastest; the Replay Debugger needs no license and works on captured debug logs, including in orgs where the live debugger is unavailable; the ISV Customer Debugger targets partners diagnosing managed-package code in a subscriber's sandbox.[^s4] Because a session is scarce (often one per org) and blocks metadata saves while it runs, many teams reserve it for hard bugs and use logs or replay for routine work.[^s1][^s4]

## Connections

The debugger is part of the Salesforce Extensions for VS Code and debugs Apex classes and triggers.[^s1] It contains the ISV Customer Debugger, which runs from the same extension.[^s3] It is the live alternative to the log-based Apex Replay Debugger and contrasts with reading raw debug logs.[^s4] Scratch-org debugging depends on the Dev Hub holding a session, and user access depends on a permission set granting Debug Apex.[^s1][^s3] Its inability to pause asynchronous Apex shapes how developers debug async code and tests, and it is also available in Agentforce Vibes IDE.[^s1][^s2]

## Sources
[^s1]: Salesforce Developers, "Apex Interactive Debugger" (Salesforce Extensions for VS Code). https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/interactive-debugger.html (accessed 2026-12-02)
[^s2]: Salesforce Developers, "Apex Interactive Debugger" (Agentforce Vibes IDE). https://developer.salesforce.com/docs/platform/code-builder/guide/interactive-debugger.html (accessed 2026-12-02)
[^s3]: Salesforce Developers, "Debug Apex", Salesforce DX Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_develop_apex_debugger.htm (accessed 2026-12-02)
[^s4]: Salesforce Developers, "Debug Apex Code". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/apex-debugging.html (accessed 2026-12-02)
