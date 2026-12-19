---
id: kt:dora-metrics
type: ExternalConcept
title: DORA Metrics
aliases: [DORA software delivery performance metrics, four key metrics, DORA four keys, DevOps Research and Assessment metrics]
domain: devops-and-alm
summary: >-
  The software delivery performance measures defined by Google Cloud's DORA research program: throughput
  (change lead time, deployment frequency, failed deployment recovery time) and instability (change fail rate,
  deployment rework rate), used by Salesforce teams to baseline and improve their release pipelines.
release: "Winter '27"
status: concept
broader: [kt:application-lifecycle-management, kt:success-metrics-and-kpis]
related: [kt:release-management, kt:continuous-integration-for-salesforce, kt:deployment-validation-and-quick-deploy, kt:devops-testing]
relations:
  - {predicate: consumedBy, object: kt:devops-center}
  - {predicate: contrastsWith, object: kt:dora}
sources:
  - id: s1
    title: "DORA's software delivery performance metrics"
    publisher: DORA (Google Cloud)
    url: https://dora.dev/guides/dora-metrics/
    type: academic
    accessed: 2026-12-19
  - id: s2
    title: "DORA Accelerate State of DevOps 2024 Report"
    publisher: Google Research
    url: https://research.google/pubs/dora-accelerate-state-of-devops-2024-report/
    type: academic
    accessed: 2026-12-19
  - id: s3
    title: "5 Important DevOps Metrics and KPIs to Measure"
    publisher: Salesforce
    url: https://salesforce.com/platform/devops-tools/what-is-devops/metrics
    type: official-blog
    accessed: 2026-12-19
created: 2026-12-19
---

# DORA Metrics

DORA metrics are the measures of software delivery performance published by DORA, a long-running research program run by Google Cloud that studies which capabilities drive software delivery and operations performance.[^s1] The program's annual Accelerate State of DevOps report reached its tenth edition in 2024, drawing on more than a decade of research and responses from over 39,000 professionals.[^s2] Salesforce's own DevOps guidance presents the metrics as the key indicators created by the DevOps Research and Assessment team, and recommends them for measuring Salesforce release pipelines.[^s3]

## The metrics

DORA's guide now describes five metrics, having moved from the original "four keys" to a five-metric model.[^s1] They fall into two groups.

Throughput measures how quickly changes move through the pipeline:[^s1]

- **Change lead time**: time from a change being committed to version control until it is deployed in production.[^s1]
- **Deployment frequency**: the number of deployments in a period, or the time between deployments.[^s1]
- **Failed deployment recovery time**: how long it takes to recover from a deployment that fails and needs immediate intervention.[^s1]

Instability measures how often deployments go wrong:[^s1]

- **Change fail rate**: the share of deployments that need immediate intervention, typically a rollback or hotfix.[^s1]
- **Deployment rework rate**: the share of deployments that are unplanned and happen because of a production incident.[^s1]

Older material, including Salesforce's DevOps metrics page, still lists the four original keys: deployment frequency, lead time for changes, change failure rate and mean time to recovery (MTTR).[^s3] Failed deployment recovery time is the narrower successor to MTTR, scoped to failures caused by a deployment rather than any production outage.[^s1][^s3]

## How to use them

DORA's central finding is that speed and stability are not trade-offs: teams that deploy often also tend to fail less and recover faster.[^s1] The guide treats the metrics as both leading indicators of organizational performance and lagging indicators of delivery practices, and suggests using them to set a baseline, discuss where friction lies and check whether improvements work.[^s1] DORA offers a self-assessment, the Quick Check, for teams without automated data.[^s1]

The guide lists common pitfalls. Turning a metric into a target invites Goodhart's law; a single headline metric hides trade-offs; and comparing unlike teams misleads, because the metrics are meant for one application or service at a time.[^s1] It also warns against siloed ownership, competition between teams, and measuring at the expense of improving.[^s1]

## Applying them on Salesforce

On Salesforce, a "deployment" is usually a metadata deployment or package installation into production, so lead time starts at the commit in the team's source repository and ends when that change is deployed to the production org.[^s3] Salesforce's guidance counts a change as failed when it degrades service or needs remediation, and points to DevOps Center dashboards for tracking change failure rate and recovery time.[^s3] In practice, practices such as validated deployments, automated tests and small, frequent releases improve throughput and stability together, which is the pattern DORA's research predicts.[^s1][^s3]

## Connections

DORA metrics sit under application lifecycle management (kt:application-lifecycle-management) and are a specialised form of success metrics and KPIs (kt:success-metrics-and-kpis), applied to the delivery pipeline rather than to business adoption.[^s1][^s3] They are the yardstick for release management, continuous integration, deployment validation and DevOps testing (kt:release-management, kt:continuous-integration-for-salesforce, kt:deployment-validation-and-quick-deploy, kt:devops-testing), whose purpose is to raise throughput while keeping instability low.[^s1] DevOps Center (kt:devops-center) consumes them in its dashboards.[^s3] The node contrasts with kt:dora, the Digital Operational Resilience Act: the two share an acronym, but that node is a regulation and this one is a set of engineering measures from the DevOps Research and Assessment program.[^s3]

## Sources
[^s1]: DORA (Google Cloud), "DORA's software delivery performance metrics". https://dora.dev/guides/dora-metrics/ (accessed 2026-12-19)
[^s2]: Google Research, "DORA Accelerate State of DevOps 2024 Report". https://research.google/pubs/dora-accelerate-state-of-devops-2024-report/ (accessed 2026-12-19)
[^s3]: Salesforce, "5 Important DevOps Metrics and KPIs to Measure". https://salesforce.com/platform/devops-tools/what-is-devops/metrics (accessed 2026-12-19)
