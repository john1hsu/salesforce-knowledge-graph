---
id: kt:jenkins
type: Tool
title: Jenkins
aliases: [Jenkins CI, Jenkins Pipeline, Jenkinsfile, Jenkins automation server]
domain: devops-and-alm
summary: >-
  An open-source, self-hosted automation server whose Pipeline plugins let teams define build, test and deploy
  stages as code in a Jenkinsfile; Salesforce documents a reference Jenkins pipeline that drives Salesforce CLI to
  test changes in scratch orgs and build package versions.
release: "Winter '27"
status: current
broader: [kt:continuous-integration-for-salesforce]
related: [kt:scratch-orgs, kt:dev-hub, kt:github-actions, kt:version-control-for-salesforce, kt:forceignore-file]
relations:
  - {predicate: dependsOn, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:jwt-bearer-flow}
  - {predicate: integratesWith, object: kt:apex-testing}
  - {predicate: integratesWith, object: kt:unlocked-packages}
  - {predicate: alternativeTo, object: kt:devops-center}
sources:
  - id: s1
    title: "Configure Your Environment for Jenkins (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ci-jenkins-config-env.html
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Jenkinsfile Walkthrough (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ci-jenkins-sample-walkthrough.html
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Sample Jenkinsfile (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ci-jenkins-code.html
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "Pipeline (Jenkins User Handbook)"
    publisher: Jenkins project
    url: https://www.jenkins.io/doc/book/pipeline/
    type: community
    accessed: 2026-12-18
created: 2026-12-18
---

# Jenkins

Jenkins is an open-source automation server that teams run on their own infrastructure to build, test and deploy
software. Its Pipeline feature is a suite of plugins for modelling a continuous delivery pipeline as code, written
in a Groovy-based DSL and saved in a text file called a Jenkinsfile that lives in source control next to the
application.[^s4] For Salesforce teams, Jenkins is one of the CI servers that Salesforce itself documents: the
Salesforce DX Developer Guide ships a sample Jenkinsfile that uses Salesforce CLI to test a project in a scratch
org and then build and install a package version.[^s2][^s3]

## How Jenkins Pipeline works

A pipeline is split into **stages** (distinct groups of work such as build, test and deploy) made of **steps**
(single tasks like running a shell command), and runs on a **node**, the machine or agent that executes it.[^s4]
Jenkins supports two syntaxes. Declarative syntax wraps everything in a `pipeline` block with `agent`, `stages`
and `steps`, and is the easier one to read and write; scripted syntax uses `node` blocks and plain Groovy, with
stages optional.[^s4] Committing the Jenkinsfile gives "pipeline as code": automatic pipelines for every branch and
pull request, code review of the pipeline itself, an audit trail, and a single source of truth.[^s4]

## Setting up Jenkins for Salesforce DX

Salesforce's setup guide has four parts. In the Dev Hub org, create a connected app for the JWT-based
authorization flow, with a private key and digital certificate, and record the app's consumer key.[^s1] On the
Jenkins server, install Salesforce CLI and store the private key as a Jenkins secret file through the Credentials
Binding plugin.[^s1] Then define environment variables for the Dev Hub username, login URL (Salesforce recommends
the My Domain URL), consumer key, credentials ID, package details and Apex test level, such as `RunLocalTests`.[^s1]
The guide also suggests setting `SF_AUTOUPDATE_DISABLE=true`, because CLI auto-updates can interfere with running
jobs.[^s1]

## The sample pipeline

The reference Jenkinsfile uses scripted syntax inside one `node` block. It sets `HOME` to the job workspace so each
job keeps its own CLI auth files, and binds the JWT key file only for the stages that need it.[^s3] The walkthrough
describes these stages, run as a Jenkins Multibranch Pipeline:[^s2]

- Authorize the Dev Hub headlessly with `sf org login jwt`, then create a one-day scratch org from the project's scratch definition file.[^s2]
- Deploy source with `sf project deploy start` (excluding files through `.forceignore`) and run Apex tests with code coverage, output in TAP format.[^s2]
- Delete the test scratch org, create a package version, wait for it to replicate, and install it in a second scratch org for another test run.[^s2]

Each CLI call in the sample waits up to 10 minutes, and the pipeline pauses 5 minutes after creating a package
version.[^s3] A helper runs commands with `sh` on Unix or `bat` on Windows and fails the stage on a non-zero exit
code.[^s3]

## Gotchas

- Delete scratch orgs explicitly at the end of a run; Salesforce notes that scratch orgs expire after a set number of days anyway.[^s2]
- If the Dev Hub is already authorized on the Jenkins machine, the credential and `HOME` wrappers can be skipped, at the cost of a shared login.[^s2]
- Check the sample before copying it: its "Delete Test Scratch Org" stage targets the install org alias rather than the test org.[^s3]

## When to use it (and when not)

Jenkins suits teams that already run it, need self-hosted build agents, or want full control over plugins and
infrastructure.[^s4] The cost is operating the server, its plugins and its credentials yourself.[^s1] Teams whose
code already lives on GitHub often choose a hosted runner such as GitHub Actions instead, and admin-led teams may
prefer DevOps Center, which needs no pipeline code.

## Connections

Jenkins is one concrete tool for `kt:continuous-integration-for-salesforce`. Its Salesforce pipelines depend on
`kt:salesforce-cli` and authorize the `kt:dev-hub` with the `kt:jwt-bearer-flow`, so no person has to log in
during a build.[^s1] They create disposable `kt:scratch-orgs`, run `kt:apex-testing`, respect the
`kt:forceignore-file` and build `kt:unlocked-packages` versions.[^s2] The Jenkinsfile itself is versioned in
`kt:version-control-for-salesforce`.[^s4] `kt:github-actions` and `kt:devops-center` are the main alternatives.

## Sources
[^s1]: Salesforce Developers, "Configure Your Environment for Jenkins". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ci-jenkins-config-env.html (accessed 2026-12-18)
[^s2]: Salesforce Developers, "Jenkinsfile Walkthrough". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ci-jenkins-sample-walkthrough.html (accessed 2026-12-18)
[^s3]: Salesforce Developers, "Sample Jenkinsfile". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ci-jenkins-code.html (accessed 2026-12-18)
[^s4]: Jenkins project, "Pipeline". https://www.jenkins.io/doc/book/pipeline/ (accessed 2026-12-18)
