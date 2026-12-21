---
id: kt:opentelemetry
type: ExternalConcept
title: OpenTelemetry
aliases: [OTel, OTLP telemetry, OpenTelemetry Protocol signals]
domain: platform-architecture
summary: >-
  An open, vendor-neutral observability framework that defines APIs, SDKs, semantic conventions and a collector for
  traces, metrics and logs; on the Salesforce side it is the native telemetry format of Heroku Fir and a direct export
  option in Mule runtime 4.11 and later.
release: "Winter '27"
status: concept
broader: [kt:observability]
related: [kt:heroku, kt:kubernetes, kt:anypoint-monitoring, kt:agentforce-observability]
relations:
  - {predicate: consumedBy, object: kt:heroku-fir}
  - {predicate: consumedBy, object: kt:mule-runtime-engine}
sources:
  - id: s1
    title: "Overview (OpenTelemetry Specification)"
    publisher: OpenTelemetry project
    url: https://opentelemetry.io/docs/specs/otel/overview/
    type: standards-body
    accessed: 2026-12-21
  - id: s2
    title: "OpenTelemetry Concepts and Heroku"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/opentelemetry-concepts-and-heroku
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Heroku Telemetry"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/heroku-telemetry
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "OpenTelemetry Support in Mule Runtime"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/mule-runtime/latest/otel-support
    type: official-docs
    accessed: 2026-12-21
created: 2026-12-21
---

# OpenTelemetry

OpenTelemetry (OTel) is an open-source observability framework that standardizes how software produces and ships telemetry. Its specification groups client libraries into **signals**: tracing, metrics, logs and baggage. The signals work independently but share one common subsystem, context propagation.[^s1] For a Salesforce architect, OTel matters because it is the built-in telemetry format of Heroku's Fir generation and an export option in current Mule runtimes, so it is the common thread when tracing a request across Heroku apps, MuleSoft APIs and outside services.[^s2][^s4]

## How it works

The specification separates the **API** from the **SDK**. The API is the public interface that instrumentation code calls; the SDK is the implementation behind it. Instrumentation authors must reference only the API, never an SDK package, so a library can be instrumented once and wired to any backend later.[^s1] Each signal ships four kinds of package: API, SDK, semantic conventions and contrib.[^s1]

Context propagation is what turns isolated spans into an end-to-end trace. Propagators serialize the span context and baggage into carriers such as HTTP headers, and the propagators API currently defines one type, the text-map propagator.[^s1] A **resource** records the entity that produced the telemetry, such as a service or host.[^s1] The **Collector** receives telemetry and exports it to one or more backends, and can run as a local agent or as a standalone collector service.[^s1]

## On Heroku Fir

Fir supports OTel's trace, metric and log signals over the OTLP protocol.[^s2] The platform itself emits dyno metrics, routing traces, router logs, runtime logs, runtime events and release events, and it converts each app's stdout and stderr into OTLP logs automatically.[^s2] For custom telemetry, an app uses an ordinary OTel SDK and exports OTLP to localhost on port 4317 (gRPC) or 4318 (HTTP). Heroku's telemetry services forward the data to a central collector, and context propagation works without extra setup.[^s2] Telemetry stays inside the Fir space, which helps with data-residency designs.[^s2]

Outbound delivery uses **telemetry drains**, available only to Fir apps and spaces. A drain can be attached at app or space level with `heroku telemetry:add`, drains are additive, and each one can carry all supported signals or only selected ones.[^s3] Unlike Cedar, Fir lets drains for different contexts be combined.[^s3]

## In Mule runtime

Mule runtime can export OTel data directly. Traces and logs need Mule 4.11.0 or later, metrics need 4.12.0 or later, and this Direct Telemetry Stream is limited to the Advanced and Titanium tiers.[^s4] Every component execution becomes a span alongside its flow span; HTTP Listener flows produce server spans and HTTP Request flows produce client spans.[^s4] Mule receives and propagates context in the W3C Trace Context format, which requires HTTP Connector 1.8 or later.[^s4] Exported logs include application, domain and runtime server logs, stamped with trace and span IDs, and failed spans carry exception events.[^s4]

## Limits and gotchas

- Heroku telemetry drains work only on Fir-generation apps and spaces, so Cedar designs can't rely on them.[^s3]
- Mule's direct OTel export depends on runtime version, HTTP Connector version and subscription tier, so check all three first.[^s4]
- Instrument against the OTel API, not an SDK, or swapping backends later means rewriting code.[^s1]
- Traces break at any hop that doesn't propagate context, so every service in the path needs a compatible propagator.[^s1][^s4]

## When to use it

Use OTel when an architecture spans several runtimes and the team wants one vendor-neutral trace across them, for example an Experience Cloud call that goes through a MuleSoft API to a Heroku Fir service.[^s2][^s4] Because the format is open, the same data can go to whichever observability tool the customer already runs, through Fir drains or Mule's exporter.[^s3][^s4]

## Connections

OpenTelemetry is a concrete standard for **observability**, its broader concept.[^s1] It is **consumed by Heroku Fir**, which uses it as its native telemetry format, and by the **Mule runtime engine**, which can stream its traces, logs and metrics through it.[^s2][^s4] Fir's use of it relates OTel to **Heroku** as a whole and to **Kubernetes**, the orchestration layer underneath Fir.[^s2][^s3] On the MuleSoft side it sits beside **Anypoint Monitoring**, the platform's built-in monitoring, as the route to third-party tools; **Agentforce Observability** is the related Salesforce feature for watching agents.[^s4]

## Sources
[^s1]: OpenTelemetry project, "Overview" (OpenTelemetry Specification). https://opentelemetry.io/docs/specs/otel/overview/ (accessed 2026-12-21)
[^s2]: Heroku Dev Center, "OpenTelemetry Concepts and Heroku". https://devcenter.heroku.com/articles/opentelemetry-concepts-and-heroku (accessed 2026-12-21)
[^s3]: Heroku Dev Center, "Heroku Telemetry". https://devcenter.heroku.com/articles/heroku-telemetry (accessed 2026-12-21)
[^s4]: MuleSoft Documentation, "OpenTelemetry Support in Mule Runtime". https://docs.mulesoft.com/mule-runtime/latest/otel-support (accessed 2026-12-21)
