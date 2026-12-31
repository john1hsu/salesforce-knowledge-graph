---
id: kt:naming-conventions
type: Concept
title: Naming Conventions
aliases: [Salesforce naming conventions, metadata naming standards, API naming conventions, naming standards]
domain: architecture-practice
summary: >-
  The agreed rules an org or project uses to name Salesforce metadata (Apex classes, objects, fields, automation,
  components) so that names are readable, predictable and safe to change. They sit inside an org's design standards,
  work within the platform's fixed API-name rules (the __c suffix, namespace prefixes), and are recorded and enforced
  through governance, ADRs and CI checks.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:architecture-decision-records, kt:custom-fields, kt:automation-strategy, kt:code-analyzer, kt:namespace-registry]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Choose Naming Conventions (Success Cloud Coding Conventions)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/success-cloud-coding-conventions/choose-naming-conventions-sc
    type: official-learning
    accessed: 2026-12-31
  - id: s2
    title: "Well-Architected Design Standards Template"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/1/asset/immutable/s/d6327ee/assets/pdf/design-standards-template.pdf
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Custom Fields (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/guide/custom-fields.html
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "Build Salesforce Conventions That Adapt to Change"
    publisher: Salesforce
    url: https://salesforce.com/blog/salesforce-conventions-adapt-to-change
    type: official-blog
    accessed: 2026-12-31
  - id: s5
    title: "Register a Namespace for a First-Generation Managed Package"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.pkg1_dev.meta/pkg1_dev/register_namespace_prefix.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s6
    title: "Namespace Prefix (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_namespace_prefix.htm
    type: official-docs
    accessed: 2026-12-31
created: 2026-12-31
---

# Naming Conventions

Naming conventions are the rules a team agrees on for naming Salesforce metadata: Apex classes, custom objects and fields, flows, validation rules, Lightning components and the rest. Salesforce's Well-Architected design standards template places them under readability and long-term maintainability, and Trailhead's coding-conventions module says the goal is to let a developer see at a glance what a component does.[^s1][^s2] Both stress that the exact convention matters less than everyone following the same one; when a client already has conventions, the team adapts to them.[^s1]

## Platform rules a convention must work within

Some naming rules are fixed by the platform, and a convention can only build on top of them:

- **Custom suffix.** Custom field API names end in two underscores and a lowercase c, so a "Hire Date" field becomes `Hire_Date__c`.[^s3]
- **Uniqueness.** Custom field names must be unique within their object.[^s3]
- **Namespace prefix.** In a managed package, Salesforce prepends the namespace and two underscores to component names, so `Expense__c` in namespace `abc` is referenced externally as `abc__Expense__c`.[^s5][^s6]
- **Namespace format.** A namespace is 1 to 15 alphanumeric characters, starts with a letter, can't contain two consecutive underscores, and is case-insensitive and globally unique.[^s5]
- **Permanence.** Once assigned, a namespace can't be changed, so pick it with care.[^s6]

Setup also generates a default API name from the label, which produces Title_Snake_Case names such as `Hire_Date__c` unless the builder changes them.[^s3][^s4]

## What Salesforce's templates recommend

The design standards template gives general rules: use whole words, avoid acronyms and abbreviations, always fill in the description field on custom components, and use title case for natural-language labels.[^s2] For Apex classes, both the template and Trailhead use the pattern `<Namespace>_<ClassName><OptionalSuffix>`:[^s1][^s2]

- The optional namespace is a short project prefix, often an acronym, used only for code exclusive to one app.[^s1][^s2]
- The class name is a PascalCase noun phrase describing its purpose, with no underscores inside it.[^s2]
- A suffix states the role, such as Controller, Extension, Handler, Utilities or TriggerHandler.[^s1][^s2]

The template's worked example is `SBCPT_CustomerAssessmentController`; it marks `SBCPT_Customer_Assessment_Controller` as wrong because of the underscores inside the class name.[^s2] The template leaves rows for teams to add their own rules for other metadata types.[^s2] Trailhead's unit also lists approval processes, validation rules, Visualforce pages and Lightning components among the items a project convention should cover.[^s1]

## Choosing and changing a convention

A 2026 Salesforce architect blog treats naming as a governance decision rather than a style debate.[^s4] It advises mapping the conventions already present in the org before writing new ones, and documenting the goal behind each rule.[^s4] It also suggests weighing options with a decision matrix that includes enforceability and reversibility, instead of taking a vote.[^s4] It notes a trade-off in casing: Title_Snake_Case suits admins because Setup generates it, while PascalCase suits developers. In one deliberately extreme test, it estimated that Title_Snake_Case used about 67% more AI tokens for long identifiers.[^s4]

Reversibility matters because renaming is costly: the blog warns that renaming a custom field can break SOQL queries, flows, managed packages and partner integrations.[^s4] In managed-package Apex, a subscriber's local field with the same API name as a packaged field can also cause duplicate field name errors, which is one reason to keep packaged names distinct.[^s6]

## Enforcing it

A convention that isn't checked drifts. The blog notes that PMD rules can check Apex class names, while metadata rules, such as requiring a description on every custom field, need a CI step or a Salesforce CLI pre-deploy hook.[^s4] It recommends recording each convention in an Architecture Decision Record with a review date, and changing it through a request-for-comments process with a migration plan.[^s4]

## Connections

Naming conventions are part of `kt:salesforce-governance` and are set and used by the `kt:salesforce-architect` as part of an org's design standards.[^s2][^s4] They are recorded and changed through `kt:architecture-decision-records`, and checked in pipelines with static analysis such as the `kt:code-analyzer` (which runs PMD rules).[^s4] They build on the fixed API-name rules of `kt:custom-fields` and on namespace prefixes registered through the `kt:namespace-registry`.[^s3][^s5][^s6] A naming rule for flows is one of the standards an `kt:automation-strategy` sets.[^s1][^s4]

## Sources

[^s1]: Trailhead, "Choose Naming Conventions". https://trailhead.salesforce.com/content/learn/modules/success-cloud-coding-conventions/choose-naming-conventions-sc (accessed 2026-12-31)
[^s2]: Salesforce Architects, "Well-Architected Design Standards Template". https://architect.salesforce.com/1/asset/immutable/s/d6327ee/assets/pdf/design-standards-template.pdf (accessed 2026-12-31)
[^s3]: Salesforce Developers, "Custom Fields" (Object Reference). https://developer.salesforce.com/docs/platform/object-reference/guide/custom-fields.html (accessed 2026-12-31)
[^s4]: Salesforce, "Build Salesforce Conventions That Adapt to Change". https://salesforce.com/blog/salesforce-conventions-adapt-to-change (accessed 2026-12-31)
[^s5]: Salesforce Developers, "Register a Namespace for a First-Generation Managed Package". https://developer.salesforce.com/docs/atlas.en-us.pkg1_dev.meta/pkg1_dev/register_namespace_prefix.htm (accessed 2026-12-31)
[^s6]: Salesforce Developers, "Namespace Prefix" (Apex Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_namespace_prefix.htm (accessed 2026-12-31)
