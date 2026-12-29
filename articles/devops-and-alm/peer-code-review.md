---
id: kt:peer-code-review
type: Pattern
title: Peer Code Review
aliases: [code review, Salesforce code review, pull request review, developer peer review]
domain: devops-and-alm
summary: >-
  The practice of having another developer, lead or architect check a Salesforce change, usually in a pull request,
  against a shared checklist after automated static analysis has run and before the change is promoted.
release: "Winter '27"
status: concept
broader: [kt:application-lifecycle-management]
related: [kt:branching-strategy, kt:continuous-integration-for-salesforce, kt:pull-request-validation-builds, kt:pipeline-quality-gates, kt:secure-coding, kt:apex-testing]
relations:
  - {predicate: dependsOn, object: kt:version-control-for-salesforce}
  - {predicate: configuredVia, object: kt:devops-center}
  - {predicate: integratesWith, object: kt:code-analyzer}
  - {predicate: mitigates, object: kt:soql-and-dml-inside-loops}
sources:
  - id: s1
    title: "Drive Consistency and Grow Developer Skills with a Developer Best Practices Checklist"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/01/drive-consistency-and-grow-developer-skills-with-a-developer-best-practices-checklist
    type: official-blog
    accessed: 2026-12-29
  - id: s2
    title: "Improve Your Apex Code (Success Cloud Coding Conventions)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/success-cloud-coding-conventions/improve-your-apex-code-sc
    type: official-learning
    accessed: 2026-12-29
  - id: s3
    title: "CI/CD Integration with Code Analyzer"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/ci-cd.html
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "DevOps Center for Hybrid Teams"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/09/devops-center-for-hybrid-teams
    type: official-blog
    accessed: 2026-12-29
  - id: s5
    title: "devops review create (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_devops_review_create.html
    type: official-docs
    accessed: 2026-12-29
created: 2026-12-29
---

# Peer Code Review

Peer code review is the step in a Salesforce delivery process where someone other than the author reads a change
before it moves toward production. Salesforce's own developer checklist names developers, technical or development
leads and technical architects as reviewers, and suggests authors also use the same list to review their own work
when they finish.[^s1] The checklist can double as a peer sign-off or approval step in version control before commits
reach a release branch.[^s1]

## How it works

A typical flow on the platform starts with source in Git. In DevOps Center, a developer commits to a work item's
feature branch, opens a GitHub pull request from the work item, and the work item moves to an "In Review" status; the
pull request targets the branch of the first pipeline stage.[^s4] A teammate reviews and approves it, after which the
change can be marked Ready to Promote; who promotes it, the release manager or the developer, depends on the team's
governance.[^s4] The same pull request can be opened from the command line: `sf devops review create` creates a pull
request for a work item branch through the DevOps Center API, using version-control credentials stored in the org, for
GitHub and Bitbucket.[^s5]

Salesforce recommends running static analysis before a human looks at the code, so reviewers spend their time on
design rather than on issues a tool can catch.[^s1] Salesforce Code Analyzer fits here: the `code-analyzer run`
command can be called from CI whenever code changes, and a `--severity-threshold` makes it exit with an error when
violations reach a chosen severity, which lets a pipeline block a merge.[^s3] For GitHub, Salesforce provides the
`run-code-analyzer` action (v2 uses Code Analyzer v5), and the docs note it can be used when promoting changes in
DevOps Center.[^s3]

## What reviewers check

Salesforce's checklist and Trailhead's coding conventions give reviewers concrete items:

- **Bulk-safe code.** No SOQL or DML inside loops, selective queries, null checks and relationship queries to cut query count.[^s1][^s2]
- **Trigger structure.** One trigger per object, no logic in the trigger body, work moved to handler classes, and recursion prevention.[^s1][^s2]
- **No hard-coding.** IDs, names and picklist values come from custom labels, custom settings or custom metadata instead of literals.[^s1][^s2]
- **Security.** Classes declare a sharing keyword, permissions are checked before DML, and injection and XSS risks are handled.[^s1][^s2]
- **Tests.** The checklist sets a 90% coverage goal as a buffer over the 75% deployment minimum, and asks for bulk tests and assertions.[^s1]
- **Readability.** Header comments state purpose and related stories, and class and test names show what each class does.[^s1]

Trailhead also suggests asking whether the logic should be Apex at all, since before-save and after-save flows handle
many simple record updates declaratively.[^s2]

## Gotchas

When code can't be refactored to meet a checklist item, Salesforce's guidance is to record the reason and get an
architect's sign-off on the exception, rather than letting it pass silently.[^s1] Code below the 90% coverage goal
needs its explanation in the class header and extra sign-off.[^s1] To show the practice is worth its cost, the
checklist suggests tracking review hours, defect counts and severity, and org performance before and after adoption.[^s1]
DevOps Center's pipeline validate commands were still beta when the hybrid-teams post was written, so check their
status before relying on them as a review gate.[^s4]

## When to use it

Peer review suits teams that keep metadata in version control and move it through a pipeline, because the pull request
gives reviewers a single, recorded place to approve each change before promotion.[^s4] It complements, rather than
replaces, automated scanning and test runs: tools catch rule violations, while reviewers judge design, naming and
whether declarative tools would have done the job.[^s1][^s2]

## Connections

Peer review is part of `kt:application-lifecycle-management` and **depends on** `kt:version-control-for-salesforce`,
since the pull request is the unit of review.[^s4] It is **configured via** `kt:devops-center`, whose work items open
and track pull requests, and it sits inside the team's `kt:branching-strategy`.[^s4][^s5] It **integrates with**
`kt:code-analyzer`, which runs first in `kt:continuous-integration-for-salesforce`, `kt:pull-request-validation-builds`
and `kt:pipeline-quality-gates`.[^s3] Reviewers apply `kt:secure-coding` and `kt:apex-testing` standards, and the
practice **mitigates** anti-patterns such as `kt:soql-and-dml-inside-loops`.[^s1][^s2]

## Sources

[^s1]: Salesforce Developers Blog, "Drive Consistency and Grow Developer Skills with a Developer Best Practices Checklist". https://developer.salesforce.com/blogs/2022/01/drive-consistency-and-grow-developer-skills-with-a-developer-best-practices-checklist (accessed 2026-12-29)
[^s2]: Trailhead, "Improve Your Apex Code (Success Cloud Coding Conventions)". https://trailhead.salesforce.com/content/learn/modules/success-cloud-coding-conventions/improve-your-apex-code-sc (accessed 2026-12-29)
[^s3]: Salesforce Developers, "CI/CD Integration with Code Analyzer". https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/ci-cd.html (accessed 2026-12-29)
[^s4]: Salesforce Developers Blog, "DevOps Center for Hybrid Teams". https://developer.salesforce.com/blogs/2024/09/devops-center-for-hybrid-teams (accessed 2026-12-29)
[^s5]: Salesforce Developers, "devops review create (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_devops_review_create.html (accessed 2026-12-29)
