---
id: kt:github-actions
type: Tool
title: GitHub Actions
aliases: [GitHub Actions workflows, GitHub Actions CI, GitHub workflow YAML]
domain: devops-and-alm
summary: >-
  GitHub's built-in automation service, which runs YAML-defined workflows of jobs and steps on runners when repository
  events occur; Salesforce teams use it as a hosted CI server that installs Salesforce CLI, authorizes an org headlessly
  from repository secrets, and validates, tests and scans changes on every pull request.
release: "Winter '27"
status: current
broader: [kt:continuous-integration-for-salesforce]
related: [kt:jenkins, kt:version-control-for-salesforce, kt:scratch-orgs, kt:branching-strategy, kt:apexguru]
relations:
  - {predicate: dependsOn, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:jwt-bearer-flow}
  - {predicate: integratesWith, object: kt:code-analyzer}
  - {predicate: integratesWith, object: kt:apex-testing}
  - {predicate: alternativeTo, object: kt:devops-center}
sources:
  - id: s1
    title: "Authenticate a Salesforce Org for GitHub Actions (Salesforce Code Analyzer)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/authenticate-sforg.html
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Set Up Continuous Integration for Your Salesforce Projects"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/01/set-up-continuous-integration-for-your-salesforce-projects.html
    type: official-blog
    accessed: 2026-12-18
  - id: s3
    title: "About workflows (GitHub Docs)"
    publisher: GitHub
    url: https://docs.github.com/en/enterprise-server@3.13/actions/concepts/workflows-and-actions/about-workflows
    type: community
    accessed: 2026-12-18
  - id: s4
    title: "Workflow syntax for GitHub Actions (GitHub Docs)"
    publisher: GitHub
    url: https://docs.github.com/en/enterprise-server%40latest/actions/reference/workflow-syntax-for-github-actions
    type: community
    accessed: 2026-12-18
created: 2026-12-18
---

# GitHub Actions

GitHub Actions is the automation service built into GitHub. Its unit of work is a **workflow**: a configurable,
automated process that runs one or more jobs, defined in a YAML file committed to the repository's
`.github/workflows` directory.[^s3][^s4] For Salesforce teams whose source already lives on GitHub, it is the most
common hosted alternative to running a CI server such as Jenkins. Salesforce's own Code Analyzer documentation uses
a GitHub Actions workflow as its worked example of scanning code on every pull request.[^s1]

## How a workflow is built

A workflow has three layers. One or more **events** trigger it; one or more **jobs** each run on a **runner**
machine; and each job runs a sequence of **steps**, where a step is either a shell script or a reusable action.[^s3]
Triggers can be repository activity such as a push or pull request, a `repository_dispatch` call from outside
GitHub, a schedule, or a manual run.[^s3] The `on` key lists the events and can narrow them with activity types and
`branches`, `paths` or `tags` filters.[^s4]

Jobs run in parallel by default. The `needs` key makes one job wait for another, and if a needed job fails, the
dependent jobs are skipped unless an `if` condition says otherwise.[^s3][^s4] Each job picks its machine with
`runs-on`, either one label or a list of labels the runner must all carry.[^s4] A step calls a published action
with `uses: owner/repo@ref`, where pinning a version is recommended, or runs commands with `run`.[^s4] Environment
variables can be set for the whole workflow, a job or a step, and the narrower scope wins on a name clash.[^s4]
Sensitive values are stored as repository secrets and read through the `secrets` context, typically passed into a
step as an environment variable.[^s3]

## A Salesforce pipeline on GitHub Actions

Salesforce's guidance for a Salesforce CI build recommends at least two jobs: one that formats, lints and unit-tests
Lightning Web Components with npm scripts, and one that uses Salesforce CLI to deploy to an org and run Apex tests,
with a cleanup step that always runs.[^s2] The same post points to the `ci.yml` in the LWC Recipes sample app as a
GitHub Actions reference implementation.[^s2]

The key design problem is logging in to Salesforce with no human present. The Code Analyzer guide offers two
methods:[^s1]

- **JWT bearer flow**, recommended for enterprise pipelines: store the consumer key, private key, integration-user username and My Domain URL as secrets, then run `sf org login jwt`.[^s1]
- **SFDX auth URL**, for solo developers, prototypes or temporary sandboxes: store one `force://` URL from `sf org display --verbose` and pipe it to `sf org login sfdx-url`.[^s1]

The guide's sample workflow runs on pull requests to `main` and on manual dispatch, on an `ubuntu-latest` runner.
It checks out the code, sets up Java, installs Salesforce CLI and the Code Analyzer plugin with npm, authenticates,
and then calls the `forcedotcom/run-code-analyzer@v2` action, which can include ApexGuru rules.[^s1] The action
returns outputs such as the violation count by severity, which later steps can use to pass or fail the
build.[^s1]

## Limits and gotchas

- GitHub-hosted runners use changing IP addresses, so a JWT login can fail on IP restrictions; relax them for the integration app or use self-hosted runners with static IPs.[^s1]
- The JWT sample writes the private key to a file for the login and deletes it right after; never commit the key itself.[^s1]
- Secrets cannot be referenced directly in an `if:` condition; map them into an environment variable first.[^s4]
- A concurrency group allows at most one running and one pending job, which helps stop two deployments to one org from overlapping.[^s4]
- On GitHub Enterprise Server, GitHub-hosted runners are not supported, so teams there need self-hosted runners.[^s4]

## When to use it (and when not)

GitHub Actions suits teams that already host code on GitHub and want CI without operating a build server: the
workflow file sits beside the Salesforce project and is reviewed like any other change.[^s3][^s2] Teams that need
full control of build infrastructure may prefer a self-hosted server such as Jenkins, and admin-led teams that want
point-and-click change tracking may prefer DevOps Center, which needs no pipeline code.

## Connections

GitHub Actions is one concrete tool for `kt:continuous-integration-for-salesforce`, alongside `kt:jenkins`. Its
Salesforce jobs depend on `kt:salesforce-cli` and usually authorize with the `kt:jwt-bearer-flow`.[^s1] It
integrates with `kt:code-analyzer` (including `kt:apexguru` rules) through the official action, and runs
`kt:apex-testing` in `kt:scratch-orgs` or sandboxes.[^s1][^s2] Workflows trigger on pull requests and branches, so
they follow the team's `kt:branching-strategy` and live in `kt:version-control-for-salesforce`.[^s3]
`kt:devops-center` is the low-code alternative.

## Sources
[^s1]: Salesforce Developers, "Authenticate a Salesforce Org for GitHub Actions". https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/authenticate-sforg.html (accessed 2026-12-18)
[^s2]: Philippe Ozil, Salesforce Developers Blog, "Set Up Continuous Integration for Your Salesforce Projects" (2022-01-20). https://developer.salesforce.com/blogs/2022/01/set-up-continuous-integration-for-your-salesforce-projects.html (accessed 2026-12-18)
[^s3]: GitHub, "About workflows". https://docs.github.com/en/enterprise-server@3.13/actions/concepts/workflows-and-actions/about-workflows (accessed 2026-12-18)
[^s4]: GitHub, "Workflow syntax for GitHub Actions". https://docs.github.com/en/enterprise-server%40latest/actions/reference/workflow-syntax-for-github-actions (accessed 2026-12-18)
