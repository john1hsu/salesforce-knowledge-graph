---
id: kt:metadata-warnings-header
type: Feature
title: MetadataWarningsHeader
aliases: [Metadata Warnings Header, ignoreSaveWarnings, MetadataWarningsHeader SOAP header]
domain: integration
summary: >-
  The SOAP header, available from API version 35.0, that lets a metadata save through delete(), update() or
  upsert() succeed when it returns warnings but no errors. It has one boolean field, ignoreSaveWarnings. Without
  it, the Tooling API fails any metadata save that produces warnings and doesn't return them; the same opt-in is
  available to REST clients as an ignoreSaveWarnings HTTP request header.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:tooling-api, kt:allornone-header, kt:debugging-header, kt:session-header, kt:flow-builder]
relations:
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: consumedBy, object: kt:tooling-api}
sources:
  - id: s1
    title: "MetadataWarningsHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-header-metadatawarningsheader.html
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Allow Metadata Save Operations to Complete with Returned Warnings (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_metadata_save_warning.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "SOAP Headers for Tooling API (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/intro_api_tooling_soap_headers.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "SOAP Headers (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/soap-headers.html
    type: official-docs
    accessed: 2026-12-28
  - id: s5
    title: "Flow (Tooling API Objects, Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-flow.html
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# MetadataWarningsHeader

MetadataWarningsHeader is a SOAP header that lets you save metadata even when the save returns warnings.[^s1] It is one of the 19 headers in the SOAP API guide's header index, and it has been available since API version 35.0.[^s4][^s1] The Tooling API guide also lists it among its own SOAP headers, next to AllOrNoneHeader, AllowFieldTruncationHeader, CallOptions, DebuggingHeader, DisableFeedTrackingHeader, PackageVersionHeader and SessionHeader.[^s3]

## The problem it solves

By default, when a metadata save through the Tooling API produces warnings, the API fails the whole operation and does not return the warnings.[^s2] That is awkward for tools that write metadata such as flows, because a warning is advisory: it signals something worth reviewing, not something invalid. For objects that appear in both the Tooling API and Metadata API WSDLs, Salesforce lets the client ask for error-free saves to complete and come back with their warnings instead.[^s2]

## How it works

The header has a single field, `ignoreSaveWarnings`, of type boolean.[^s1] When it is true, metadata such as a flow saves even though warnings are returned; a save that has errors still fails.[^s1] The reference page doesn't state a default, but because the Tooling API fails warning-producing saves unless you opt in, treat the header as off until your client sets it.[^s1][^s2]

It applies to three calls: `delete()`, `update()` and `upsert()`.[^s1] REST clients get the same behavior by sending `ignoreSaveWarnings` as an HTTP request header, according to the Tooling API guide; that page gives no sample request, so confirm the exact form in a sandbox.[^s2]

## Typical use: saving flows

Flows are the case the documentation itself names.[^s1] The Tooling API Flow object supports `update()` and `upsert()`, and its `Metadata` field holds the flow definition that a client creates or changes.[^s5] Keep the Flow object's own rules in mind when you combine it with the header:

- Updating a flow version really deletes that version and creates a new one from it, with a new record ID, so don't cache the old ID.[^s5]
- You activate a flow by setting its `Status` field to active; the header only governs whether warnings block the save, not activation.[^s5]
- A flow version can be deleted only when it isn't active and has no paused interviews, and the header does not override that rule.[^s5]
- Flows built in the legacy Desktop Flow Designer can't be changed through the API at all, and managed-package flows expose no metadata except templates.[^s5]

## Limits and gotchas

- Errors always win: the header can't push through a save that has errors, only one with warnings.[^s1]
- `create()` isn't on the header's list of calls, so a brand-new component that raises warnings may still fail; the reference names only delete, update and upsert.[^s1]
- Ignoring warnings removes a safety net. Log the warnings the save returns and review them, rather than setting the flag everywhere and forgetting it.[^s2]
- The header belongs to API calls that write single metadata records. File-based deployments through the Metadata API's deploy call are a separate path not covered by this page.[^s1][^s3]

## When to use it

Use MetadataWarningsHeader in developer tools, IDE plugins and automation that edit flows or other metadata through the Tooling API, where a warning shouldn't stop an otherwise valid save.[^s1][^s2] Leave it off in pipelines where warnings should halt the process for human review.[^s2]

## Connections

- **broader → Salesforce APIs**: it is one of the SOAP request headers in the SOAP API guide.[^s4]
- **consumedBy → SOAP API, Tooling API**: both guides document it, and the Tooling API is where its default fail-on-warning behavior is described.[^s1][^s2][^s3]
- **related → Tooling API**: the API whose metadata saves it changes.[^s2]
- **related → AllOrNoneHeader, DebuggingHeader, SessionHeader**: sibling headers listed with it for the Tooling API.[^s3]
- **related → Flow Builder**: flows are the metadata the header's documentation uses as its example.[^s1][^s5]

## Sources

[^s1]: Salesforce Developers, "MetadataWarningsHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/sforce-api-header-metadatawarningsheader.html (accessed 2026-12-28)
[^s2]: Salesforce Developers, "Allow Metadata Save Operations to Complete with Returned Warnings", Tooling API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_metadata_save_warning.htm (accessed 2026-12-28)
[^s3]: Salesforce Developers, "SOAP Headers for Tooling API", Tooling API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/intro_api_tooling_soap_headers.htm (accessed 2026-12-28)
[^s4]: Salesforce Developers, "SOAP Headers", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/soap-headers.html (accessed 2026-12-28)
[^s5]: Salesforce Developers, "Flow", Tooling API Developer Guide. https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-flow.html (accessed 2026-12-28)
