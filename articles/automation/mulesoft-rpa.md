---
id: kt:mulesoft-rpa
type: Product
title: MuleSoft RPA
aliases: [MuleSoft Robotic Process Automation, RPA Manager, RPA Builder, RPA Recorder, RPA Bot]
domain: automation
summary: >-
  MuleSoft's robotic process automation product, in which software bots running on Windows hosts drive the user
  interfaces of systems that lack APIs, designed and governed from the cloud-based RPA Manager inside Anypoint Platform.
release: "Winter '27"
status: current
broader: [kt:process-automation, kt:mulesoft-anypoint-platform]
related: [kt:anypoint-exchange, kt:flow-builder, kt:salesforce-center-of-excellence, kt:data-360-document-ai]
relations:
  - {predicate: integratesWith, object: kt:mulesoft-composer}
  - {predicate: alternativeTo, object: kt:mulesoft-for-flow-integration}
  - {predicate: dependsOn, object: kt:anypoint-exchange}
sources:
  - id: s1
    title: "MuleSoft RPA Overview"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/rpa-home
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "RPA Manager Overview"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/rpa-manager/
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "MuleSoft RPA Glossary"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/rpa-home/glossary
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "MuleSoft RPA Hardware and Software Requirements"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/rpa-home/hardware-software-requirements
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Get to Know MuleSoft RPA"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/mulesoft-rpa-basics/get-to-know-mulesoft-rpa
    type: official-learning
    accessed: 2026-12-13
  - id: s6
    title: "Discover the MuleSoft RPA Project Lifecycle"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/mulesoft-rpa-basics/discover-the-mulesoft-rpa-project-lifecycle
    type: official-learning
    accessed: 2026-12-13
created: 2026-12-13
---

# MuleSoft RPA

**MuleSoft RPA** is the robotic process automation (RPA) product in the MuleSoft family. Its software robots imitate a person working at a screen, clicking, typing and reading, so they can automate steps in systems that offer no API, as well as steps that still need a human decision.[^s1][^s5] Typical uses are data extraction and entry (including OCR from PDFs), payroll processing, price comparisons, refunds and customer record updates in UI-only applications.[^s1][^s5] It is aimed at repetitive, high-volume manual work and is positioned as a "clicks, not code" tool that works alongside Salesforce workflow automation and the rest of the MuleSoft platform.[^s5]

## How it works

The product has four applications.[^s1][^s5]

- **RPA Manager**: the cloud control plane, integrated into Anypoint Platform, reached at a tenant URL of the form `<tenant>.rpa.mulesoft.com`.[^s1][^s2]
- **RPA Recorder**: an on-premises tool that records a user's actions and turns them into a BPMN process diagram.[^s1]
- **RPA Builder**: an on-premises desktop app, usable offline, where developers build and refine the automation's workflows.[^s1][^s5]
- **RPA Bot**: on-premises software robots that run the automations and are managed from RPA Manager.[^s1]

RPA Manager handles user access and permissions, evaluation of a process's viability and financial benefit, design and documentation, testing and deployment, and monitoring of running automations.[^s2] MuleSoft is moving RPA Manager login onto Anypoint Platform identity so it can use external identity providers.[^s2]

In MuleSoft's terms, a process is made of **activities**, each either a bot task with its linked workflow or a user task for a person. A **workflow** is a chain of **action steps**, the smallest building blocks, edited in RPA Builder's workbench.[^s3]

## Project lifecycle

Trailhead describes five phases.[^s6]

1. **Evaluate**: a business analyst runs a cost-benefit analysis in the built-in evaluation tool. Each candidate is Created, Approved or Rejected, and approved ones go to a project manager.[^s6]
2. **Design**: the process is drawn as a BPMN flowchart in RPA Manager's editor, by hand or from a Recorder capture, using start events, bot tasks, manual user tasks and gateways.[^s6][^s1]
3. **Build**: developers move into RPA Builder and replace much of the recorder's absolute-coordinate output with sturdier Toolbox steps.[^s6]
4. **Test**: test plans set their own conditions, starting parameter values, bots and Windows session. A failed run produces an analysis package of logs and error screenshots that can be loaded back into Builder.[^s6][^s3]
5. **Production**: an execution plan deploys the process to one or many bots, optionally on a schedule, with near-real-time session snapshots, dashboards and alerts for monitoring.[^s6][^s1]

## Limits and gotchas

- **Windows only on the desktop side.** Builder, Recorder and Bot run on Windows 10 or 11 and Windows Server 2019 or 2022. Builder 6.7 doesn't support Windows 11 Enterprise multi-session.[^s4][^s5]
- **Sizing (current versions).** Builder 6.7 needs at least 4 GB RAM (8 GB recommended) and 30 GB disk. Recorder 6.6 and Bot 1.7 each need at least 8 GB RAM, with 16 GB recommended.[^s4]
- **Screens must match.** A bot can run on a different host from the one used to record and build, but the two sessions need similar settings, such as screen resolution and font size.[^s5][^s4]
- **Network and VDI.** Bots need outbound access to the tenant's `rpa.mulesoft.com` subdomain and to CloudFront. Secure Sessions, which run in a hidden Windows session under a separate account, aren't supported on Microsoft Azure VDI.[^s4][^s3]
- **Version pairing.** Builder, Recorder and Bot versions have minimum compatibility rules; for example, Bot 1.7 needs Builder and Recorder 6.4.0 or later.[^s4]
- **Metered usage.** Consumption is counted in RPA bot minutes per parallel session, and test runs count too.[^s3]
- **Project risk.** Trailhead says 30 to 50 percent of RPA projects don't succeed, which is why it puts evaluation first.[^s5][^s6]

## When to use it (and when not)

Use RPA where the only way into a system is its screen: legacy desktop apps, portals with no API, or document-heavy steps.[^s1][^s5] Where a system does expose an API, an API-led integration is the sturdier choice, because UI automation breaks when screens change. Trailhead notes that orchestrating robots inside a wider automation often fits better than RPA on its own.[^s5] A bot run can be published to Anypoint Exchange as an invocable API that MuleSoft Composer and other services can call.[^s3][^s1]

## Connections

MuleSoft RPA sits under **process automation** and the **MuleSoft Anypoint Platform**, whose login and Exchange it shares.[^s1][^s2] It **depends on Anypoint Exchange** to publish run configurations as invocable APIs, and it **integrates with MuleSoft Composer**, which can call bots through Composer tasks.[^s3] For API-reachable systems it is an **alternative to MuleSoft for Flow: Integration**, the API-based path, and it complements **Flow Builder** automations in Salesforce.[^s5] Its evaluation and governance steps fit a **Center of Excellence** model, a term the glossary itself uses.[^s3] Its OCR and document-extraction work overlaps with **Document AI**, Salesforce's document extraction feature.[^s1]

## Sources
[^s1]: MuleSoft Documentation, "MuleSoft RPA Overview". https://docs.mulesoft.com/rpa-home (accessed 2026-12-13)
[^s2]: MuleSoft Documentation, "RPA Manager Overview". https://docs.mulesoft.com/rpa-manager/ (accessed 2026-12-13)
[^s3]: MuleSoft Documentation, "MuleSoft RPA Glossary". https://docs.mulesoft.com/rpa-home/glossary (accessed 2026-12-13)
[^s4]: MuleSoft Documentation, "MuleSoft RPA Hardware and Software Requirements". https://docs.mulesoft.com/rpa-home/hardware-software-requirements (accessed 2026-12-13)
[^s5]: Trailhead, "Get to Know MuleSoft RPA". https://trailhead.salesforce.com/content/learn/modules/mulesoft-rpa-basics/get-to-know-mulesoft-rpa (accessed 2026-12-13)
[^s6]: Trailhead, "Discover the MuleSoft RPA Project Lifecycle". https://trailhead.salesforce.com/content/learn/modules/mulesoft-rpa-basics/discover-the-mulesoft-rpa-project-lifecycle (accessed 2026-12-13)
