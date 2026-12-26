---
id: kt:package-version-header
type: Feature
title: PackageVersionHeader
aliases: [Package Version Header, x-sfdc-packageversion header, package version settings for API calls]
domain: integration
summary: >-
  The SOAP header (and matching x-sfdc-packageversion-[namespace] REST header) that tells Salesforce which
  version of each installed managed package an API client was built against, so the package's versioned Apex
  and schema behavior stays stable after the package is upgraded.
release: "Winter '27"
status: current
broader: [kt:soap-api, kt:salesforce-apis]
related: [kt:first-generation-managed-packages, kt:second-generation-managed-packages, kt:package-versioning-and-ancestry, kt:api-version-lifecycle, kt:allornone-header]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:apex-rest-services}
sources:
  - id: s1
    title: "PackageVersionHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_packageversionheader.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "Package Version Header (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/headers-packageversion.html
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "Package Version Settings (API Call Basics, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/calls_package_versions.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "Version Apex Code Behavior (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_manpkgs_behavior.htm
    type: official-docs
    accessed: 2026-12-26
created: 2026-12-26
---

# PackageVersionHeader

`PackageVersionHeader` is a SOAP request header that names the version of each installed managed package an API client expects. It has been available since API version 16.0.[^s1] Its single field, `packageVersions`, is a list of `PackageVersion` entries, each holding a package `namespace` (string) plus a `majorNumber` and `minorNumber` (integers).[^s1] REST API offers the same choice as a per-namespace HTTP header, `x-sfdc-packageversion-[namespace]: xx.x`.[^s2]

## Why it exists

Managed package developers can make Apex behave differently depending on which package version the caller asked for. In Apex, `System.requestVersion()` returns a `Version` object, and code can compare it with `compareTo` to keep old behavior for old callers.[^s4] The version a call asks for also carries through: when a package class calls another class in the same package, the called class sees the same request version.[^s4] The header is how an external API client states its version, so a package upgrade in the subscriber org does not silently change what the integration gets back.[^s3]

## Where it applies

- **SOAP API:** `create`, `update`, `upsert`, `delete`, `undelete`, `merge`, `convertLead`, `process`, `query`, `retrieve`, `search` and `executeAnonymous`.[^s1]
- **SOAP describe calls:** `describeGlobal`, `describeSObject(s)`, `describeLayout`, `describeSoftphoneLayout` and `describeTabs` also accept the header.[^s1]
- **REST API:** Describe Global, sObject Describe, Basic Information, Rows, Rows by External ID, Layouts, Query, QueryAll and Search accept it.[^s2]
- **Apex REST:** the REST header can also be sent on calls to a custom Apex REST web service.[^s2] An example is `x-sfdc-packageversion-clientPackage: 1.0`.[^s2]

## How Salesforce picks the version

When a call doesn't send the header, the version set in Setup applies.[^s1] The SOAP guide gives the order of precedence for each WSDL. The first match wins.[^s3]

- **Enterprise WSDL:** first the header, then the package selections encoded in the endpoint URL (`/services/Soap/c/<api_version>/<ID>`) when the WSDL was generated, then the default enterprise package version settings.[^s3]
- **Partner WSDL:** first the header, then the package versions set on a Visualforce page making the call, then the default partner package version settings.[^s3]

Admins set the defaults in Setup under API, using **Configure Enterprise Package Version Settings** or **Configure Partner Package Version Settings**. These links appear only when at least one managed package is installed.[^s3] Installing a newer package version does not change those defaults.[^s3] Package versions take the form `major.minor.patch`, for example 2.1.3, but the SOAP header carries only major and minor numbers.[^s1][^s3]

## Gotchas

- **"Not Specified" means latest.** For the partner WSDL, choosing Not Specified makes calls follow the latest installed package version. Salesforce warns this can change behavior when the package is upgraded.[^s3]
- **Most clients send nothing.** Many API clients omit package version information, so the Setup defaults are what keep existing behavior stable. Review them before and after major package upgrades.[^s3]
- **2GP now counts too.** Since Summer '25, subscribers can use Version Settings for second-generation packages that were migrated from 1GP. Before that, only 1GP packages supported them.[^s4]
- **One namespace per REST header.** REST puts the namespace in the header name, so a client that depends on several packages sends one header per package.[^s2]

## When to use it

Send the header from any long-lived integration that reads or writes objects owned by a managed package, or calls the package's Apex REST endpoints, and pin it to the version you tested against.[^s1][^s2] Pinning the version in the client documents the dependency in code. Relying on org defaults leaves the dependency in Setup, where an admin can change it.[^s3] For ad hoc tools and data loaders that don't touch package logic, the Setup defaults are usually enough.[^s3]

## Connections

The header sits under `kt:soap-api`, which defines it, and `kt:salesforce-apis`, because REST exposes the same control.[^s1][^s2] It is **consumed by** `kt:rest-api` through the `x-sfdc-packageversion` header and by `kt:apex-rest-services`, which accept that header on custom endpoints.[^s2] It is **related** to `kt:first-generation-managed-packages` and `kt:second-generation-managed-packages`, whose versioned Apex behavior it selects;[^s4] to `kt:package-versioning-and-ancestry`, which defines the version numbers it refers to;[^s3] to `kt:api-version-lifecycle`, the separate API version pinned in the endpoint URL;[^s3] and to `kt:allornone-header`, another per-call SOAP header that integration clients set.

## Sources

[^s1]: Salesforce Developers, "PackageVersionHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_packageversionheader.htm (accessed 2026-12-26)
[^s2]: Salesforce Developers, "Package Version Header", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/headers-packageversion.html (accessed 2026-12-26)
[^s3]: Salesforce Developers, "Package Version Settings", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/calls_package_versions.htm (accessed 2026-12-26)
[^s4]: Salesforce Developers, "Version Apex Code Behavior", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_manpkgs_behavior.htm (accessed 2026-12-26)
