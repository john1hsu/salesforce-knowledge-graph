---
id: kt:changes-made-directly-in-production
type: AntiPattern
title: Changes Made Directly in Production
aliases: [developing in production, direct production changes, building in production, production hotfixes in Setup, cowboy changes in production]
domain: devops-and-alm
summary: >-
  The anti-pattern of building or editing code and metadata (fields, apps, automation, Apex) straight in the
  production org through Setup instead of developing in a sandbox or scratch org and deploying a tested change.
  It bypasses testing, lets environments drift from production and from source control, and leaves no reviewable
  history beyond the Setup Audit Trail. Routine administrative tasks such as managing users are the accepted exception.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management]
related: [kt:sandbox-types, kt:scratch-orgs, kt:version-control-for-salesforce, kt:setup-audit-trail, kt:change-sets, kt:release-management]
relations:
  - {predicate: causes, object: kt:deployment-failures}
  - {predicate: contrastsWith, object: kt:devops-center}
sources:
  - id: s1
    title: "Choose the Right Salesforce Org for the Right Job"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/05/choose-the-right-salesforce-org-for-the-right-job
    type: official-blog
    accessed: 2026-12-25
  - id: s2
    title: "Keep Your Org in Tip-Top Shape with Deployment Best Practices"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2018/09/keep-your-org-in-tip-top-shape-with-deployment-best-practices
    type: official-blog
    accessed: 2026-12-25
  - id: s3
    title: "Plan for Changes to Your Org (Org Development Model)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/org-development-model/plan-for-changes-to-your-org2
    type: official-learning
    accessed: 2026-12-25
  - id: s4
    title: "SetupAuditTrail (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_setupaudittrail.htm
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Changes Made Directly in Production

Making changes directly in production means creating or editing code and metadata, such as custom fields, tabs,
apps, automation or Apex, in the live production org through Setup, rather than building the change in a separate
environment and deploying it once tested. Salesforce's developer guidance says plainly: "We recommend that you avoid
modifying any code or metadata directly in production."[^s1] An older Salesforce deployment best-practices post makes
the same point, saying development tasks belong outside the production org.[^s2]

## What counts, and what doesn't

Salesforce separates two kinds of work. Administrative tasks such as maintaining email templates, users, permission
sets and profiles are often done in production, and the guidance calls that acceptable. Development tasks such as
adding fields, tabs and apps should happen in a development environment and be promoted from there.[^s2] Some
changes cannot be deployed at all, such as assigning profiles and permission sets to users, so Trailhead recommends
listing those manual pre- and post-deployment steps in the release run list instead of improvising them.[^s3] A change
management process decides which kinds of modification are allowed in production, when, and who makes them.[^s2]

## Why it hurts

- **No safe place to fail.** Changes made in production take effect for users at once. The Salesforce post lists real failure modes: a workflow that loops, a field-type change that alters data irreversibly, and a validation rule that blocks record saves.[^s2]
- **Environment drift.** Production metadata is not synchronized back to development orgs, so they fall out of step with production over time.[^s1] Trailhead names keeping development and test environments in sync, and redeploying change sets after errors caused by environment differences, as typical pain points.[^s3]
- **Source control stops being the truth.** In the org development model, the source repository reflects what the team is delivering, and its revision history shows who changed what.[^s3] A Setup edit made only in production never reaches the repository, so the next deployment from source can silently overwrite it or fail against it.[^s3]
- **Weak audit trail.** The `SetupAuditTrail` object records changes made in the Setup area for at least the last 180 days.[^s4] It shows that a change happened and who made it, but it is no substitute for a reviewed, versioned change history.[^s4]

## Avoiding it

The deployment best-practices post recommends limiting who can develop in production by restricting the Customize
Application permission, limiting programmatic deployment rights to a small number of admins, and being careful with
any Setup change in production.[^s2] It also suggests at least three orgs in the lifecycle: development, staging and
production.[^s2] Build work belongs in a dedicated development environment, with production used only for release
and observation after changes are fully tested and Apex meets code-coverage requirements.[^s1] Scratch orgs support
this source-driven approach: they hold only the metadata deployed to them from source control, and they last up to
30 days, with seven days as the default.[^s1] Teams that adopt the org development model also track changes made
in their development orgs so they know what to move into source control.[^s3]

When an emergency fix truly must be made in production, treat it as a change the repository does not yet know
about. Trailhead's model relies on tracking changes made directly in an org through Setup so the team knows what to
move into source control, which keeps the repository in line with what each org holds.[^s3]

## Connections

This anti-pattern sits under **application lifecycle management**, the discipline it breaks.[^s2] Its remedies are
the environments of the lifecycle: **sandbox types** and **scratch orgs**, where build work belongs,[^s1] and
**version control for Salesforce**, which keeps the source repository as the record of what is delivered.[^s3] It
contrasts with promoting tested changes through tools such as **change sets** or **DevOps Center** under a
**release management** process that decides what may change in production.[^s2] The **Setup Audit Trail** is how
teams detect direct production edits after the fact.[^s4] Drift between orgs is a common cause of **deployment
failures** in later releases.[^s3]

## Sources
[^s1]: Salesforce Developers Blog, "Choose the Right Salesforce Org for the Right Job". https://developer.salesforce.com/blogs/2024/05/choose-the-right-salesforce-org-for-the-right-job (accessed 2026-12-25)
[^s2]: Salesforce Developers Blog, "Keep Your Org in Tip-Top Shape with Deployment Best Practices". https://developer.salesforce.com/blogs/2018/09/keep-your-org-in-tip-top-shape-with-deployment-best-practices (accessed 2026-12-25)
[^s3]: Trailhead, "Plan for Changes to Your Org". https://trailhead.salesforce.com/content/learn/modules/org-development-model/plan-for-changes-to-your-org2 (accessed 2026-12-25)
[^s4]: Salesforce Developers, "SetupAuditTrail". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_setupaudittrail.htm (accessed 2026-12-25)
