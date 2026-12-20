---
id: kt:twelve-factor-app
type: ExternalConcept
title: Twelve-Factor App
aliases: [Twelve-Factor App methodology, 12-factor app, twelve factor, 12factor]
domain: architecture-practice
summary: >-
  A methodology of twelve practices for building software-as-a-service apps that deploy cleanly to cloud platforms
  and scale without retooling; written at Heroku by co-founder Adam Wiggins, open-sourced in 2024, and the design
  contract that Heroku apps (and Salesforce architects designing on Heroku) are expected to follow.
release: "Winter '27"
status: concept
broader: [kt:cloud-computing]
related: [kt:heroku, kt:heroku-architect-certification, kt:heroku-fir, kt:microservices-architecture, kt:application-containers, kt:environment-strategy]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: consumedBy, object: kt:heroku}
sources:
  - id: s1
    title: "The Twelve-Factor App"
    publisher: 12factor.net (Adam Wiggins)
    url: https://12factor.net/
    type: community
    accessed: 2026-12-20
  - id: s2
    title: "Twelve-Factor App Methodology is now Open Source"
    publisher: 12factor.net blog (Yehuda Katz)
    url: https://12factor.net/blog/open-source-announcement
    type: community
    accessed: 2026-12-20
  - id: s3
    title: "Heroku Open Sources the Twelve-Factor App Definition"
    publisher: Heroku Blog (Salesforce)
    url: https://www.heroku.com/blog/heroku-open-sources-twelve-factor-app-definition/
    type: official-blog
    accessed: 2026-12-20
  - id: s4
    title: "Architecting Applications for Heroku"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/architecting-apps
    type: official-docs
    accessed: 2026-12-20
  - id: s5
    title: "Configure Your App (Introduction to Node.js on Heroku)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/introduction-to-nodejs-on-heroku/configure-your-app
    type: official-learning
    accessed: 2026-12-20
created: 2026-12-20
---

# Twelve-Factor App

The Twelve-Factor App is a methodology for building software-as-a-service applications. It asks for declarative setup, a clean contract with the operating system, deployment to modern cloud platforms, minimal divergence between development and production, and the ability to scale up without major changes to tooling or architecture.[^s1] Heroku co-founder Adam Wiggins wrote it, and the canonical text at 12factor.net was last revised in 2017.[^s1][^s4] It is not a Salesforce feature, but it is the design contract behind Heroku, so a Salesforce architect who places custom services on Heroku applies it directly.[^s4]

## The twelve factors

The methodology names twelve practices:[^s1]

- **I. Codebase:** one codebase in revision control, deployed many times (dev, staging, production).[^s1]
- **II. Dependencies:** declare dependencies explicitly and isolate them from the host system.[^s1]
- **III. Config:** keep anything that varies between deploys in environment variables, not in code.[^s1]
- **IV. Backing services:** treat databases, queues and caches as attached resources that can be swapped.[^s1]
- **V. Build, release, run:** keep the build, release and run stages strictly separate.[^s1]
- **VI. Processes:** run the app as one or more stateless processes; persistent state lives in backing services.[^s1]
- **VII. Port binding:** the app exports its services by binding to a port.[^s1]
- **VIII. Concurrency:** scale out by running more processes of each type.[^s1]
- **IX. Disposability:** start fast and shut down gracefully, so processes can come and go.[^s1]
- **X. Dev/prod parity:** keep development, staging and production as similar as possible.[^s1]
- **XI. Logs:** treat logs as event streams that the platform collects, not files the app manages.[^s1]
- **XII. Admin processes:** run admin and maintenance tasks as one-off processes.[^s1]

## How Heroku maps to it

Heroku's Dev Center presents the methodology as the way to architect apps for the platform. It groups the practices into three areas: development and configuration (separate code from config, declare dependencies, keep dev/prod parity), runtime (independent, lightweight, stateless processes that start and stop quickly) and management (one-off processes for auxiliary tasks and a collated log stream).[^s4] Heroku describes itself as an open platform that needs no proprietary hooks to run an app, which is what makes a twelve-factor app portable.[^s4]

Trailhead's Node.js-on-Heroku module shows the factors in practice. Environment-specific settings go in config vars, which Node code reads through `process.env`.[^s5] Config var keys may use only letters, digits and underscores, should not start with a double underscore or `HEROKU_`, and an app's config data is capped at 32 KB.[^s5] A Procfile declares process types such as `web` and `worker`, which matches the process and concurrency factors.[^s5] Logs flow into a stream that keeps the last 1,500 lines, and those lines expire after one week, so durable logging needs a drain to an outside service.[^s5]

## Open-sourcing and modernization

In November 2024 Heroku made the definition an open-source project.[^s2][^s3] It is now maintained as a living document, refreshed with a community of app, framework and platform developers through pull requests, issues and reviews on GitHub.[^s2] Heroku said the rewrite was needed because SaaS became the dominant way to ship software, infrastructure as a service overtook private data centers, and containers and Kubernetes changed the application layer.[^s3] The announcement says many details "have started to show their age", while the core ideas still hold.[^s2] Heroku says it will keep supporting the project as one community member among many, and calls its platform an implementation of the factors.[^s3]

## When to use it (and when not)

Use it as the checklist for any custom service that runs beside Salesforce on Heroku or another container platform: externalized config makes promotion across environments safe, and stateless, disposable processes make horizontal scaling and restarts routine.[^s1][^s4] It describes how to build one app; it does not settle how services are split, governed or integrated. Those choices still belong to the wider integration and microservices design.[^s1] Because the factors assume the app owns its processes, config and logs, they fit the off-platform parts of a Salesforce solution rather than code running inside the core platform.[^s1][^s4]

## Connections

The methodology sits under **cloud computing** as a practice for building cloud-hosted SaaS, and it is used by the **Salesforce architect** role when designing off-platform compute.[^s1][^s4] It is consumed by **Heroku**, which calls its platform an implementation of the factors.[^s3][^s4] In this graph it is linked from the **Heroku Architect certification** and sits beside the **Heroku Fir** node. It overlaps with **microservices architecture** and **application containers**, which take its stateless, disposable processes as a starting point, and its dev/prod parity factor connects to an org-level **environment strategy**.[^s1][^s3]

## Sources

[^s1]: Adam Wiggins, "The Twelve-Factor App". https://12factor.net/ (accessed 2026-12-20)
[^s2]: Yehuda Katz, "Twelve-Factor App Methodology is now Open Source", 12factor.net blog, 12 November 2024. https://12factor.net/blog/open-source-announcement (accessed 2026-12-20)
[^s3]: Heroku Blog, "Heroku Open Sources the Twelve-Factor App Definition", 12 November 2024. https://www.heroku.com/blog/heroku-open-sources-twelve-factor-app-definition/ (accessed 2026-12-20)
[^s4]: Heroku Dev Center, "Architecting Applications for Heroku". https://devcenter.heroku.com/articles/architecting-apps (accessed 2026-12-20)
[^s5]: Trailhead, "Configure Your App" (Introduction to Node.js on Heroku). https://trailhead.salesforce.com/content/learn/modules/introduction-to-nodejs-on-heroku/configure-your-app (accessed 2026-12-20)
