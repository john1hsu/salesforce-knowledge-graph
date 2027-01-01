---
id: kt:post-deployment-smoke-testing
type: Pattern
title: Post-Deployment Smoke Testing
aliases: [smoke test, smoke testing, post-deployment verification, production sanity check, deployment smoke test, post-release verification]
domain: devops-and-alm
summary: >-
  A short, scripted check of the most critical functions of a Salesforce org, run right after a deployment lands in
  an environment (above all production), to confirm the release arrived intact and the org still works before
  users depend on it, and to trigger the rollback plan quickly if it does not.
release: "Winter '27"
status: concept
broader: [kt:release-management, kt:testing-strategy]
related: [kt:rollback-plan, kt:deployment-validation-and-quick-deploy, kt:feature-flags, kt:pipeline-quality-gates, kt:hypercare, kt:devops-testing]
relations:
  - {predicate: partOf, object: kt:pre-and-post-deployment-steps}
  - {predicate: contrastsWith, object: kt:user-acceptance-testing}
  - {predicate: contrastsWith, object: kt:scale-test}
sources:
  - id: s1
    title: "Effective Strategies for Testing and Deploying Changes (Org Development Model)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/org-development-model/test-and-deploy-changes
    type: official-learning
    accessed: 2027-01-01
  - id: s2
    title: "Operational Excellence (Well-Architected Framework)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/well-architected/guide/operational-excellence.html
    type: official-docs
    accessed: 2027-01-01
  - id: s3
    title: "Learn About Performance Testing Types (Performance Testing Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/performance-testing-basics/learn-about-performance-testing-types
    type: official-learning
    accessed: 2027-01-01
  - id: s4
    title: "Improve Release Quality with Lifecycle Center Testing"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/devops-center-tests-quick-look/improve-release-quality-with-devops-center-testing
    type: official-learning
    accessed: 2027-01-01
  - id: s5
    title: "Smoke testing in CI/CD pipelines"
    publisher: CircleCI
    url: https://circleci.com/blog/smoke-tests-in-cicd-pipelines
    type: partner
    accessed: 2027-01-01
  - id: s6
    title: "Integrating Smoke Tests into your Continuous Delivery Pipeline"
    publisher: Microsoft Azure DevOps Blog
    url: https://devblogs.microsoft.com/devops/integrating-smoke-tests-into-your-continuous-delivery-pipeline/
    type: partner
    accessed: 2027-01-01
created: 2027-01-01
---

# Post-Deployment Smoke Testing

A post-deployment smoke test is a small set of basic checks that confirm the most critical functions of an application still work once a deployment has landed.[^s5] It is a first pass meant to catch major breakage fast, before longer suites run or users arrive, and it finds deployment and configuration problems that unit and integration tests can miss.[^s5] On Salesforce it is the last gate of a release: after the metadata deploy and the run-list tasks, someone (or a script) opens the target org and proves that the changes are there and the key business paths still work.[^s1]

## How it works on Salesforce

Trailhead's org development model walks a release from sandbox to production: validate the deployment, quick deploy it, then carry out the post-deployment tasks recorded in the deployment run list.[^s1] The final step is to open the production org to confirm the changes are present, a quick sanity check rather than a full test cycle.[^s1] A smoke test formalises that check into a short, repeatable script kept with the run list, so it is run the same way every release.[^s1]

Typical checks follow the pattern used in general CI/CD practice: the application is reachable, key pages render expected content, and core services respond.[^s5][^s6] Microsoft's pipeline example runs functional smoke tests (code that confirms the app is deployed and working) and automated UI smoke tests (Selenium scripts) right after each deployment, then posts the results to the release summary.[^s6] For a Salesforce org the equivalent is a handful of checks such as logging in as a representative user, creating and saving a record through the changed page or flow, and confirming that a new permission or field is visible, with Selenium-style UI tests where the team already has them.[^s1]

Smoke tests run in two places: right after deploying to a staging or production environment, and before promoting a build to the next environment.[^s5] The second use overlaps with pipeline quality gates. DevOps Center's testing runs Apex tests, Flow tests and Code Analyzer at review and promotion stages so that teams stop relying on post-deployment fixes or manual sign-off.[^s4] The post-deployment smoke test complements those gates instead of replacing them: gates stop bad changes before production, and the smoke test confirms that what reached production behaves.[^s4][^s5]

## Limits and gotchas

- **Apex tests are not a smoke test.** A production deploy already runs local tests and needs 75% coverage of deployed code, but that proves the code compiles and passes its assertions, not that the org's pages, permissions and integrations work for users.[^s1]
- **Keep it minimal and fast.** The value is quick feedback; a smoke test that grows into a regression suite delays the go or no-go decision it exists to inform.[^s5]
- **Rollback is a redeploy.** Production deployments are all-or-nothing because `rollbackOnError` must be true there, so a deploy either lands whole or not at all.[^s2] A failed smoke test therefore means the whole change is live, so it should lead straight into the rollback plan, for example switching off a feature flag instead of deploying new code.[^s2]
- **"Smoke" also names a load test.** Trailhead's performance module uses smoke testing for the lightest load test: a minimum workload that confirms the baseline before heavier load, stress or spike runs.[^s3] Say which one is meant when writing a test plan.[^s3]
- **Data side effects.** A smoke test in production creates real records; plan test accounts and clean-up in the run list, alongside other post-deployment tasks such as permission changes.[^s1]

## When to use it (and when not)

Run a smoke test after every production deployment and after each deployment to a staging org that mirrors production.[^s1][^s5] It pairs with release techniques described in the Well-Architected Framework: blue-green setups keep the old environment as an instant rollback target, canary releases watch error rates and user behaviour before full rollout, and feature flags allow rollback by switching a flag instead of redeploying code.[^s2] A smoke test is the quick signal that decides whether those fallbacks are needed.[^s2] It does not replace user acceptance testing, which checks that the change meets business needs, or performance testing, which checks behaviour under load.[^s1][^s3] Teams should also keep monitoring application health from the user's point of view after the smoke test passes.[^s2]

## Connections

Post-deployment smoke testing is **part of** `kt:pre-and-post-deployment-steps`, the run list of manual and scripted tasks around a deployment, and sits under `kt:release-management` and `kt:testing-strategy`.[^s1] It comes after `kt:deployment-validation-and-quick-deploy`, which proves the package deploys and its tests pass, and it feeds the go or no-go call that triggers the `kt:rollback-plan`.[^s1][^s2] It **contrasts with** `kt:user-acceptance-testing` (business sign-off done before release) and with `kt:scale-test` and other load tests, whose own "smoke" level means minimum load.[^s1][^s3] It complements `kt:pipeline-quality-gates` and `kt:devops-testing`, which catch problems before promotion, and `kt:feature-flags`, which give a faster rollback path.[^s2][^s4] Problems it misses are left to user-perspective monitoring in the weeks after go-live, the `kt:hypercare` period.[^s2]

## Sources

[^s1]: Trailhead, "Effective Strategies for Testing and Deploying Changes (Org Development Model)". https://trailhead.salesforce.com/content/learn/modules/org-development-model/test-and-deploy-changes (accessed 2027-01-01)
[^s2]: Salesforce Architects, "Operational Excellence (Well-Architected Framework)". https://architect.salesforce.com/docs/architect/well-architected/guide/operational-excellence.html (accessed 2027-01-01)
[^s3]: Trailhead, "Learn About Performance Testing Types (Performance Testing Basics)". https://trailhead.salesforce.com/content/learn/modules/performance-testing-basics/learn-about-performance-testing-types (accessed 2027-01-01)
[^s4]: Trailhead, "Improve Release Quality with Lifecycle Center Testing". https://trailhead.salesforce.com/content/learn/modules/devops-center-tests-quick-look/improve-release-quality-with-devops-center-testing (accessed 2027-01-01)
[^s5]: CircleCI, "Smoke testing in CI/CD pipelines". https://circleci.com/blog/smoke-tests-in-cicd-pipelines (accessed 2027-01-01)
[^s6]: Microsoft Azure DevOps Blog, "Integrating Smoke Tests into your Continuous Delivery Pipeline". https://devblogs.microsoft.com/devops/integrating-smoke-tests-into-your-continuous-delivery-pipeline/ (accessed 2027-01-01)
