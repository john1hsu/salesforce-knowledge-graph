---
id: kt:software-engineering
type: ExternalConcept
title: Software Engineering
aliases: [software engineering discipline, SWEBOK]
domain: platform-architecture
summary: >-
  The engineering discipline of applying theory, knowledge and practice to build reliable software that meets its
  users' requirements; its accepted body of knowledge (requirements, architecture, design, construction, testing,
  configuration management, maintenance, quality, security and more) underpins how Salesforce teams plan, build,
  test, deploy and monitor changes.
release: "Winter '27"
status: concept
broader: [kt:computer-science]
related: [kt:application-lifecycle-management, kt:apex-testing, kt:apex-enterprise-patterns, kt:technical-debt-in-salesforce, kt:non-functional-requirements, kt:continuous-integration-for-salesforce]
relations:
  - {predicate: partOf, object: kt:computer-science}
  - {predicate: hasPart, object: kt:requirements-engineering}
sources:
  - id: s1
    title: "Software engineering"
    publisher: Encyclopaedia Britannica
    url: https://www.britannica.com/technology/software-engineering
    type: textbook
    accessed: 2026-12-01
  - id: s2
    title: "SWEBOK Guide V4.0 Topics"
    publisher: IEEE Computer Society
    url: https://computer.org/education/bodies-of-knowledge/software-engineering/topics
    type: academic
    accessed: 2026-12-01
  - id: s3
    title: "Software Engineering Body of Knowledge (SWEBOK)"
    publisher: IEEE Computer Society
    url: https://www.computer.org/education/bodies-of-knowledge/software-engineering
    type: academic
    accessed: 2026-12-01
  - id: s4
    title: "Fifty Years of Software Engineering, or The View from Garmisch"
    publisher: Brian Randell, Newcastle University (ICSE 2018, arXiv:1805.02742)
    url: https://arxiv.org/pdf/1805.02742
    type: peer-reviewed
    accessed: 2026-12-01
  - id: s5
    title: "Learn About Salesforce Application Lifecycle Management (Salesforce Application Lifecycle Management: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-application-lifecycle-management-quick-look/learn-about-salesforce-application-lifecycle-management
    type: official-learning
    accessed: 2026-12-01
  - id: s6
    title: "Salesforce Development Models (Salesforce Extensions for Visual Studio Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/development-models.html
    type: official-docs
    accessed: 2026-12-01
created: 2026-12-01
---

# Software Engineering

Software engineering is the discipline of applying theory, knowledge and practice to the job of building reliable software systems that satisfy the computing requirements of their customers and users.[^s1] Britannica stresses that it applies at every scale, from small programs to large systems built by large organizations.[^s1] Where computer science asks what can be computed and how, software engineering asks how to deliver working, maintainable software predictably, which makes it the practical parent of everything a Salesforce team does between a requirement and a production deployment.

## Origins

The phrase became a discipline's name at the first NATO software engineering conference, held in Garmisch-Partenkirchen from 7 to 11 October 1968.[^s4] Brian Randell, who co-edited that conference's report with Peter Naur, recalls that NATO's Study Group on Computer Science picked the title deliberately as a provocation: it described a requirement rather than an existing reality, at a time when the term was essentially unknown.[^s4] A second conference, on software engineering techniques, followed in Rome from 27 to 31 October 1969; Randell describes it as marked by a gulf between researchers and practitioners, and a proposed international software engineering institute that NATO never funded.[^s4]

## The body of knowledge

The IEEE Computer Society maintains the *Guide to the Software Engineering Body of Knowledge* (SWEBOK), which describes generally accepted knowledge in the field and is meant to support curricula, training, certification and licensing; it has also been recognized as ISO Technical Report 19759.[^s3] The current V4.0 edition organizes the field into 18 knowledge areas plus an appendix on standards.[^s2] They span the life of a system: requirements fundamentals, architecture, design, construction, testing fundamentals, operations, maintenance and configuration management; the management side: engineering management, process, models and methods, quality, security, professional practice and economics; and three foundations: computing, mathematical and engineering.[^s2] The previous complete edition, V3.0 (2014, edited by Pierre Bourque and Richard Fairley), had 15 knowledge areas.[^s3]

## Software engineering on the Salesforce Platform

Salesforce's own learning content frames the same ideas as application lifecycle management: the tools and methods that carry an application from design to final release.[^s5] Trailhead describes five phases (plan, build, test, deploy and monitor) and expects every change to be planned, built in an isolated development environment, tested before users see it, deployed through repeatable automated processes and then watched in production.[^s5] Those phases map directly onto SWEBOK's requirements, construction, testing, configuration management and operations areas.[^s2][^s5]

The platform's development models are configuration-management choices in software-engineering terms. In the org development model, developers retrieve and deploy code directly against orgs without source tracking, such as sandboxes or production; in the package development model, they build self-contained apps or libraries released as one package, usually against source-tracked scratch orgs with continuous integration.[^s6] Both keep changes and project files in a source control repository, and Salesforce advises choosing between them based on the complexity of the change, the team's size and skills, and the metadata involved.[^s6]

## Connections

Software engineering sits under **computer science**, whose computing and mathematical foundations SWEBOK lists among its own knowledge areas.[^s2] Its lifecycle view is realized on the platform as **application lifecycle management** and **continuous integration for Salesforce**, which put Trailhead's plan-build-test-deploy-monitor loop into practice.[^s5][^s6] SWEBOK's testing and quality areas correspond to **Apex testing**; its design and construction areas to **Apex enterprise patterns**; its maintenance and economics areas to managing **technical debt**; and its requirements area, which includes **requirements engineering** and the quality attributes captured as **non-functional requirements**, to the work that precedes any build.[^s2]

## Sources

[^s1]: Encyclopaedia Britannica, "Software engineering". https://www.britannica.com/technology/software-engineering (accessed 2026-12-01)
[^s2]: IEEE Computer Society, "SWEBOK Guide V4.0 Topics". https://computer.org/education/bodies-of-knowledge/software-engineering/topics (accessed 2026-12-01)
[^s3]: IEEE Computer Society, "Software Engineering Body of Knowledge (SWEBOK)". https://www.computer.org/education/bodies-of-knowledge/software-engineering (accessed 2026-12-01)
[^s4]: Brian Randell, "Fifty Years of Software Engineering, or The View from Garmisch", ICSE 2018 (arXiv:1805.02742). https://arxiv.org/pdf/1805.02742 (accessed 2026-12-01)
[^s5]: Trailhead, "Learn About Salesforce Application Lifecycle Management" (Salesforce Application Lifecycle Management: Quick Look). https://trailhead.salesforce.com/content/learn/modules/salesforce-application-lifecycle-management-quick-look/learn-about-salesforce-application-lifecycle-management (accessed 2026-12-01)
[^s6]: Salesforce Developers, "Salesforce Development Models". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/development-models.html (accessed 2026-12-01)
