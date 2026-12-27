---
id: kt:pre-and-post-deployment-steps
type: Concept
title: Pre- and Post-Deployment Steps
aliases: [pre-deployment steps, post-deployment steps, manual deployment steps, deployment run list, pre-migration tasks, post-migration tasks]
domain: devops-and-alm
summary: >-
  The manual tasks a Salesforce release needs before and after the metadata deployment itself, such as pausing
  automation, configuring settings the Metadata API can't deploy and granting access, recorded in a run list and
  rehearsed in sandboxes so production go-live is repeatable.
release: "Winter '27"
status: concept
broader: [kt:release-management]
related: [kt:cutover-plan, kt:rollback-plan, kt:deployment-validation-and-quick-deploy, kt:setup-audit-trail, kt:changes-made-directly-in-production, kt:metadata-coverage-report]
relations:
  - {predicate: partOf, object: kt:release-management}
  - {predicate: dependsOn, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:sandbox-types}
sources:
  - id: s1
    title: "Test and Deploy Changes (Org Development Model)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/org-development-model/test-and-deploy-changes
    type: official-learning
    accessed: 2026-12-27
  - id: s2
    title: "Master Metadata API Deployments with Best Practices"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/10/master-metadata-api-deployments-with-best-practices
    type: official-blog
    accessed: 2026-12-27
  - id: s3
    title: "Salesforce1 Enterprise Deployment Strategy"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/developer-relations/2014/12/salesforce1-enterprise-deployment-strategy
    type: official-blog
    accessed: 2026-12-27
  - id: s4
    title: "Unsupported Metadata Types (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-unsupported-types.html
    type: official-docs
    accessed: 2026-12-27
created: 2026-12-27
---

# Pre- and Post-Deployment Steps

Pre- and post-deployment steps are the manual tasks that surround a Salesforce metadata deployment. Pre-deployment steps prepare the target org to receive the change, and post-deployment steps finish provisioning what the deployment tool could not.[^s3] A Salesforce developer relations guide notes that deployments typically can't be completed 100% through the Metadata API or change sets, which is why these steps exist at all.[^s3] Teams record them in a **deployment run list** (also called a deployment plan) next to the manifests, so the same steps run in every environment.[^s1][^s3]

## Why manual steps are needed

Some features have metadata that the Metadata API does not expose. Those types can't be retrieved or deployed through it, and some are also unsupported in source tracking, packaging and change sets.[^s4] The Metadata API Developer Guide says changes to these types must be made by hand in each org, and points to the Metadata Coverage Report as the full list.[^s4] The 2025 Salesforce Developers deployment guide gives the same advice and also recommends checking each type's documentation for special behaviour.[^s2]

Other steps are about safety, not coverage. Large or critical deployments can be disrupted by automation and email firing in the target org while components change.[^s2]

## Typical pre-deployment steps

The Salesforce Developers blog suggests this checklist before a large or critical deployment:[^s2]

- Temporarily turn off email deliverability and selected workflow rules, validation rules or processes that the deployment or data load could trigger.[^s2]
- Tell users about the deployment window so they expect downtime or changed behaviour.[^s2]
- Review the Setup Audit Trail in the target org for manual changes that could conflict with the incoming metadata.[^s2]
- Back up metadata and data first, so the release can be reversed if something goes wrong.[^s2]

The older enterprise deployment guide adds release-control steps around these: get approvals, open a change window, freeze other changes, lock users out and validate in production with all tests before the real deployment.[^s3]

## Typical post-deployment steps

After the deployment, the same blog recommends re-running Apex and manual tests, turning disabled automation back on, and watching the org and debug logs for errors.[^s2] The enterprise guide lists further tasks: provision items the Metadata API does not support, compare metadata between the source environment and production, load reference data, smoke test, tag the release in version control, then unlock users and announce completion.[^s3]

The Trailhead org development model shows the run list in practice. Its table has a stage (pre or post), the component, notes and the exact steps. In the example, nothing is needed before deployment. After the quick deploy, an admin must grant the Sales profile read access to a new custom object and field in Setup.[^s1]

## Rehearse before production

A run list is only reliable if it has been tested. Trailhead's example walks the same `package.xml` and commands through a Developer Pro sandbox, a Partial Copy sandbox for user acceptance testing, and a Full sandbox for validation and quick deploy. Only then does it validate and quick deploy to production and work through the post-deployment tasks.[^s1] The enterprise guide calls for mock deployments into a staging org that matches production, refreshed if needed, with the pre- and post-steps repeated each time.[^s3] The 2025 blog likewise recommends practice deployments in sandboxes and Full sandboxes for realistic tests.[^s2]

## Gotchas

- Check the Metadata Coverage Report and the per-type docs when writing the list, since support differs between Metadata API, source tracking, packaging and change sets.[^s2][^s4]
- Plan the order. Deploy objects before the profiles or permission sets that grant access to their fields.[^s2]
- A quick deploy is only possible for 10 days after validation, and only if no other deployment or major org change happens in between. Time pre-deployment tasks so they don't invalidate it.[^s1]
- Developers should write steps as they build, not at release time. In the enterprise guide, developers write the plan and the environment manager runs it.[^s3]
- Manual steps can be scripted with UI automation tools such as Selenium to make them repeatable.[^s3]

## Connections

Pre- and post-deployment steps are **part of** `kt:release-management`: they are the hands-on work of each release.[^s1] They sit inside the `kt:cutover-plan` runbook at go-live and feed the `kt:rollback-plan`, since disabled automation and backups taken beforehand shape how a release is reversed.[^s2][^s3] They follow on from `kt:deployment-validation-and-quick-deploy`, because post-deployment tasks run after the quick deploy.[^s1] They **depend on** the `kt:metadata-api`, whose gaps create many of the manual steps, and they cover the gaps that the `kt:metadata-coverage-report` lists.[^s4] Checking the `kt:setup-audit-trail` beforehand catches `kt:changes-made-directly-in-production` that could clash with the release.[^s2] Rehearsal **depends on** `kt:sandbox-types`, especially Partial Copy and Full sandboxes.[^s1]

## Sources

[^s1]: Trailhead, "Test and Deploy Changes" (Org Development Model). https://trailhead.salesforce.com/content/learn/modules/org-development-model/test-and-deploy-changes (accessed 2026-12-27)
[^s2]: Salesforce Developers Blog, "Master Metadata API Deployments with Best Practices" (2025). https://developer.salesforce.com/blogs/2025/10/master-metadata-api-deployments-with-best-practices (accessed 2026-12-27)
[^s3]: Salesforce Developers Blog, "Salesforce1 Enterprise Deployment Strategy" (2014). https://developer.salesforce.com/blogs/developer-relations/2014/12/salesforce1-enterprise-deployment-strategy (accessed 2026-12-27)
[^s4]: Salesforce Developers, "Unsupported Metadata Types" (Metadata API Developer Guide). https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-unsupported-types.html (accessed 2026-12-27)
