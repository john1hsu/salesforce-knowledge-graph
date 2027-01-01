---
id: kt:version-control-for-salesforce
type: Concept
title: Version Control for Salesforce
aliases: [source control, version control system, VCS, Git for Salesforce, source control for Salesforce]
domain: devops-and-alm
summary: >-
  The practice of keeping Salesforce metadata and code in a version control system, usually a Git repository on a host
  such as GitHub, so that the repository rather than any org becomes the shared source of truth for team development.
release: "Winter '27"
status: concept
exam_checked: 2027-01-01
broader: [kt:application-lifecycle-management]
related: [kt:branching-strategy, kt:source-tracking, kt:salesforce-dx]
relations:
  - {predicate: enables, object: kt:continuous-integration-for-salesforce}
  - {predicate: integratesWith, object: kt:devops-center}
  - {predicate: contrastsWith, object: kt:change-sets}
  - {predicate: coveredBy, object: kt:development-lifecycle-and-deployment-architect-certification}
sources:
  - id: s1
    title: "Learn Why Version Control Is Important for Team-Based Development (Git and GitHub Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/learn-why-version-control-is-important-for-team-based-development
    type: official-learning
    accessed: 2026-12-07
  - id: s2
    title: "Learn Where GitHub Fits in the Development Lifecycle (Git and GitHub Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/learn-where-git-hub-fits-in-the-development-lifecycle
    type: official-learning
    accessed: 2026-12-07
  - id: s3
    title: "Learn What's New with Development Lifecycles for Winter '25 (Architect Certification Maintenance)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-architect-certification-maintenance-winter-25/learn-whats-new-with-development-lifecycles-for-winter-25
    type: official-learning
    accessed: 2026-12-07
  - id: s4
    title: "SourceCodeRepository (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_sourcecoderepository.htm
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# Version Control for Salesforce

**Version control** (also called source control) means recording every change to a project's files in a version control system (VCS) so that a team can see who changed what, combine work safely and go back to earlier states. On Salesforce, the files are the metadata and code of an app, and the VCS is almost always Git, with a hosted remote such as GitHub.[^s1][^s2] Salesforce DX makes this the foundation of development: it moves the source of truth from the org to the version control system.[^s2]

## Why orgs alone are not enough

Trailhead illustrates the problem with developers who each push changes into the same sandbox. With no merge step, one person's deployment can silently overwrite another's, and once a sandbox change has been overwritten it cannot be recaptured.[^s1] A VCS solves this by keeping a full history and forcing divergent changes to be merged deliberately rather than by whoever deploys last.[^s1] Git is a distributed system: every collaborator has a complete copy of the repository, including all of its branches and commits, unlike a central system where history lives on one server.[^s1]

## Core concepts

Salesforce's Git training defines a small vocabulary that every DX team uses:[^s2]

- **Repository**: the collection of source files that make up the project.[^s2]
- **Commit**: a snapshot of the project at a point in time.[^s2]
- **Branch**: a line of work; the default branch holds the production-ready version of the code.[^s2]
- **Merge**: typically bringing a feature branch into the default or deployed branch to ship it.[^s2]
- **Tag**: a pointer to a commit, commonly used with semantic versioning to mark releases.[^s2]

A Git host adds collaboration on top. GitHub acts as the remote and as a shared source of truth, with issues for discussion and pull requests, which bundle a set of commits proposed for merging into the default branch.[^s2] Pull requests are where code review and automated test results come together before changes are merged.[^s2] Trailhead sums up the split: Git does the version control, and the host does the collaboration.[^s2]

## How it fits Salesforce tooling

Salesforce has been moving its own release tooling toward a source-control-centric approach that follows DevOps practice.[^s3] DevOps Center stores each project's work in a source control repository; Winter '25 guidance described support for GitHub.com and, in beta, Bitbucket Cloud.[^s3] In the current object model, a repository is a **SourceCodeRepository** record (API version 64.0 and later), which stores the repository name, owner, primary branch and a provider picklist whose values are GITHUB (the default) and BITBUCKET; several projects can reference the same repository record.[^s4]

Outside DevOps Center, the same repository feeds Salesforce CLI deployments and continuous integration jobs: a GitHub-hosted repository can trigger integrations that build, test and deploy the code.[^s1][^s2]

## Gotchas

- **The org is not a backup.** Changes made only in a sandbox can be lost to another deployment, so retrieve them into the repository promptly.[^s1]
- **Check provider support.** DevOps Center's repository provider picklist offers only GitHub and Bitbucket, so confirm the host before choosing a tool.[^s4]
- **Branches need conventions.** Version control gives branches and merges, but the team must still decide how branches map to environments.[^s2]

## When to use it

Any team with more than one person changing an org, or any team that wants automated testing and repeatable releases, should keep its metadata in version control.[^s1][^s2] Moving changes straight from org to org, as in Trailhead's sandbox example, leaves no merge step and no recoverable history, which is the gap a VCS closes.[^s1]

## Connections

Version control is a core practice of **application lifecycle management**. **Salesforce DX** builds on it by treating the repository as the source of truth, and **source tracking** keeps the local project and an org in sync so changes reach the repository.[^s2] A **branching strategy** is the team's convention for using the repository's branches.[^s2] Version control **enables continuous integration**, because pipelines run against commits and pull requests.[^s2] It **integrates with DevOps Center**, whose projects are backed by SourceCodeRepository records,[^s4] and it **contrasts with change sets**, which move changes directly between orgs rather than through a shared, merged history.[^s1]

## Sources

[^s1]: Trailhead, "Learn Why Version Control Is Important for Team-Based Development" (Git and GitHub Basics). https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/learn-why-version-control-is-important-for-team-based-development (accessed 2026-12-07)
[^s2]: Trailhead, "Learn Where GitHub Fits in the Development Lifecycle" (Git and GitHub Basics). https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/learn-where-git-hub-fits-in-the-development-lifecycle (accessed 2026-12-07)
[^s3]: Trailhead, "Learn What's New with Development Lifecycles for Winter '25". https://trailhead.salesforce.com/content/learn/modules/salesforce-architect-certification-maintenance-winter-25/learn-whats-new-with-development-lifecycles-for-winter-25 (accessed 2026-12-07)
[^s4]: Salesforce Developers, "SourceCodeRepository", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_sourcecoderepository.htm (accessed 2026-12-07)
