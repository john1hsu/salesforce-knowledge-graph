---
id: kt:cloud-native-buildpacks
type: ExternalConcept
title: Cloud Native Buildpacks
aliases: [CNB, CNBs, Heroku Cloud Native Buildpacks, buildpacks.io]
domain: platform-architecture
summary: >-
  A CNCF-graduated specification and toolset, created by Pivotal and Heroku in 2018, that turns application source
  code into OCI container images without a Dockerfile; it is the only build system on Heroku Fir and an opt-in
  stack on Heroku Cedar.
release: "Winter '27"
status: concept
broader: [kt:application-containers]
related: [kt:heroku, kt:twelve-factor-app, kt:kubernetes, kt:platform-as-a-service]
relations:
  - {predicate: consumedBy, object: kt:heroku-fir}
  - {predicate: consumedBy, object: kt:heroku}
sources:
  - id: s1
    title: "Buildpacks"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/buildpacks
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "Classic vs. Cloud Native Buildpacks"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter2.assets.heroku.com/articles/classic-vs-cloud-native-buildpacks
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Heroku Cloud Native Buildpacks: Bringing Heroku Magic to Container Images"
    publisher: Heroku Blog (Salesforce)
    url: https://www.heroku.com/blog/heroku-cloud-native-buildpacks
    type: official-blog
    accessed: 2026-12-21
  - id: s4
    title: "CNCF Announces Graduation of Cloud Native Buildpacks"
    publisher: Cloud Native Computing Foundation
    url: https://www.cncf.io/announcements/2026/08/11/cncf-announces-graduation-of-cloud-native-buildpacks/
    type: standards-body
    accessed: 2026-12-21
  - id: s5
    title: "What is a builder?"
    publisher: Cloud Native Buildpacks project (CNCF)
    url: https://buildpacks.io/docs/for-app-developers/concepts/builder/
    type: standards-body
    accessed: 2026-12-21
  - id: s6
    title: "What is a buildpack?"
    publisher: Cloud Native Buildpacks project (CNCF)
    url: https://buildpacks.io/docs/for-app-developers/concepts/buildpack/
    type: standards-body
    accessed: 2026-12-21
created: 2026-12-21
---

# Cloud Native Buildpacks

Cloud Native Buildpacks (CNB) is an open specification and toolset that transforms application source code into a runnable OCI container image, without the developer writing a Dockerfile.[^s5][^s2] Pivotal and Heroku created the project jointly in January 2018, and it joined the Cloud Native Computing Foundation (CNCF) that October.[^s4] CNCF announced the project's graduation on 11 August 2026, citing more than 20 adopters.[^s4] For a Salesforce architect, CNB matters because it is how code is built on Heroku's newest platform generation, Fir.[^s1]

## How it works

A buildpack has two jobs. In the detect step it decides whether it applies to the source (a Python buildpack, for example, looks for its dependency file); in the build step it sets environment variables, downloads dependencies, compiles code and configures the entrypoint.[^s6] A **builder** is itself an OCI image that bundles an ordered set of buildpacks, a build-time base image, the lifecycle binary that runs them and a reference to the runtime base image. It runs detection for every buildpack in order and then the build step for those that passed.[^s5]

On Heroku, a CNB build produces an OCI image rather than the slug that the classic slug compiler creates.[^s1] Heroku's builder is published openly and works locally with the Pack CLI, so a developer with Docker can run a command like `pack build my-app --builder heroku/builder:22` and get the same kind of image off-platform.[^s3][^s1] The `heroku/procfile` buildpack still reads the app's Procfile to declare process types such as `web`.[^s3] Heroku's CNBs cover Ruby, Python, Java, Clojure, Node.js, Scala, Go, PHP and .NET.[^s1]

## Cedar, Fir and classic buildpacks

Fir-generation apps always use CNB, and classic buildpacks cannot run on Fir.[^s2][^s1] Cedar apps default to classic buildpacks but can switch to the `cnb` stack; for any CNB app the stack value is always `cnb`.[^s1] Heroku's comparison table gives CNB the advantage in caching, composability, bill-of-materials output, local reproducibility and OCI image output, and replaces Heroku stack upgrades with CNB **rebase** for base image updates.[^s2] Heroku also cites open standards, off-platform debugging and support for both amd64 and arm64.[^s1]

## Limits and gotchas

- On Heroku, CNB apps cannot see config vars at build time unless the Build Time Config Vars feature is turned on.[^s1]
- Don't put secrets in `project.toml` environment variables; that file is meant for build configuration.[^s1]
- Detection runs on every CNB deploy unless buildpacks are pinned in `project.toml`, whereas classic apps keep the buildpack detected on the first successful build.[^s1]
- The base image comes from the chosen builder and is changed through `project.toml`, not `heroku stacks:set` as on classic Cedar apps.[^s1]

## When to use it (and when not)

Moving a Cedar app to the `cnb` stack is a sensible first step before migrating it to Fir, since Fir accepts only CNB builds.[^s1][^s2] CNB also suits teams that want the same image locally, in CI and on Heroku, or that want image SBOMs and rebasing to patch base layers without a full rebuild.[^s2][^s4] An app that depends on a classic buildpack with no CNB equivalent should stay on classic Cedar until one exists.[^s1]

## Connections

CNB is a way of producing **application containers**, which is why that node is its broader concept: the output is a standard OCI image that any container runtime or **Kubernetes** cluster can run.[^s5][^s4] It is **consumed by Heroku Fir**, where it is the only build path, and by **Heroku** more broadly, whose Cedar generation offers it as the `cnb` stack.[^s1][^s2] Heroku co-created the project, so CNB carries the Heroku **platform-as-a-service** idea of pushing code, not images, and the **Twelve-Factor App** habit of declaring processes in a Procfile.[^s3][^s4]

## Sources
[^s1]: Heroku Dev Center, "Buildpacks". https://devcenter.heroku.com/articles/buildpacks (accessed 2026-12-21)
[^s2]: Heroku Dev Center, "Classic vs. Cloud Native Buildpacks". https://devcenter2.assets.heroku.com/articles/classic-vs-cloud-native-buildpacks (accessed 2026-12-21)
[^s3]: Heroku Blog, "Heroku Cloud Native Buildpacks: Bringing Heroku Magic to Container Images". https://www.heroku.com/blog/heroku-cloud-native-buildpacks (accessed 2026-12-21)
[^s4]: CNCF, "CNCF Announces Graduation of Cloud Native Buildpacks". https://www.cncf.io/announcements/2026/08/11/cncf-announces-graduation-of-cloud-native-buildpacks/ (accessed 2026-12-21)
[^s5]: Cloud Native Buildpacks project, "What is a builder?". https://buildpacks.io/docs/for-app-developers/concepts/builder/ (accessed 2026-12-21)
[^s6]: Cloud Native Buildpacks project, "What is a buildpack?". https://buildpacks.io/docs/for-app-developers/concepts/buildpack/ (accessed 2026-12-21)
