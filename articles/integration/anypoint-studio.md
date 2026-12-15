---
id: kt:anypoint-studio
type: Tool
title: Anypoint Studio
aliases: [Studio 7, MuleSoft Eclipse IDE, Anypoint Studio IDE]
domain: integration
summary: >-
  MuleSoft's Eclipse-based desktop IDE for designing, running, testing and deploying Mule applications, with a
  drag-and-drop flow canvas, a synchronized XML editor, an embedded Mule runtime and Anypoint Exchange integration.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:api-led-connectivity, kt:mulesoft-government-cloud, kt:runtime-fabric]
relations:
  - {predicate: alternativeTo, object: kt:anypoint-code-builder}
  - {predicate: dependsOn, object: kt:mule-runtime-engine}
  - {predicate: integratesWith, object: kt:anypoint-exchange}
  - {predicate: integratesWith, object: kt:cloudhub}
sources:
  - id: s1
    title: "Anypoint Studio"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/studio
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Anypoint Studio 7.29.2 Release Notes"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/release-notes/studio/anypoint-studio-7.29.2-release-notes
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Download and Install Anypoint Studio"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/studio/to-download-and-install-studio
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Migrating Mule Projects from Anypoint Studio to Anypoint Code Builder"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/anypoint-code-builder/int-migrate-studio-to-acb
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Introduction to Mule 4: Studio 7"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/mule-runtime/4.4/intro-studio
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Install Anypoint Studio on Windows"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/studio/to-download-and-install-studio-wx
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# Anypoint Studio

Anypoint Studio is MuleSoft's Eclipse-based integrated development environment (IDE) for designing and testing Mule applications.[^s1] The current major version, Studio 7, builds Mule 4 applications and cannot open Mule 3 projects; Studio 6.x has reached end of life.[^s3][^s5] It sits beside the newer, VS Code-based Anypoint Code Builder, and both tools produce standard Mule artifacts.[^s4]

## How it works

Opening an application's XML file from `src/main/mule` starts the Mule configuration editor, which shows the same file in three tabs:[^s1]

- **Message Flow**: a canvas where you drag connectors and components from the Mule Palette.[^s1]
- **Global Elements**: the configurations that flows share.[^s1]
- **Configuration XML**: the underlying source. Right-clicking a canvas component offers a jump to its XML.[^s1][^s5]

Supporting views include Package Explorer, Mule Properties (with the DataSense Explorer for metadata), Problems, and a Console that shows the embedded Mule server's log. The default perspective is Mule Design, with separate ones for debugging and API design.[^s1]

Studio runs an application in a local runtime and can push changes to it while it is running. It also includes a unit testing framework, MUnit, and pulls templates, examples and API definitions from Anypoint Exchange.[^s1][^s2]

Studio 7 changed how dependencies work. Each module is a Maven dependency instead of an Eclipse plugin, and Studio creates and updates the project's `pom.xml`.[^s5]

## Versions and requirements

These values come from the release notes for Studio 7.29.2, dated December 2, 2026:[^s2]

| Item | Value[^s2] |
|---|---|
| Bundled Mule runtime | 4.13.2 |
| Compatible Mule runtimes | 4.13.x, 4.12.x, 4.11.x, 4.10.x, 4.9.x (LTS), 4.6.x (LTS) |
| Java | JDK 25 runs Studio itself; JDK 17 runs Mule projects |
| Eclipse and Maven | Eclipse 4.40, Maven 3.9.15 |
| Hardware | 8 GB memory (at least 4 GB free), 2 GHz CPU, 10 GB free disk |
| Operating systems | macOS 12–26, 64-bit Windows 10 and 11, RHEL 9, Ubuntu 18.04 or later LTS |

## Limits and gotchas

- **Runtime Fabric is not a one-click target.** The graphical deployment interface covers CloudHub and on-premises Mule runtimes. For Runtime Fabric, export the application and deploy it separately.[^s2]
- **Two JDKs are involved.** Studio's own JDK differs from the one that runs your project, and Java 17 is the supported version for Mule 4.13 applications.[^s2]
- **Maven can break old builds.** Studio 7.16 and later bundle versions that are not backward compatible with Maven 3.8 or earlier, or with Mule Maven Plugin 3.8.7 or earlier.[^s2]
- **Workspaces do not carry over cleanly.** Projects are not fully compatible with a workspace from a different Studio version.[^s2]
- **Windows paths matter.** Extract the archive to a short path without spaces, such as the root of `C:\`. Many Windows paths stop at 260 characters, so a long one can leave the installation incomplete.[^s6]
- **Antivirus scanning slows it down.** MuleSoft suggests excluding the Studio and Java executables, the installation folder and the workspace; clear that with your security team first.[^s2]
- **FIPS mode needs setup.** It requires Studio 7.23.0 or later with Mule 4.9 LTS or 4.10 and later. After you enable it, delete existing run configurations so that Studio regenerates them.[^s1]

## When to use it (and when not)

Studio is a sensible choice for teams with established Studio projects, or for developers who prefer an Eclipse workspace. It connects to the US, EU, Canada, Japan and India clouds, MuleSoft Government Cloud, and Private Cloud Edition 3.1.x, 3.2.x and 4.1.0.[^s2]

MuleSoft's migration guide promotes Anypoint Code Builder for faster startup and easier collaboration, and suggests its AI assistant, MuleSoft Vibes, for new work.[^s4] The move does not have to happen all at once. A team can import a Studio workspace by reference, export and import a JAR that includes Studio metadata, or open the project folder directly.[^s4] The guide advises moving one project at a time and confirming that it runs before restructuring it. Run settings need attention: Studio's VM arguments map to `mule.runtime.args` in Code Builder's `launch.json`.[^s4]

## Connections

- **broader → `kt:mulesoft-anypoint-platform`**: Studio is the platform's Eclipse-based desktop development tool.[^s1]
- **alternativeTo → `kt:anypoint-code-builder`**: the two IDEs can run side by side on the same kind of Mule project.[^s4]
- **dependsOn → `kt:mule-runtime-engine`**: Studio embeds a runtime to execute applications locally, and each release lists the versions it supports.[^s1][^s2]
- **integratesWith → `kt:anypoint-exchange` and `kt:cloudhub`**: Exchange supplies reusable assets, and CloudHub is a built-in deployment target.[^s1]
- **related → `kt:runtime-fabric` and `kt:mulesoft-government-cloud`**: the first needs a separate deployment step; the second is a supported environment.[^s2]
- **related → `kt:api-led-connectivity`**: Studio's API specification editor and Exchange imports support building reusable, specification-based APIs.[^s1]

## Sources

[^s1]: MuleSoft Documentation, "Anypoint Studio". https://docs.mulesoft.com/studio (accessed 2026-12-15)
[^s2]: MuleSoft Documentation, "Anypoint Studio 7.29.2 Release Notes". https://docs.mulesoft.com/release-notes/studio/anypoint-studio-7.29.2-release-notes (accessed 2026-12-15)
[^s3]: MuleSoft Documentation, "Download and Install Anypoint Studio". https://docs.mulesoft.com/studio/to-download-and-install-studio (accessed 2026-12-15)
[^s4]: MuleSoft Documentation, "Migrating Mule Projects from Anypoint Studio to Anypoint Code Builder". https://docs.mulesoft.com/anypoint-code-builder/int-migrate-studio-to-acb (accessed 2026-12-15)
[^s5]: MuleSoft Documentation, "Introduction to Mule 4: Studio 7". https://docs.mulesoft.com/mule-runtime/4.4/intro-studio (accessed 2026-12-15)
[^s6]: MuleSoft Documentation, "Install Anypoint Studio on Windows". https://docs.mulesoft.com/studio/to-download-and-install-studio-wx (accessed 2026-12-15)
