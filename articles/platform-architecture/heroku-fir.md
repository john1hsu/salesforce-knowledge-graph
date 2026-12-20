---
id: kt:heroku-fir
type: Feature
title: Heroku Fir
aliases: [Fir generation, Fir Private Spaces, Heroku Fir generation]
domain: platform-architecture
summary: >-
  Heroku's next-generation platform, built on Kubernetes, OCI images, Cloud Native Buildpacks and OpenTelemetry and
  offered as Fir Private Spaces; generally available since April 2025 and recommended for new apps, while the older
  Cedar generation still runs the Common Runtime and Cedar Private Spaces.
release: "Winter '27"
status: current
broader: [kt:heroku]
related: [kt:twelve-factor-app, kt:heroku-architect-certification, kt:application-containers]
relations:
  - {predicate: partOf, object: kt:heroku}
  - {predicate: dependsOn, object: kt:kubernetes}
  - {predicate: integratesWith, object: kt:opentelemetry}
  - {predicate: dependsOn, object: kt:cloud-native-buildpacks}
sources:
  - id: s1
    title: "Heroku Generations"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/generations
    type: official-docs
    accessed: 2026-12-20
  - id: s2
    title: "Fir: Heroku's next generation platform is now generally available"
    publisher: Heroku Dev Center changelog (Salesforce)
    url: https://devcenter.heroku.com/changelog-items/3188
    type: official-docs
    accessed: 2026-12-20
  - id: s3
    title: "Heroku Fir: Dive into the New Platform Capabilities"
    publisher: Heroku Blog (Salesforce)
    url: https://www.heroku.com/blog/heroku-fir-generally-available-new-platform-capabilities/
    type: official-blog
    accessed: 2026-12-20
  - id: s4
    title: "Planting New Platform Roots in Cloud Native with Fir"
    publisher: Heroku Blog (Salesforce)
    url: https://www.heroku.com/blog/planting-new-platform-roots-cloud-native-fir/
    type: official-blog
    accessed: 2026-12-20
  - id: s5
    title: "heroku run is now available for Fir-generation apps"
    publisher: Heroku Dev Center changelog (Salesforce)
    url: https://devcenter.heroku.com/changelog-items/3322
    type: official-docs
    accessed: 2026-12-20
created: 2026-12-20
---

# Heroku Fir

Heroku Fir is the newest generation of the Heroku platform. Heroku now runs two generations side by side: Cedar, the original stack that powers both the Common Runtime and Cedar Private Spaces, and Fir, which is offered only as Fir Private Spaces.[^s1] Fir was announced as a Private Spaces pilot in December 2024 and became generally available on 14 April 2025, deployable from the Heroku Dashboard or CLI.[^s4][^s2] Heroku's guidance is that Cedar remains a dependable choice, but it recommends Fir for new applications and for projects under active development.[^s1]

## How it works

Fir rebuilds Heroku on open, cloud-native standards: Kubernetes for orchestration, OCI container images, Cloud Native Buildpacks (CNB) for builds and OpenTelemetry for telemetry.[^s4][^s1] Kubernetes is hidden from developers; it is what lets Heroku offer more dyno types and far larger spaces than Cedar.[^s4] The Dev Center lists Fir as running on AWS services, including EKS, Intel/AMD and Graviton instances, and Global Accelerator.[^s1]

The developer workflow stays familiar. A `git push heroku main` still triggers a build, but the build now runs through CNB and produces an OCI image, and builds run inside the space.[^s3][^s1] Fir also brings a wider range of dyno sizes, from `dyno-1c-0.5gb` up to `dyno-16c-128gb`, grouped into Classic, General Purpose, Compute and Memory families.[^s3] Spaces can hold more than 500 dynos, and Graviton (ARM64) dynos are available alongside the default x86_64.[^s1]

Telemetry is built in. Every Fir app emits OpenTelemetry traces, metrics and logs, which feed Heroku Metrics and can be extended with upstream OTel SDKs; `heroku telemetry:add` sends that data to a drain at app or space level.[^s3][^s1] Telemetry and builds stay in the space's region, which helps with data residency.[^s3]

## Limits and gotchas

The generations page is the authoritative list of what Fir does and doesn't do yet. Key gaps and changes an architect should check before choosing Fir:[^s1]

- Only CNB builds work: classic Cedar buildpacks and Docker builds from `heroku.yml` are unsupported, so apps should move to the `cnb` stack first.[^s1]
- Syslog log drains are not available; Fir uses OpenTelemetry drains instead, and third-party add-on logs are not yet shown.[^s1]
- Not yet on Fir: dyno autoscaling, Heroku CI, internal routing, VPC peering, VPN connections and Shield compliance.[^s1]
- Networking defaults to IPv6 inside Private Spaces, so apps should listen on `::` or a dual-stack address.[^s1]
- A space can't mix x86_64 and ARM apps; spaces created after 21 August 2026 default to x86_64, with ARM on request.[^s1]
- Fir isn't certified for compliance programs until auditor reports arrive, although Cedar's SOC certifications are planned.[^s1]

One-off dynos arrived later: `heroku run` became available for Fir apps on 8 September 2025. The default size is `dyno-1c-0.5gb` and an SSH key is required. You must connect within 120 seconds, and the session times out after 15 minutes of inactivity, against an hour for most Cedar one-off dynos.[^s5]

## When to use it (and when not)

Fir suits new, container-minded workloads that need large spaces, ARM or bigger dynos, IPv6, or vendor-neutral observability through OpenTelemetry.[^s1][^s3] Cedar is still the right answer when a design depends on the Common Runtime, Shield-level compliance, VPC peering or VPN, Heroku CI, autoscaling or Docker-based builds, because those are Cedar-only today.[^s1] When Fir went GA, Heroku's roadmap named Heroku AppLink for Salesforce, AWS PrivateLink and Transit Gateway exposure, multi-tenant Fir, and SBOM with signed build provenance as next steps. Check the generations page before relying on any of them.[^s3][^s1]

## Connections

Fir is **part of Heroku** and is its newest runtime generation, so it sits under the Heroku product node.[^s1] It **depends on Kubernetes** for orchestration and on **Cloud Native Buildpacks** for builds, and it **integrates with OpenTelemetry** as its native telemetry format.[^s4][^s3] Those choices carry forward the **Twelve-Factor App** practices and the **application containers** model that Heroku has long promoted, now packaged as OCI images.[^s4] The Cedar-versus-Fir choice is a core design decision for candidates of the **Heroku Architect certification**.[^s1]

## Sources
[^s1]: Heroku Dev Center, "Heroku Generations". https://devcenter.heroku.com/articles/generations (accessed 2026-12-20)
[^s2]: Heroku Dev Center changelog, "Fir: Heroku's next generation platform is now generally available". https://devcenter.heroku.com/changelog-items/3188 (accessed 2026-12-20)
[^s3]: Heroku Blog, "Heroku Fir: Dive into the New Platform Capabilities". https://www.heroku.com/blog/heroku-fir-generally-available-new-platform-capabilities/ (accessed 2026-12-20)
[^s4]: Heroku Blog, "Planting New Platform Roots in Cloud Native with Fir". https://www.heroku.com/blog/planting-new-platform-roots-cloud-native-fir/ (accessed 2026-12-20)
[^s5]: Heroku Dev Center changelog, "heroku run is now available for Fir-generation apps". https://devcenter.heroku.com/changelog-items/3322 (accessed 2026-12-20)
