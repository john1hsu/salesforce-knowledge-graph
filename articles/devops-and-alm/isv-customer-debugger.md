---
id: kt:isv-customer-debugger
type: Tool
title: ISV Customer Debugger
aliases: [ISV Debugger, Apex ISV Debugger, Partner Debugging Session, SFDX Create and Set Up Project for ISV Debugging]
domain: devops-and-alm
summary: >-
  A capability of the Apex Interactive Debugger extension that lets an AppExchange partner, logged in through its
  License Management Org, set breakpoints and step through its managed package Apex in a customer's sandbox in real
  time, from VS Code or Agentforce Vibes IDE.
release: "Winter '27"
status: current
broader: [kt:apex-interactive-debugger, kt:salesforce-extensions-for-vs-code]
related: [kt:license-management-app, kt:second-generation-managed-packages]
relations:
  - {predicate: dependsOn, object: kt:subscriber-support-console}
  - {predicate: dependsOn, object: kt:grant-login-access}
  - {predicate: integratesWith, object: kt:agentforce-vibes-ide}
  - {predicate: alternativeTo, object: kt:apex-logging-and-debug-logs}
sources:
  - id: s1
    title: "ISV Customer Debugger (Salesforce Extensions for Visual Studio Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/isv-debugger.html
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "Debug Subscriber Orgs"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg2-dev/guide/apex-debugging-sub-org.html
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Debug Apex Code"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/apex-debugging.html
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Apex ISV Debugger (Agentforce Vibes IDE)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/code-builder/guide/isv-debugger.html
    type: official-docs
    accessed: 2026-12-01
created: 2026-12-01
---

# ISV Customer Debugger

The **ISV Customer Debugger** (also called the ISV Debugger) lets a Salesforce partner debug its own managed package code directly inside a customer's org, in real time.[^s3] Subscribers cannot see managed code, so problems that only show up with a particular customer's data and configuration are hard to diagnose from the outside; the debugger lets the partner work with that customer and step through the package's Apex where the issue actually occurs.[^s1] It ships as part of the Apex Interactive Debugger extension (`salesforcedx-vscode-apex-debugger`) in the Salesforce Extension Pack, so nothing else needs to be installed.[^s1] The same workflow is documented for Agentforce Vibes IDE, the browser-based counterpart of the desktop tooling.[^s4]

## How it works

A session always starts from the partner's License Management Org (LMO) and the customer's sandbox:[^s1][^s4]

1. In the LMO, give support or engineering users the **View and Debug Managed Apex** permission through a profile or permission set.[^s1]
2. After the customer grants login access, log in to their sandbox from the LMO's subscriber support tooling.[^s1]
3. In the subscriber sandbox, open **Setup > Apex Debugger** and click **Start Partner Debugging Session**, then copy the generated `forceide://` URL.[^s1]
4. In VS Code, run **SFDX: Create and Set Up Project for ISV Debugging**, paste the URL, and choose a project name and folder.[^s1]
5. The extension retrieves the packaged metadata, the subscriber's metadata and skeleton classes for other installed packages, builds a Salesforce DX project and writes a launch configuration; this retrieval can take a long time.[^s1]
6. Open an Apex class or trigger, set breakpoints, and start debugging from the Debug view.[^s1]

Clicking **Return to subscriber overview** ends the debugging session; if a session expires, the partner repeats the setup steps from Setup to start a new one.[^s1]

## Limits and licensing

- Debugging runs only in sandbox orgs, so sessions can only be started from a customer's sandbox, not production.[^s1][^s2]
- Each License Management Org gets one free ISV Customer Debugger session at a time.[^s2]
- Partners that buy Apex Debugger licenses can debug several customers at once and also debug their own sandboxes and scratch orgs.[^s1]
- Scratch-org use requires the DebugApex feature, with the Apex Debugger license on the Dev Hub, which for ISVs is their Partner Business Org.[^s3]
- Breakpoints fire only for Apex run by the Login As user; events triggered by other users in the org do not stop.[^s1]

For comparison, customers (not partners) get one free Interactive Debugger license in Performance and Unlimited Editions, can buy it in Enterprise Edition, and cannot use it in Trial or Developer Edition orgs; the Apex Replay Debugger needs no license.[^s3]

## Gotchas

The metadata pulled into the local project includes the subscriber's own code, which is the customer's intellectual property. Salesforce tells partners to delete the project once debugging is done and never to commit subscriber metadata to version control.[^s1] Because sessions can only be started from a customer's sandbox, an issue seen in production has to be reproduced in one of the customer's sandboxes before it can be debugged live.[^s1][^s2]

## When to use it vs. alternatives

The lighter-weight option is **Subscriber Debug Logs**: from the License Management App a partner can switch on debug logs for a package namespace in a subscriber org, and for second-generation packages that covers every package in the namespace.[^s2] Those logs contain unobfuscated Apex and are visible to the subscriber.[^s2] Logs suit after-the-fact analysis (the Apex Replay Debugger, which needs no license, steps through a captured log), while the ISV Customer Debugger suits live, breakpoint-by-breakpoint investigation of logic that depends on the customer's org.[^s2][^s3]

## Connections

The tool is a specialization of the **Apex Interactive Debugger** and is delivered through the **Salesforce Extensions for VS Code**, with the same flow **integrating with** **Agentforce Vibes IDE**.[^s1][^s4] It **depends on** the **Subscriber Support Console** of the **License Management App** for logging in to customer orgs, and on the customer's **Grant Login Access** setting.[^s1][^s2] It serves partners shipping **managed packages**, including **second-generation managed packages**, and is an **alternative to** namespace-level **debug logs** when live debugging is needed.[^s2][^s3]

## Sources

[^s1]: Salesforce Developers, "ISV Customer Debugger" (Salesforce Extensions for Visual Studio Code). https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/isv-debugger.html (accessed 2026-12-01)
[^s2]: Salesforce Developers, "Debug Subscriber Orgs". https://developer.salesforce.com/docs/platform/pkg2-dev/guide/apex-debugging-sub-org.html (accessed 2026-12-01)
[^s3]: Salesforce Developers, "Debug Apex Code". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/apex-debugging.html (accessed 2026-12-01)
[^s4]: Salesforce Developers, "Apex ISV Debugger" (Agentforce Vibes IDE). https://developer.salesforce.com/docs/platform/code-builder/guide/isv-debugger.html (accessed 2026-12-01)
