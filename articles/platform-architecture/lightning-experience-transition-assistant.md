---
id: kt:lightning-experience-transition-assistant
type: Tool
title: Lightning Experience Transition Assistant
aliases: [Transition Assistant, LEX Transition Assistant, Lightning Experience Migration Assistant, Lightning Migration Assistant]
domain: platform-architecture
summary: >-
  A guided Setup tool that walks admins through moving an org from Salesforce Classic to Lightning Experience in three
  phases (Discover, Roll Out, Optimize), bundling the Readiness Check, the Configuration Converter, user-switching
  controls and the switch that makes Lightning Experience the org's only interface.
release: "Winter '27"
status: current
broader: [kt:lightning-experience]
related: [kt:salesforce-classic, kt:lightning-usage-app, kt:change-management-and-adoption, kt:salesforce-optimizer, kt:visualforce, kt:in-app-guidance]
relations:
  - {predicate: hasPart, object: kt:lightning-experience-configuration-converter}
  - {predicate: integratesWith, object: kt:lightning-usage-app}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: consumedBy, object: kt:change-management-and-adoption}
sources:
  - id: s1
    title: "How to Transition to Lightning Experience (Spring '24)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/lex.pdf
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Prepare for the Transition to Lightning Experience"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_educating
    type: official-learning
    accessed: 2026-12-05
  - id: s3
    title: "Drive Lightning Experience Adoption"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_enabling
    type: official-learning
    accessed: 2026-12-05
  - id: s4
    title: "The One-Stop Shop for Your Lightning Experience Transition"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2019/the-one-stop-shop-for-your-lightning-experience-transition
    type: official-blog
    accessed: 2026-12-05
  - id: s5
    title: "Make the Move to Lightning Experience in 60 Days"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/make-the-move-to-lightning-experience-in-60-days
    type: official-blog
    accessed: 2026-12-05
  - id: s6
    title: "Redesigned Lightning Experience Migration Assistant in Summer '17"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/redesigned-lightning-migration-assistant-summer-17
    type: official-blog
    accessed: 2026-12-05
created: 2026-12-05
---

# Lightning Experience Transition Assistant

The Lightning Experience Transition Assistant is the Setup tool Salesforce provides for moving an org, and its users, off Salesforce Classic and onto Lightning Experience. It organizes the work into three phases — Discover, Roll Out and Optimize — and gathers the supporting tools in one place.[^s1] It replaced the older Lightning Experience Migration Assistant and is reached from the same spot in Setup.[^s1][^s4] In Classic, admins open it with the **Get Started** button on the Transition Assistant tile at the top of the Setup menu; in Lightning Experience it appears as the first Setup entry.[^s1] Using it takes the "View Setup and Configuration" and "Customize Application" permissions, and it is available in Group, Professional, Enterprise, Performance, Unlimited and Developer Editions.[^s1]

## How it works

Each phase is split into stages; clicking a stage reveals its recommended activities, and the assistant marks actions and stages as done so admins can see progress at a glance.[^s1] The Admins blog described the stages as checklists when the redesigned assistant launched in 2019.[^s4]

- **Discover**: learn the benefits, evaluate business priorities and org readiness, plan the rollout and align stakeholders.[^s1]
- **Roll Out**: manage change, implement Lightning-only features, adjust customizations and launch access for users.[^s1]
- **Optimize**: measure against goals, motivate adoption, iterate, and finally turn off Classic.[^s1]

In Discover, the Evaluate stage offers **Check Readiness**, which produces a personalized Readiness Report showing which adjustments the org needs and, in a "Which Users Are Ready" section, which profiles could move as-is — a good basis for picking pilot groups.[^s2] The **Preview** option lets an admin explore the production org in Lightning Experience without leaving Classic.[^s2] Trailhead lays out three rollout strategies: gradual by groups (recommended), all at once, or starting over in a new org; access is granted team by team through permission sets carrying the "Lightning Experience User" permission.[^s2]

Roll Out is where the **Configuration Converter** lives. Its tabs cover converted buttons, hard-coded URLs, Visualforce pages and AppExchange packages; JavaScript buttons can be converted to a custom button or link, a quick action, or a Lightning component, while the original button is left untouched.[^s1] Partial component conversions are incomplete and Salesforce warns not to deploy them as-is.[^s1] Running the converter needs both "Customize Application" and "Modify All Data".[^s1] Visualforce scan results are grouped by profile and ranked by user impact; since October 2019 they appear only in the converter rather than as email attachments.[^s1]

In Optimize, admins track adoption with the Lightning Usage app, collect reasons through the Switch to Salesforce Classic feedback form, and nudge users with prompts and welcome mats.[^s3] The **Scheduled Switcher** moves Lightning-enabled users back out of Classic daily or weekly, and the "Hide Option to Switch to Salesforce Classic" permission removes the switch link entirely.[^s3] The last step, "Turn Off Salesforce Classic for Your Org", turns on "Make Lightning Experience your org's only experience", after which users land in Lightning and cannot switch back.[^s3]

## Limits and gotchas

The most recent standalone transition guide is the Spring '24 edition, so screenshots and edition notes in it can lag the current Setup UI; check details in your own org.[^s1] Most Visualforce pages work unchanged, so Salesforce advises testing a page in Lightning before converting it; adding `lightningStylesheets="true"` to the `apex:page` tag is the manual styling route.[^s1] Preview is not a sandbox: in the earlier Migration Assistant, Salesforce noted that changes made during preview are real and show up in Classic too.[^s6] Everyone with Lightning access sees the switcher, and each switch resets that user's default interface, so without the Scheduled Switcher or the hide permission, users can drift back to Classic.[^s1][^s5]

## When to use it (and when not)

Use it for any org that still has Classic users or Classic-era customizations such as JavaScript buttons: it sequences the readiness work, the conversion tooling and the final cut-over.[^s4] Salesforce's 60-day plan spends roughly the first two weeks in Discover running the Readiness Check, then moves through Roll Out to Optimize, and suggests removing the switcher about 60 days after go-live.[^s5] For ongoing page performance and adoption after the move, the Lightning Usage app and Salesforce Optimizer are the better instruments; the assistant is a migration checklist, not a monitoring tool.[^s3]

## Connections

The assistant is part of **Lightning Experience** and is the exit path from **Salesforce Classic**.[^s1] It links out to the **Lightning Usage App** and **Salesforce Optimizer** in its Optimize phase.[^s3][^s4] Its Configuration Converter handles **Visualforce** pages and JavaScript buttons.[^s1] Access is rolled out through **permission sets** that grant the Lightning Experience User permission.[^s2] Its Change Management Hub and adoption prompts tie it to **change management and adoption** practice and to **in-app guidance**.[^s2][^s3]

## Sources

[^s1]: Salesforce, "How to Transition to Lightning Experience" (Spring '24). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/lex.pdf (accessed 2026-12-05)
[^s2]: Trailhead, "Prepare for the Transition to Lightning Experience". https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_educating (accessed 2026-12-05)
[^s3]: Trailhead, "Drive Lightning Experience Adoption". https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_enabling (accessed 2026-12-05)
[^s4]: Salesforce Admins, "The One-Stop Shop for Your Lightning Experience Transition" (2019). https://admin.salesforce.com/blog/2019/the-one-stop-shop-for-your-lightning-experience-transition (accessed 2026-12-05)
[^s5]: Salesforce Admins, "Make the Move to Lightning Experience in 60 Days" (2019). https://admin.salesforce.com/make-the-move-to-lightning-experience-in-60-days (accessed 2026-12-05)
[^s6]: Salesforce Admins, "Redesigned Lightning Experience Migration Assistant in Summer '17". https://admin.salesforce.com/redesigned-lightning-migration-assistant-summer-17 (accessed 2026-12-05)
