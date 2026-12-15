---
id: kt:per-namespace-governor-limits
type: Limit
title: Per-Namespace Governor Limits
aliases: [certified managed package limits, cumulative cross-namespace limits, cross-namespace governor limits, LIMIT_USAGE_FOR_NS]
domain: platform-architecture
summary: >-
  The rule that gives each certified managed package its own allotment of most per-transaction Apex limits, caps the
  combined total at 11 times the per-namespace value, and keeps CPU time, heap and execution time shared.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:first-generation-managed-packages, kt:second-generation-managed-packages, kt:apex-heap-size-limit, kt:apex-logging-and-debug-logs, kt:namespaceaccessible-annotation]
relations:
  - {predicate: dependsOn, object: kt:appexchange-security-review}
  - {predicate: contrastsWith, object: kt:apex-cpu-time-limit}
  - {predicate: causes, object: kt:limit-exception}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-gov-limits.html
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Develop and Distribute Apex for Managed Packages (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_manpkgs_chapter.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Debug Log (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_debugging_debug_log.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Script Limits, Begone!"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2013/09/script-limits-begone
    type: official-blog
    accessed: 2026-12-15
  - id: s5
    title: "Namespaces for Second-Generation Managed Packages"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.pkg2_dev.meta/pkg2_dev/sfdx_dev_dev2gp_plan_namespaces.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "CPU Timeout Issues"
    publisher: Full Circle Insights
    url: https://support.fullcircleinsights.com/hc/en-us/articles/43900398250004-CPU-Timeout-Issues
    type: partner
    accessed: 2026-12-15
created: 2026-12-15
---

# Per-Namespace Governor Limits

Apex governor limits apply to a transaction, but not every piece of code in that transaction draws on the same budget. A **certified** managed package, meaning one that has passed the AppExchange security review, receives its own set of most per-transaction limits, counted separately from the org's own code.[^s1] The boundary is the package **namespace**, the prefix that Salesforce adds to a package's class, method and variable names so that they do not collide in a subscriber org.[^s2]

## How it works

Suppose an org's trigger and a certified package's trigger both run in one synchronous save. The org's code can issue 150 DML statements and 100 SOQL queries, and the package can issue another 150 and 100 of its own. The transaction as a whole can therefore pass the familiar figures without failing, provided that no single namespace exceeds its own allotment.[^s1]

A second ceiling limits the combined total. Across all certified namespaces, the cumulative cap is 11 times the per-namespace limit. The Winter '27 (API 68.0) guide lists these totals per transaction:[^s1]

| Resource | Per namespace (sync) | Cumulative |
|---|---|---|
| SOQL queries | 100 | 1,100[^s1] |
| `Database.getQueryLocator` records | 10,000 | 110,000 |
| SOSL queries | 20 | 220 |
| DML statements | 150 | 1,650 |
| Callouts | 100 | 1,100 |
| `sendEmail` calls | 10 | 110 |

## What stays shared

Four limits count once for the whole transaction, however many certified packages take part:[^s1]

- Total heap size: 10 MB synchronous, 25 MB asynchronous.[^s1]
- CPU time: 10,000 ms synchronous, 60,000 ms asynchronous.[^s1]
- Maximum transaction execution time: 10 minutes.[^s1]
- The maximum number of unique namespaces.[^s1]

CPU time was not always pooled in this way. Certified packages once had their own bucket of script statements. When Salesforce replaced that limit with CPU time in 2013, it made the timeout transaction-wide, because CPU use cannot be divided cleanly between packages.[^s4]

## Limits and gotchas

- **Certification matters, not packaging.** A managed package that has not passed security review has a namespace but no separate limits. Its usage counts against the same budget as the org's custom code, even if it is listed on AppExchange.[^s1]
- **The documentation disagrees on namespace counts.** The limits page says any number of certified namespaces can be invoked in a transaction, yet also lists a shared maximum of unique namespaces.[^s1] The managed packages chapter says a transaction can reference only 10 unique namespaces, including those reached indirectly through triggers.[^s2] Treat 10 as the safe design ceiling.
- **Blame can be misleading.** One ISV notes that the package running when the shared CPU limit is crossed is named in the exception, even if other code used most of the time.[^s6]
- **Logs report by namespace.** Salesforce's sample debug log has a `LIMIT_USAGE_FOR_NS` block for the `(default)` namespace inside the cumulative usage section.[^s3] The same ISV says non-package usage is grouped under that default entry, and warns that logs are not a reliable measure of a managed package's CPU time.[^s6]

## When it matters in design

For **admins and architects**, the rule explains why a well-built certified app rarely uses up the org's SOQL or DML allowance but can still contribute to CPU or heap failures. When you assess several packages that automate the same object, look first at the shared limits, since separate allotments give no protection there.[^s1]

For **ISVs**, namespace planning is hard to undo. Several second-generation managed packages can share one namespace, but each package belongs to exactly one, and the association cannot be changed later.[^s5] Because the limits guide counts usage by namespace, splitting a product into packages under the same namespace should not be assumed to add headroom; the guide does not describe any extra allotment per package.[^s1]

## Connections

This rule refines **governor limits**, its broader concept, by defining whose usage is counted together.[^s1] It **depends on** the **AppExchange security review**, which is what makes a package certified.[^s1] It **contrasts with** the **Apex CPU time limit**, which, like the **heap size limit**, is never split by namespace.[^s1][^s4] **First-** and **second-generation managed packages** are the containers that carry namespaces, and `@NamespaceAccessible` lets second-generation packages in the same namespace share public Apex.[^s2] Usage appears by namespace in **debug logs**[^s3], and an overrun, such as a CPU timeout, **causes** a **limit exception**.[^s6]

## Sources

[^s1]: Salesforce Developers, "Execution Governors and Limits" (Winter '27, API 68.0). https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-gov-limits.html (accessed 2026-12-15)
[^s2]: Salesforce Developers, "Develop and Distribute Apex for Managed Packages" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_manpkgs_chapter.htm (accessed 2026-12-15)
[^s3]: Salesforce Developers, "Debug Log" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_debugging_debug_log.htm (accessed 2026-12-15)
[^s4]: Salesforce Developers Blog, "Script Limits, Begone!" (2013). https://developer.salesforce.com/blogs/engineering/2013/09/script-limits-begone (accessed 2026-12-15)
[^s5]: Salesforce Developers, "Namespaces for Second-Generation Managed Packages". https://developer.salesforce.com/docs/atlas.en-us.pkg2_dev.meta/pkg2_dev/sfdx_dev_dev2gp_plan_namespaces.htm (accessed 2026-12-15)
[^s6]: Full Circle Insights, "CPU Timeout Issues". https://support.fullcircleinsights.com/hc/en-us/articles/43900398250004-CPU-Timeout-Issues (accessed 2026-12-15)
