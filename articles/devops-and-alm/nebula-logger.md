---
id: kt:nebula-logger
type: Tool
title: Nebula Logger
aliases: [NebulaLogger, jongpie/NebulaLogger, Nebula Logger for Salesforce]
domain: devops-and-alm
summary: >-
  A free, MIT-licensed logging and observability framework built natively on Salesforce that captures log entries
  from Apex, Lightning components, Flow and OmniStudio, publishes them through a platform event so they survive a
  failed transaction, and stores them in custom objects for reporting, tagging, masking and scheduled purge.
release: "Winter '27"
status: current
broader: [kt:observability, kt:application-lifecycle-management]
related: [kt:logging-strategy, kt:apex-logging-and-debug-logs, kt:flow-logging, kt:custom-settings, kt:custom-metadata-types]
relations:
  - {predicate: dependsOn, object: kt:platform-events}
  - {predicate: implements, object: kt:logging-strategy}
  - {predicate: consumedBy, object: kt:apex}
  - {predicate: consumedBy, object: kt:omnistudio}
  - {predicate: alternativeTo, object: kt:apex-logging-and-debug-logs}
  - {predicate: dependsOn, object: kt:unlocked-packages}
sources:
  - id: s1
    title: "NebulaLogger (jongpie/NebulaLogger) README"
    publisher: GitHub
    url: https://www.Github.com/jongpie/NebulaLogger
    type: community
    accessed: 2027-01-01
  - id: s2
    title: "Nebula Logger Apex documentation"
    publisher: jongpie (GitHub Pages)
    url: https://jongpie.github.io/NebulaLogger/apex
    type: community
    accessed: 2027-01-01
  - id: s3
    title: "Enterprise Messaging Platform Events (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-intro-emp.html
    type: official-docs
    accessed: 2027-01-01
  - id: s4
    title: "CodeLive: Log You Some Events for Great Good"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/12/codelive-log-you-some-events-for-great-good
    type: official-blog
    accessed: 2027-01-01
  - id: s5
    title: "Decoupled Publishing and Subscription (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-considerations-decoupled-processes.html
    type: official-docs
    accessed: 2027-01-01
  - id: s6
    title: "Easily Debug Salesforce Using Nebula Logger"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/easily-debug-salesforce-using-nebula-logger/
    type: community
    accessed: 2027-01-01
created: 2027-01-01
---

# Nebula Logger

Nebula Logger is an open-source logging framework for Salesforce, published under the MIT license and built entirely on the platform with no required external dependencies.[^s1] It gives Apex classes and triggers, anonymous Apex, Lightning Web Components, Aura components, Flow (any flow type that supports invocable actions) and OmniStudio omniscripts and integration procedures one shared way to write log entries.[^s1] Its creator, Jonathan Gillespie, started it with James Simone, and it split off from the earlier Nebula Framework in 2018.[^s6] It is a community project, not a Salesforce product.

## How it works

Code calls a logging level method, such as `Logger.error`, `warn`, `info`, `debug`, or the finer levels down to `finest`, and then `Logger.saveLog()`.[^s1] Each entry is built by the `LogEntryEventBuilder` class into a `LogEntryEvent__e` platform event record. A handler then normalizes those events into `Log__c` and `LogEntry__c` records.[^s2] Tags are kept in `LogEntryTag__c` and `LoggerTag__c`, and scenarios in `LoggerScenario__c`.[^s1] The result is one consolidated log per transaction, which users can query with standard reports and dashboards.[^s6] Lightning Web Components import `getLogger` from the `c/logger` module, and Flow uses invocable actions such as "Add Log Entry for an SObject Record".[^s1]

The default save method, `EVENT_BUS`, publishes through the `EventBus` class. Other options are `QUEUEABLE`, which defers the save to a queueable job to spread limit use, and `REST`, which makes a synchronous call with the current user's session.[^s1] Developers can also pause, resume or discard buffered entries with `suspendSaving`, `resumeSaving` and `flushBuffer`.[^s1]

## Why a platform event

When Apex hits an uncaught exception, all DML in the transaction is rolled back, including any log record inserted directly. A platform event published immediately doesn't count as DML, so it still goes out.[^s4] The Platform Events Developer Guide confirms this: Publish Immediately events don't respect transaction boundaries, and their published messages can't be rolled back with `setSavepoint()` and `rollback()`.[^s3] Salesforce Ben's article gives the same reason for Nebula Logger's design.[^s6] The trade-off is that publishing is decoupled from the transaction. A subscriber can't assume that the publisher's data changes were committed when it gets the event.[^s5]

## Configuration and operations

- **Settings.** `LoggerSettings__c` is a hierarchy custom setting that can be set at the org, profile and user level. It controls items such as the default save method.[^s1]
- **Feature flags and masking.** Global flags live in the `LoggerParameter__mdt` custom metadata type. Regex masking rules live in `LogEntryDataMaskRule__mdt`, with built-in rules for US Social Security and card numbers.[^s1][^s6]
- **Retention.** A batch class deletes logs whose `LogRetentionDate__c` is today or earlier. A schedulable class runs it, and the retention date comes from `LoggerSettings__c`.[^s2][^s6]
- **Extensibility.** A plugin framework in Apex or Flow runs on trigger events of the logger's objects, with a Slack plugin as an example. It is available only in the unlocked package.[^s1][^s6]
- **ISV use.** Packages can log through the `CallableLogger` class, which implements `System.Callable`, so they need no hard dependency on Nebula Logger.[^s1][^s2]

## Packaging choices and gotchas

Nebula Logger ships as an unlocked package with no namespace, which is the recommended option, and as a managed package in the `Nebula` namespace. The managed package gets slower minor releases, supports only global methods, and lacks the plugin framework. Only the unlocked package automatically copies entries to `System.debug()`.[^s1] Teams can also deploy the metadata directly.[^s6] Saving directly with DML has the same rollback risk as a home-grown logger: an exception can stop the entries from being saved.[^s1] Old logs stay in the org until the scheduled purge job deletes them, so it should be scheduled as part of setup.[^s2][^s6]

## Connections

Nebula Logger sits **broader** under observability and application lifecycle management. It **implements** a logging strategy and **depends on** platform events for rollback-safe capture.[^s3][^s4] Apex and OmniStudio **consume** its logging API.[^s1] It is an **alternative to** relying only on Apex debug logs, since it can also copy entries to `System.debug()`, and it complements flow logging.[^s1] Its configuration uses a custom setting and custom metadata types.[^s1] Its recommended distribution **depends on** unlocked packages.[^s1]

## Sources

[^s1]: GitHub, "NebulaLogger" README (jongpie/NebulaLogger). https://www.Github.com/jongpie/NebulaLogger (accessed 2027-01-01)
[^s2]: jongpie, "Nebula Logger Apex documentation". https://jongpie.github.io/NebulaLogger/apex (accessed 2027-01-01)
[^s3]: Salesforce Developers, "Enterprise Messaging Platform Events" (Platform Events Developer Guide). https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-intro-emp.html (accessed 2027-01-01)
[^s4]: Kevin Poorman, "CodeLive: Log You Some Events for Great Good", Salesforce Developers Blog, 2020-12-07. https://developer.salesforce.com/blogs/2020/12/codelive-log-you-some-events-for-great-good (accessed 2027-01-01)
[^s5]: Salesforce Developers, "Decoupled Publishing and Subscription" (Platform Events Developer Guide). https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-considerations-decoupled-processes.html (accessed 2027-01-01)
[^s6]: Atlas Can, "Easily Debug Salesforce Using Nebula Logger", Salesforce Ben. https://www.salesforceben.com/easily-debug-salesforce-using-nebula-logger/ (accessed 2027-01-01)
