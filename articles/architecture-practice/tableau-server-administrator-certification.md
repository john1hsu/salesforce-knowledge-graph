---
id: kt:tableau-server-administrator-certification
type: Certification
title: Tableau Server Administrator Certification
aliases: [Salesforce Certified Tableau Server Administrator, Tableau Server Admin certification, Analytics-Admn-201]
domain: architecture-practice
summary: >-
  The Salesforce credential for administrators who install, configure and maintain Tableau Server in a single-machine
  environment, aimed at people with about six months of experience; it is the administration-level counterpart to the
  Tableau Architect credential and is kept current through release maintenance modules on Trailhead.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program, kt:tableau]
related: [kt:tableau-architect-certification, kt:platform-administrator-certification, kt:tableau-services-manager, kt:tableau-blueprint]
relations:
  - {predicate: contrastsWith, object: kt:tableau-architect-certification}
  - {predicate: contrastsWith, object: kt:platform-administrator-certification}
sources:
  - id: s1
    title: "Certification - Salesforce Certified Tableau Server Administrator"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/credentials/tableauserveradministrator
    type: official-learning
    accessed: 2026-12-25
  - id: s2
    title: "Tableau Server Administrator for Winter '26 (Tableau Certification Maintenance module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/tableau-certification-maintenance-winter-26/tableau-server-administrator-for-winter-26
    type: official-learning
    accessed: 2026-12-25
  - id: s3
    title: "Certification (Get Tableau Certified)"
    publisher: Tableau (Salesforce)
    url: https://www.tableau.com/certification
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Tableau Services Manager Overview (Tableau Server Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/tsm_overview.htm
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Tableau Server Administrator Certification

The Salesforce Certified Tableau Server Administrator is the credential for people who run Tableau Server day to day. Trailhead describes holders as having a thorough grasp of Tableau Server functionality on a single machine, backed by roughly six months of experience.[^s1] Tableau's own certification page now lists it as one of five Tableau credentials under the Salesforce certification experience, at the Advanced level, and sends candidates to Trailhead Academy for exam details.[^s3]

## Where it sits in the Tableau credential path

Tableau's certification page lists five credentials: Tableau Desktop Foundations (Foundational), and Tableau Data Analyst, Tableau Server Administrator, Tableau Consultant and Tableau Architect (all Advanced).[^s3] The Server Administrator credential is the only one aimed at running the platform rather than building content, and Tableau frames it as proof of administrative skills and platform knowledge.[^s3] The page states that Tableau certifications are now part of the Salesforce certification experience, and each credential's exam details link to Trailhead Academy.[^s3]

The Trailhead credential page itself gives only the candidate profile. Exam format, fees and the outline sit on a separate Trailhead Academy exam page, so check that page rather than figures quoted by prep vendors.[^s1]

## What the role covers

A Tableau Server administrator works mostly through Tableau Services Manager (TSM). Tableau Server Help describes TSM as the tool for configuring and administering the server, with command-line and web-based options.[^s4] It handles initial configuration after installation, later changes to settings and server topology, backup and restore, log archives (ziplogs) and multi-node cluster management.[^s4] TSM replaced three older tools: the Tableau Server Configuration utility, the tabadmin command line and Tableau Server Monitor.[^s4]

Two details trip up new administrators. TSM clients connect over HTTPS to the Administration Controller, by default on port 8850, which should not be exposed to the internet.[^s4] And the TSM login is an operating-system account on the server machine, separate from Tableau Server users, server administrators and site administrators.[^s4]

## Keeping it current

The credential is maintained through release modules on Trailhead. The Winter '26 module says holders must finish all of its units by the due date to keep the certification.[^s2] That module shows the kind of change an administrator must track: the Index and Search Server replacing Search and Browse from Tableau Server 2023.3, site-level View Acceleration, the retirement of Metrics, Data Stories and Ask Data as of Tableau 2024.2, custom SSL certificates for internal services, enhanced offline activation, and operating-system support.[^s2]

## When to pursue it (and when not)

It suits administrators of self-managed Tableau Server estates who want to prove they can install, configure and maintain a single-node deployment.[^s1][^s4] People who design multi-node, hybrid or Server-to-Cloud migrations are better served by the Tableau Architect credential, which Tableau frames around platform implementation, best practices and maintenance.[^s3] Administrators of the Salesforce Platform itself need the Platform Administrator credential instead; this one covers Tableau Server, not Salesforce orgs.[^s1]

## Connections

The credential sits under `kt:salesforce-certification-program`, which now hosts the Tableau credentials, and under `kt:tableau`, whose self-managed Server product it certifies.[^s3][^s1] It `contrastsWith` `kt:tableau-architect-certification`, the higher credential for Tableau platform implementation, and with `kt:platform-administrator-certification`, which certifies Salesforce org administration.[^s3][^s1] It is **related** to `kt:tableau-services-manager`, the administration tool at the centre of the role,[^s4] and to `kt:tableau-blueprint`, Tableau's deployment and governance methodology, whose decisions an administrator carries out.

## Sources

[^s1]: Trailhead, "Certification - Salesforce Certified Tableau Server Administrator". https://trailhead.salesforce.com/credentials/tableauserveradministrator (accessed 2026-12-25)
[^s2]: Trailhead, "Tableau Server Administrator for Winter '26". https://trailhead.salesforce.com/content/learn/modules/tableau-certification-maintenance-winter-26/tableau-server-administrator-for-winter-26 (accessed 2026-12-25)
[^s3]: Tableau (Salesforce), "Certification". https://www.tableau.com/certification (accessed 2026-12-25)
[^s4]: Tableau (Salesforce), "Tableau Services Manager Overview". https://help.tableau.com/current/server/en-us/tsm_overview.htm (accessed 2026-12-25)
