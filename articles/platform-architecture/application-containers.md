---
id: kt:application-containers
type: ExternalConcept
title: Application Containers
aliases: [containers, Linux containers, OCI containers, containerization]
domain: platform-architecture
summary: >-
  A form of operating-system virtualization combined with application packaging that runs software as isolated,
  portable units; in the Salesforce ecosystem containers are the unit of compute behind Heroku dynos and
  Kubernetes-based runtimes, standardized by the Open Container Initiative.
release: "Winter '27"
status: concept
broader: [kt:cloud-computing]
related: [kt:kubernetes, kt:platform-as-a-service, kt:infrastructure-as-a-service, kt:distributed-computing]
relations:
  - {predicate: consumedBy, object: kt:heroku}
  - {predicate: consumedBy, object: kt:kubernetes}
sources:
  - id: s1
    title: "Application Container Security Guide (NIST SP 800-190)"
    publisher: National Institute of Standards and Technology
    url: https://csrc.nist.gov/pubs/sp/800/190/final
    type: standards-body
    accessed: 2026-12-08
  - id: s2
    title: "About the Open Container Initiative"
    publisher: Open Container Initiative (Linux Foundation)
    url: https://opencontainers.org/about/overview/
    type: standards-body
    accessed: 2026-12-08
  - id: s3
    title: "Dynos (the Heroku Platform)"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/dynos
    type: official-docs
    accessed: 2026-12-08
  - id: s4
    title: "Understanding Heroku Dynos and Ecosystem (Heroku Enterprise Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/es/content/learn/modules/heroku_enterprise_baiscs/under_the_hood
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# Application Containers

An **application container** packages an application together with what it needs to run and executes it in an isolated slice of a shared operating system. NIST's *Application Container Security Guide* (SP 800-190, September 2017) defines containers as operating-system virtualization combined with application software packaging, a pairing that makes software portable, reusable and easy to automate.[^s1] The guide, written by Murugiah Souppaya, John Morello and Karen Scarfone, exists because that packaging model brings its own security concerns, and it sets out recommendations for addressing them.[^s1]

For Salesforce practitioners containers are not configured inside an org. They matter one layer down: Heroku runs every app process in a Linux container, and Kubernetes-based runtimes in the wider ecosystem schedule containers as their basic workload unit.[^s3][^s4]

## How it works

Rather than booting a full guest operating system per workload, a container runtime isolates processes that share the host's operating system, which is the "operating system virtualization" half of NIST's definition.[^s1] The other half is packaging: an image bundles the application and its dependencies so the same artifact runs the same way across environments.[^s1]

Portability depends on common formats. The **Open Container Initiative (OCI)**, a lightweight open-governance project under the Linux Foundation, was launched on June 22, 2015 by Docker, CoreOS and other container vendors to create open industry standards for container formats and runtimes.[^s2] It maintains three specifications:[^s2]

- The **Runtime Specification** describes how a runtime executes an unpacked container bundle.[^s2]
- The **Image Specification** describes how container images are built and laid out.[^s2]
- The **Distribution Specification**, which reached v1.0 in May 2020, describes how images are pushed to and pulled from registries.[^s2]

Docker donated its container format and its runtime, **runC**, to seed the effort, and the OCI now hosts the runC project.[^s2]

## Containers on Heroku

A Heroku **dyno** is a lightweight, Heroku-managed Linux container that runs a single user-specified command; web, worker and one-off dynos are the three configurations.[^s3] Heroku says all dynos are strongly isolated from one another through OS containerization with its own hardening, and some dyno tiers add dedicated compute or networking.[^s3] Trailhead describes dynos the same way, as managed runtime containers on a Linux base that keep each app's code and configuration apart from other apps and from other instances of the same app.[^s4]

Several practical gotchas follow from the container model, all verified against the Dev Center page this run:[^s3]

- **Ephemeral filesystem.** Each dyno starts from a fresh copy of the most recent deploy, and anything written to local disk is lost when the dyno stops or restarts.[^s3]
- **Managed lifecycle.** A dyno manager keeps dynos running and restarts them automatically; the Common Runtime has one per region, while each Private Space gets its own.[^s3]
- **Docker images.** Apps can deploy Docker images on the Common Runtime, but they must rebuild their images themselves to pick up base-image updates.[^s3]
- **Generations.** Fir, Heroku's next platform generation, offers x86 and ARM dynos, while the Cedar generation is x86-only.[^s3]

With buildpacks, Heroku turns pushed source code into a runnable app (official buildpacks cover Ruby, Python, Java, Clojure, Node.js, Scala, Go and PHP), then downloads and expands that build onto each dyno as the app scales.[^s4]

## When it matters (and when not)

Containers matter when an architect picks where custom code runs off-platform. On Heroku, the platform manages the containers and the developer supplies code or an image, so state has to live in an attached database or add-on rather than on dyno disk.[^s3][^s4] Running containers yourself gives full control over the image and runtime but makes you responsible for patching base images and for the security concerns NIST catalogues.[^s1][^s3]

## Connections

Application containers sit under **cloud computing** as a virtualization and packaging technique standardized by the OCI.[^s1][^s2] They are consumed by **Heroku**, whose dynos are Linux containers, and by **Kubernetes**, the orchestrator that schedules them across clusters.[^s3] They sit between **infrastructure-as-a-service** and **platform-as-a-service**: on Heroku the provider manages the containers and their lifecycle, while the developer supplies code through buildpacks or an image.[^s3][^s4] Running many isolated, replicated containers is also a concrete form of **distributed computing**, which is why dyno state must not depend on local disk.[^s3]

## Sources

[^s1]: NIST, "Application Container Security Guide" (SP 800-190, 2017). https://csrc.nist.gov/pubs/sp/800/190/final (accessed 2026-12-08)
[^s2]: Open Container Initiative, "About the Open Container Initiative". https://opencontainers.org/about/overview/ (accessed 2026-12-08)
[^s3]: Heroku Dev Center, "Dynos (the Heroku Platform)" (updated 2026-08-21). https://devcenter.heroku.com/articles/dynos (accessed 2026-12-08)
[^s4]: Trailhead, "Understanding Heroku Dynos and Ecosystem" (Heroku Enterprise Basics). https://trailhead.salesforce.com/es/content/learn/modules/heroku_enterprise_baiscs/under_the_hood (accessed 2026-12-08)
