---
id: kt:hardcoded-record-ids
type: AntiPattern
title: Hardcoded Record IDs
aliases: [hard-coded IDs, hardcoding IDs, hard coded record Ids, AvoidHardcodingId, hardcoded Salesforce IDs]
domain: devops-and-alm
summary: >-
  The anti-pattern of writing a specific Salesforce record ID (a record type, queue, user, profile or other record)
  as a literal in Apex, flows, formulas or validation rules. IDs differ between sandboxes and production, so the logic
  breaks or misbehaves after deployment; reference records by developer name or store the value in custom metadata,
  custom labels or custom settings instead.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management]
related: [kt:record-id-formats, kt:custom-metadata-types, kt:custom-labels, kt:custom-settings, kt:record-types, kt:sandbox-types, kt:code-analyzer]
relations:
  - {predicate: queriedWith, object: kt:apex-schema-describe-methods}
  - {predicate: causes, object: kt:deployment-failures}
sources:
  - id: s1
    title: "Why You Should Avoid Hard Coding and Three Alternative Solutions"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2021/why-you-should-avoid-hard-coding-and-three-alternative-solutions
    type: official-blog
    accessed: 2026-12-23
  - id: s2
    title: "DescribeSObjectResult Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_sobject_describe.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Improve Your Apex Code (Coding Conventions)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/success-cloud-coding-conventions/improve-your-apex-code-sc
    type: official-learning
    accessed: 2026-12-23
  - id: s4
    title: "PMD | Engines | Salesforce Code Analyzer"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/engine-pmd.html
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Apex rules (PMD 7.25.0 documentation)"
    publisher: PMD
    url: https://docs.pmd-code.org/pmd-doc-7.25.0/pmd_rules_apex.html
    type: community
    accessed: 2026-12-23
  - id: s6
    title: "Apex rule RSPEC-5379 (hard-coded record Ids)"
    publisher: SonarSource
    url: https://rules.sonarsource.com/apex/rspec-5379
    type: partner
    accessed: 2026-12-23
created: 2026-12-23
---

# Hardcoded Record IDs

Hardcoding a record ID means writing a specific Salesforce ID, such as the ID of a record type, queue, profile or
user, directly into Apex code, a flow, a formula or a validation rule. Salesforce's admin guidance describes the
practice it wants instead as choosing "to not reference IDs or text directly, or 'hard code' them."[^s1] Trailhead's
coding-conventions module lists avoiding hard-coded IDs and constants among its general Apex best practices.[^s3]

## Why it breaks

A component created in one sandbox gets a new ID when it is created again in another sandbox or in production. A
formula, flow or validation rule that names the ID from one org then points at nothing, or at the wrong record, in
the next one, so each org ends up with a different version of the logic.[^s1] The admin blog calls the result a
deployment and maintenance nightmare: every copy of the literal must be found and edited by hand, and a bare ID tells
a reader nothing about what it stands for, which slows troubleshooting.[^s1] SonarSource's Apex rule states the same
root cause: record IDs vary across environments, so code that works in one org can fail after deployment because the
target org has no record with that ID.[^s6]

The typical example is a check such as `if (c.RecordTypeId == '012500000009tuy')`, which a static analyzer flags
because the literal is a 15- or 18-character string starting with a known ID key prefix.[^s6] The structure of those
IDs, including the three-character key prefix, is covered in [[record-id-formats]].

## Alternatives

The admin blog offers these replacements and suggests custom metadata types first:[^s1]

- **Look it up by developer or API name.** In Flow, use a Get Records element that filters on the developer name and pass the returned ID onward, so the logic never contains the ID itself.[^s1]
- **Custom metadata types.** Store the value as a custom metadata record. The records are metadata, so they move with change sets and survive sandbox refreshes; formulas read them through `$CustomMetadata`.[^s1]
- **Custom labels.** Suitable for a small number of values; formulas reference them through `$Label`.[^s1]
- **Hierarchy custom settings.** Hold org-specific values, read in formulas through `$Setup`; the data is not metadata, so export it before a sandbox refresh.[^s1]

In Apex, `Schema.DescribeSObjectResult.getRecordTypeInfosByDeveloperName()` returns a map from record type developer
names to `RecordTypeInfo` objects, so code can get a record type ID at run time without a literal. The map includes
record types the running user cannot access.[^s2] Its sibling `getRecordTypeInfosByName()` is keyed by record type
label rather than developer name.[^s2]

## Detecting it

Salesforce Code Analyzer bundles the PMD engine and supports PMD's Apex rules; `sf code-analyzer rules --rule-selector
pmd --view detail` lists them.[^s4] PMD's Apex rule set includes **AvoidHardcodingId** in the Error Prone category,
and the rule is part of PMD's Apex quickstart rule set, aimed at code deployed between sandbox and production or
installed as a package.[^s5] Commercial analyzers carry an equivalent check (SonarSource RSPEC-5379).[^s6]

## Connections

This anti-pattern sits under **application lifecycle management**, because the damage shows up when changes move
between orgs.[^s1] It is the main practical reason to understand **record ID formats**[^s6] and it is commonly met with
**record types**, which differ in ID across **sandbox types** and production.[^s1] The fixes link it to **custom
metadata types**, **custom labels** and **custom settings**,[^s1] and in Apex to **Apex schema describe methods**,
through which record type IDs are queried by developer name.[^s2] It is related to **Salesforce Code Analyzer**, which
detects it automatically through PMD,[^s4] and it causes **deployment failures** or silent wrong behaviour after a release.[^s6]

## Sources
[^s1]: Salesforce Admins Blog, "Why You Should Avoid Hard Coding and Three Alternative Solutions". https://admin.salesforce.com/blog/2021/why-you-should-avoid-hard-coding-and-three-alternative-solutions (accessed 2026-12-23)
[^s2]: Salesforce Developers, "DescribeSObjectResult Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_sobject_describe.htm (accessed 2026-12-23)
[^s3]: Trailhead, "Improve Your Apex Code". https://trailhead.salesforce.com/content/learn/modules/success-cloud-coding-conventions/improve-your-apex-code-sc (accessed 2026-12-23)
[^s4]: Salesforce Developers, "PMD | Engines | Salesforce Code Analyzer". https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/engine-pmd.html (accessed 2026-12-23)
[^s5]: PMD, "Apex rules (PMD 7.25.0)". https://docs.pmd-code.org/pmd-doc-7.25.0/pmd_rules_apex.html (accessed 2026-12-23)
[^s6]: SonarSource, "Apex rule RSPEC-5379 (hard-coded record Ids)". https://rules.sonarsource.com/apex/rspec-5379 (accessed 2026-12-23)
