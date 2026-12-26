---
id: kt:apex-metadata-api
type: API
title: Apex Metadata API
aliases: [Metadata namespace, Metadata.Operations, Metadata API in Apex, Apex metadata deployment, enqueueDeployment]
domain: devops-and-alm
summary: >-
  The Apex-native interface to org metadata, in the Metadata namespace: Metadata.Operations.retrieve() reads
  components synchronously and enqueueDeployment() deploys them asynchronously with a callback. It covers only
  custom metadata type records and page layouts, can create and update but not delete, and is aimed at managed
  packages that configure subscriber orgs.
release: "Winter '27"
status: current
broader: [kt:metadata-api, kt:apex]
related: [kt:custom-metadata-types, kt:page-layouts, kt:post-install-scripts, kt:appexchange-security-review]
relations:
  - {predicate: governedBy, object: kt:metadata-api-deployment-limits}
  - {predicate: governedBy, object: kt:governor-limits}
sources:
  - id: s1
    title: "Retrieving and Deploying Metadata (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_metadata_retrieve_deploy.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "Supported Metadata Types in Apex (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_metadata_supported_types.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "Metadata Access Considerations / Security (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_metadata_security.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "Testing Metadata Access (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_metadata_testing.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "Operations Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_Metadata_Operations.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s6
    title: "Limit on Enqueued Deployments from Apex (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/enqueued-apex-deployments.htm
    type: official-docs
    accessed: 2026-12-26
created: 2026-12-26
---

# Apex Metadata API

The **Apex Metadata API** is the set of classes in the Apex `Metadata` namespace that lets Apex code read and change org metadata directly, without calling the SOAP- or REST-based Metadata API from outside the org. The entry point is the `Metadata.Operations` class, which retrieves components and queues deployments of them.[^s1][^s5] Its main audience is ISVs: a managed package can use it to set up or adjust configuration in a subscriber org, for example from a post-install script or a setup page.[^s1][^s3]

## How it works

`Metadata.Operations` has two working methods. `retrieve(Metadata.MetadataType type, List<String> fullNames)` is **synchronous** and returns a list of `Metadata.Metadata` objects, the abstract base class that concrete component classes extend.[^s5][^s1] Full names include the namespace, for example `myPackage__MDType1__mdt.myPackage__Component1` for a custom metadata record.[^s1]

`enqueueDeployment(Metadata.DeployContainer container, Metadata.DeployCallback callback)` is **asynchronous**. It returns the ID of the deployment request, and Salesforce later passes the result to the callback class, which must implement the `Metadata.DeployCallback` interface.[^s5] Because the call only queues the job, you always supply a callback to learn whether the deploy succeeded.[^s5] The container holds the components to deploy; you build each component (such as a `Metadata.CustomMetadata` record with its values), add it to the container and enqueue it.[^s5][^s1]

## Scope and limits

- **Only two metadata types.** Apex supports a subset of metadata: apps and packages can retrieve and deploy records of custom metadata types and page layouts, and nothing else.[^s2]
- **Create and update, never delete.** A deployment from Apex can create and update components but cannot delete them.[^s1]
- **Script context matters.** Post-install scripts can both retrieve and deploy; uninstall scripts can retrieve only.[^s1]
- **Queued jobs count against limits.** Queued deployments and their callbacks run as asynchronous jobs and are subject to governor limits.[^s3]
- **Queue-depth limit.** Salesforce caps how many deployments can wait in the queue from Apex but publishes no fixed number; enqueuing keeps working while the queue drains.[^s6]
- **Failure mode.** When the queue is full, the call fails with a `System.AsyncException` saying too many deployment requests came from Apex.[^s6]
- **Who is affected.** That queue limit applies in all editions to Apex callers, including packages whose Apex triggers deploys, but not to Salesforce CLI, change sets or packaging.[^s6]

## Security and packaging

Installed Apex can generally reach any public, supported metadata in the subscriber org, while protected metadata is reachable only from Apex in the same namespace.[^s3] For a managed package that has not passed security review, Apex cannot reach that metadata unless an admin turns on **Deploy Metadata from Non-Certified Package Versions via Apex** in Apex Settings, which the guide reserves for testing and pilot installs.[^s3] An app that changes metadata must tell users so, and Salesforce checks that notice during security review.[^s3]

## Testing

Salesforce expects code that accesses metadata to be tested on both sides. Tests should assert that the `DeployContainer` holds exactly the intended components and values, and should exercise the result handling.[^s4] Because the callback normally runs asynchronously, tests call `DeployCallback.handleResults()` directly with test `DeployResult` and `DeployCallbackContext` instances; the context is built by subclassing it and overriding `getCallbackJobId()`.[^s4]

## When to use it

Use the Apex Metadata API when code running inside the org, usually packaged code, must write custom metadata records or adjust a page layout as part of a user action or install step.[^s1][^s2] It is not a release tool: deployments of anything else, and any deletion, still go through the full Metadata API with the Salesforce CLI, change sets or packaging, which also sit outside the Apex queue limit.[^s1][^s6]

## Connections

This API sits **under** `kt:metadata-api`, the platform API whose deploy and retrieve model it exposes in Apex, and **under** `kt:apex`, the language it is called from.[^s1][^s5] It is **governed by** `kt:metadata-api-deployment-limits`, which includes the queue-depth limit on deployments enqueued from Apex, and by `kt:governor-limits`, since queued jobs and callbacks are asynchronous jobs.[^s6][^s3] It is **related** to `kt:custom-metadata-types` and `kt:page-layouts`, the only two kinds of metadata it can deploy.[^s2] It is related to `kt:post-install-scripts`, a common place to call it, and to `kt:appexchange-security-review`, which decides whether a package may use it without the non-certified setting and verifies its user notice.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "Retrieving and Deploying Metadata (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_metadata_retrieve_deploy.htm (accessed 2026-12-26)
[^s2]: Salesforce Developers, "Supported Metadata Types in Apex (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_metadata_supported_types.htm (accessed 2026-12-26)
[^s3]: Salesforce Developers, "Metadata Access Considerations / Security (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_metadata_security.htm (accessed 2026-12-26)
[^s4]: Salesforce Developers, "Testing Metadata Access (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_metadata_testing.htm (accessed 2026-12-26)
[^s5]: Salesforce Developers, "Operations Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_Metadata_Operations.htm (accessed 2026-12-26)
[^s6]: Salesforce Developers, "Limit on Enqueued Deployments from Apex (Metadata API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/enqueued-apex-deployments.htm (accessed 2026-12-26)
