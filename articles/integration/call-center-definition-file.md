---
id: kt:call-center-definition-file
type: Feature
title: Call Center Definition File
aliases: [call center definition, CTI call center definition file, call center XML file, Salesforce call center import file]
domain: integration
summary: >-
  The XML file that defines a Salesforce Call Center for a particular CTI softphone: its callCenter, section and item
  elements carry required settings such as the internal name, adapter URL and softphone size. It is imported in Setup
  and, like Open CTI itself, is deprecated and retires in February 2028 in favour of Salesforce Voice.
release: "Winter '27"
status: deprecated
broader: [kt:open-cti]
related: [kt:canvas-apps, kt:visualforce, kt:lightning-service-console, kt:health-cloud]
relations:
  - {predicate: partOf, object: kt:open-cti}
  - {predicate: replacedBy, object: kt:salesforce-voice}
  - {predicate: integratesWith, object: kt:canvas-apps}
sources:
  - id: s1
    title: "Call Center Definition Files (Open CTI Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file.html
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "Call Center Definition File Format (Open CTI Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-xml.html
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Required Call Center Elements and Attributes (Open CTI Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-required.html
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "Specify Values for item Elements (Open CTI Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-item.html
    type: official-docs
    accessed: 2026-12-24
  - id: s5
    title: "Sample Call Center Definition File (Open CTI Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-sample.html
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "Configure Open CTI for Crisis Support Center Management (Health Cloud Administration)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.health_cloud.meta/null/admin_crisis_center_configure_open_cti.htm
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Call Center Definition File

A call center definition file is the configuration file that tells Salesforce how a Call Center works with one
particular CTI softphone. It lists a set of fields and values, and the first call center for a given softphone must be
created by importing the adapter's definition file into Salesforce; later call centers for the same softphone can be
cloned from that first one.[^s1] Teams that build or change their own softphone must write or adjust the file
themselves, for example to add a field holding a backup server's IP address and port.[^s1]

**Lifecycle:** the file belongs to Open CTI, which is in maintenance mode, deprecated and unavailable for newly created
Agentforce Service orgs, and scheduled for retirement in February 2028. Salesforce recommends Salesforce Voice
instead.[^s1]

## How it works

The file is plain XML, written in any text or XML editor, built from three nested elements.[^s1] A `callCenter` element
represents one call center phone system and holds one or more `section` elements; each `section` groups related fields
and holds one or more `item` elements; each `item` is a single field, such as a primary server IP or an international
dialing prefix.[^s2] An item's value sits between its tags, for example a `reqInternalName` item containing
`MyCallCenter`.[^s4]

Sections and items share the same attributes.[^s2] `sortOrder` is required and must run from 0 with no gaps, so three
siblings use 0, 1 and 2. `name` is required, alphanumeric only and at most 40 characters; names starting with `req` are
reserved for Salesforce's required sections and items. `label` is optional and can be any UTF-8 string of up to 1,000
characters.[^s2] Custom adapter or softphone code refers to sections and items by their names.[^s2]

Salesforce's samples put the required items in a `reqGeneralInfo` section and dialing prefixes (outside line, long
distance, international) in a `reqDialingOptions` section.[^s5] The required items are:[^s3]

- `reqInternalName`: the unique database identifier, sortOrder 0, up to 40 alphanumeric characters, starting with a letter.[^s3]
- `reqDisplayName`: the name users see, sortOrder 1, up to 1,000 UTF-8 characters.[^s3]
- `reqAdapterUrl`: where the softphone is hosted; relative URLs such as a Visualforce page path are allowed.[^s3]
- `reqUseApi`: `true` when the call center uses Open CTI.[^s3]
- `reqSoftphoneHeight` and `reqSoftphoneWidth`: the softphone size in pixels.[^s3]
- `reqCanvasApiName` and `reqCanvasNamespace`: needed only when Canvas apps are added, and not supported in Lightning.[^s3]

## Importing and maintaining it

An admin imports the file from Setup by searching Quick Find for Call Centers and clicking Import. The same Setup area
is then used to add users through Manage Call Center Users and to edit the softphone layout. Importing needs the
Customize Application permission, while adding users needs Manage Call Centers.[^s6] Only `reqInternalName` must be
filled in inside the file; every other item value can be changed in Salesforce after the import.[^s4] The sample file
notes that for `reqGeneralInfo`, `reqInternalName` and `reqDisplayName` only the label may be changed, not the sort
order.[^s5]

## Limits and gotchas

- `reqInternalName` must be unique across all call centers in the org, so give each adapter's file its own internal name before importing.[^s3]
- Lightning requires `reqSalesforceCompatibilityMode` set to `Lightning` or `Classic_and_Lightning`, because the default is `Classic`.[^s1]
- Lightning softphones must be 240–2,560 pixels high and 200–1,920 pixels wide, and the adapter URL should use https.[^s3]
- The format is strict: `sortOrder` values must start at 0 with no gaps, names allow no punctuation, and custom names can't start with `req`.[^s2]

## When to use it (and when not)

Use it only to keep an existing Open CTI integration running or to adjust one, such as changing the adapter URL when
the softphone host moves, or resizing the panel for Lightning.[^s3][^s4] For a new telephony design, don't build on
it: Open CTI is closed to new Agentforce Service orgs and has a fixed retirement date, and Salesforce points teams to
Salesforce Voice.[^s1]

## Connections

The file is **part of** `kt:open-cti`, whose call centers it defines, and shares its deprecation, so it is **replaced
by** `kt:salesforce-voice`.[^s1] It **integrates with** `kt:canvas-apps` through the canvas API name and namespace items,
which Canvas can use to override the adapter URL.[^s3] Its adapter URL can point to a `kt:visualforce` page, and the
Lightning size and compatibility settings govern how the softphone appears in apps such as the
`kt:lightning-service-console`.[^s3] `kt:health-cloud` uses the same import steps to set up its Crisis Support Center
Management softphone.[^s6]

## Sources

[^s1]: Salesforce Developers, "Call Center Definition Files" (Open CTI Developer Guide). https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file.html (accessed 2026-12-24)
[^s2]: Salesforce Developers, "Call Center Definition File Format" (Open CTI Developer Guide). https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-xml.html (accessed 2026-12-24)
[^s3]: Salesforce Developers, "Required Call Center Elements and Attributes" (Open CTI Developer Guide). https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-required.html (accessed 2026-12-24)
[^s4]: Salesforce Developers, "Specify Values for item Elements" (Open CTI Developer Guide). https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-item.html (accessed 2026-12-24)
[^s5]: Salesforce Developers, "Sample Call Center Definition File" (Open CTI Developer Guide). https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-sample.html (accessed 2026-12-24)
[^s6]: Salesforce Developers, "Configure Open CTI for Crisis Support Center Management" (Health Cloud Administration). https://developer.salesforce.com/docs/atlas.en-us.health_cloud.meta/null/admin_crisis_center_configure_open_cti.htm (accessed 2026-12-24)
