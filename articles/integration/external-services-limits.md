---
id: kt:external-services-limits
type: Limit
title: External Services Limits
aliases: [External Services system limits, External Services allocations, External Service registration limits, OpenAPI schema size limit]
domain: integration
summary: >-
  The per-org caps on Salesforce External Services: 700 registrations, 3,000 active operations and 3,000 active
  objects (10,000 each when inactive ones are counted), 400,000 object properties, schema sizes of 10,000,000
  characters for JSON and 3,000,000 for YAML, and a 100 MB file upload or download size.
release: "Winter '27"
status: current
broader: [kt:external-services, kt:governor-limits]
related: [kt:named-credentials, kt:flow-http-callout, kt:apex-callouts, kt:callout-timeout-handling]
relations:
  - {predicate: partOf, object: kt:external-services}
  - {predicate: contrastsWith, object: kt:api-request-limits}
sources:
  - id: s1
    title: "System Limits (External Services)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.external_services_schema_def_limits.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-29
  - id: s2
    title: "Submit an API Spec With a Relative URL"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.external_services_register_relative.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "ExternalServiceRegistration (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_externalserviceregistration.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "Define an API Specification for an External Service (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/content/learn/modules/external-services/define-a-schema-for-an-external-service
    type: official-learning
    accessed: 2026-12-29
  - id: s5
    title: "External Services & API Updates | Learn MOAR Spring '23"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/01/external-services-api-updates-learn-moar-spring-23
    type: official-blog
    accessed: 2026-12-29
created: 2026-12-29
---

# External Services Limits

External Services turns an OpenAPI description of a REST API into invocable actions and Apex types, so its limits are mostly about how much API description an org can hold rather than how many calls it can make. Salesforce publishes them as a single **System Limits** table that applies per org in Enterprise, Performance, Unlimited and Developer Editions, in Lightning Experience.[^s1] The figures below were verified against that table for Winter '27.

## The system limits table

- **Registrations**: at most 700 External Service registrations per org.[^s1]
- **Schema size**: 10,000,000 characters (10.0 MB) for a JSON schema and 3,000,000 characters (3.0 MB) for a YAML schema.[^s1]
- **Active operations**: 3,000 per org; active plus inactive operations together are capped at 10,000.[^s1]
- **Active objects**: 3,000 per org; active plus inactive objects together are capped at 10,000.[^s1]
- **Object properties**: 400,000 in total per org.[^s1]
- **Files**: a file sent or received through an External Services action can be up to 100 MB.[^s1]

The registration wizard repeats the operation and object caps when an admin selects operations: up to 3,000 operations and 3,000 active objects per org.[^s2]

## How the counting works

An **active operation** is one the admin selects when registering or editing a schema, and an **inactive object** is one that no active operation or active parent object refers to.[^s1] The trap is that inactive items still count. Salesforce states that inactive operations and objects count against the system limits, which is why the totals of 10,000 exist next to the active caps of 3,000.[^s1] Unselecting operations therefore frees active capacity but not total capacity; only trimming the schema itself does.

To see where an org stands, open the External Services home page in Setup, which shows counters for the sum of active and inactive operations and objects.[^s1] Salesforce added these usage gauges in Spring '23, when it also revised and expanded the limits so that every operation of a large spec can be chosen within one registration.[^s5]

## Schema rules that behave like limits

A registration stores an OpenAPI 2.0.x or 3.0.x schema, in JSON or YAML, in the `ExternalServiceRegistration` metadata type.[^s3] Its `systemVersion` field records which generation of parsing rules applies: version 2 added limits on object and operation name length, and version 3 derives developer names automatically within 80 characters.[^s3]

Trailhead warns that registration can fail when a spec exceeds the file size limit or the limit on the total number of objects or actions.[^s4] Large public APIs are the usual cause, so the standard fix is to cut the spec down to the paths the org needs before uploading it.[^s4]

## Design guidance

Treat the 10,000 totals as the real budget. Before registering a big vendor API, count its operations and schemas, and register a trimmed copy instead of the full document.[^s1][^s4] Choose JSON over YAML for very large specs, since the JSON ceiling is more than three times higher.[^s1] Watch the registration count as well: Flow's HTTP Callout action generates an External Service registration behind the scenes, so callouts built in Flow Builder add registrations alongside those created by hand.[^s5] Finally, remember that the table caps stored definitions and file sizes; it sets no allowance for how often the generated actions may be called.[^s1]

## Connections

These limits are **part of** `kt:external-services` and belong to the wider family of `kt:governor-limits` (both broader).[^s1] Each registration points to a `kt:named-credentials` entry for its endpoint and authentication, so the two are configured together.[^s3] `kt:flow-http-callout` is related because each HTTP Callout action creates a registration that counts here.[^s5] The generated actions make outbound calls, so they sit beside coded `kt:apex-callouts` and the patterns in `kt:callout-timeout-handling`. The table **contrasts with** `kt:api-request-limits`, which count inbound API calls to Salesforce rather than the outbound API definitions an org stores.[^s1]

## Sources

[^s1]: Salesforce Help, "System Limits" (External Services). https://help.salesforce.com/s/articleView?id=sf.external_services_schema_def_limits.htm&language=en_US&type=5 (accessed 2026-12-29)
[^s2]: Salesforce Help, "Submit an API Spec With a Relative URL". https://help.salesforce.com/s/articleView?id=platform.external_services_register_relative.htm&language=en_US&type=5 (accessed 2026-12-29)
[^s3]: Salesforce Developers, "ExternalServiceRegistration". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_externalserviceregistration.htm (accessed 2026-12-29)
[^s4]: Trailhead, "Define an API Specification for an External Service". https://trailhead.salesforce.com/en/content/learn/modules/external-services/define-a-schema-for-an-external-service (accessed 2026-12-29)
[^s5]: Salesforce Developers Blog, "External Services & API Updates | Learn MOAR Spring '23". https://developer.salesforce.com/blogs/2023/01/external-services-api-updates-learn-moar-spring-23 (accessed 2026-12-29)
