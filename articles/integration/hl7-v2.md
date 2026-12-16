---
id: kt:hl7-v2
type: ExternalConcept
title: HL7 Version 2 (HL7 v2)
aliases: [HL7 v2, HL7 v2.x, HL7 V2 messaging, HL7 Version 2 Messaging Standard, HL7 v2.3]
domain: integration
summary: >-
  HL7 International's event-triggered, delimiter-encoded messaging standard for exchanging clinical and administrative
  data between healthcare systems; Salesforce Health Cloud documents how to map HL7 v2.3 messages to its objects, and
  MuleSoft supplies connectors to parse them.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns]
related: [kt:mulesoft-anypoint-platform, kt:anypoint-mq, kt:event-driven-architecture, kt:hipaa]
relations:
  - {predicate: contrastsWith, object: kt:fhir}
  - {predicate: consumedBy, object: kt:health-cloud}
sources:
  - id: s1
    title: "HL7 Version 2.8, Chapter 2: Control"
    publisher: HL7
    url: https://www.hl7.eu/HL7v2x/v28/std28/ch02.html
    type: standards-body
    accessed: 2026-12-16
  - id: s2
    title: "Health Data Standards and Terminologies: A Tutorial - Version 2 (V2)"
    publisher: U.S. National Library of Medicine
    url: https://www.nlm.nih.gov/oet/ed/healthdatastandards/03-300.html
    type: government
    accessed: 2026-12-16
  - id: s3
    title: "HL7 v2.3 Messages Supported in Salesforce Standard Objects (Health Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.health_cloud_object_reference.meta/financial_services_cloud_object_reference/map_hl7_messages.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "HL7 v2.3 Segments Supported in Salesforce Standard Objects (Health Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/industries/health-cloud-dev-guide/guide/map-hl7-segments.html
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "HL7 EDI Connector 5.0"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/hl7-connector/latest/
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "HL7 Version 2 to FHIR (v1.0.0, STU 1): Introduction"
    publisher: HL7 International
    url: https://hl7.org/fhir/uv/v2mappings/introduction.html
    type: standards-body
    accessed: 2026-12-16
  - id: s7
    title: "Health Cloud HL7 v2 ORU Listener - Implementation Template"
    publisher: MuleSoft (Anypoint Exchange)
    url: https://anypoint.mulesoft.com/exchange/org.mule.examples/hls-sfdc-oru-listener/
    type: official-docs
    accessed: 2026-12-16
  - id: s8
    title: "Storing HL7 Observation Results (ORU) Data in the Packaged EHR Data Model (Health Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/industries/health-cloud-dev-guide/guide/hl7-oru.html
    type: official-docs
    accessed: 2026-12-16
created: 2026-12-16
---

# HL7 Version 2 (HL7 v2)

HL7 Version 2 is the messaging standard that hospital systems use to tell each other that something happened: a patient was admitted, a test was ordered, a result came back. The US National Library of Medicine (NLM) calls it the most used health information exchange standard in the United States, and cites an HL7 product brief reporting use by 95% of US healthcare organizations.[^s2] For Salesforce teams it is a format in which electronic health record (EHR) data can arrive, to be mapped into Health Cloud objects.[^s3][^s7]

## How it works

A real-world **trigger event** creates the need to send data, and the sending system emits a **message**, the unit of transfer. A message is a defined sequence of **segments**, each identified by a three-character code. Segments hold fields, and fields can hold components and subcomponents.[^s1] NLM's sample result message, `ORU^R01`, opens with an MSH header and carries PID (patient), OBR (observation request) and OBX (observation) segments.[^s2]

The classic encoding is delimited text. Version 2.8 recommends `|` between fields, `^` between components, `~` for repetitions, `\` as the escape character and `&` for subcomponents. Each segment ends with a carriage return, which cannot be changed. The MSH segment states the encoding characters and the version in use.[^s1]

Receivers answer with acknowledgments in one of two modes:

- **Original mode** returns an application-level answer: AA (accepted), AE (error) or AR (rejected).[^s1]
- **Enhanced mode** separates the accept acknowledgment, which means the message is safely stored, from the application result. Its commit codes are CA, CE and CR.[^s1]

## HL7 v2 in Salesforce

The Health Cloud Developer Guide says Salesforce standard objects support ADT, ORM, ORU, MDM, VXU and RDE messages from systems based on **HL7 v2.3**. It supplies mappings, segment by segment.[^s3] Examples include:[^s4]

| Segment | Main Salesforce targets[^s4] |
|---|---|
| PV2 (additional visit information) | ClinicalEncounter |
| OBX (observation) | CareObservation |
| AL1 (allergy) | AllergyIntolerance |
| ORC (common order) | ClinicalServiceRequest, MedicationRequest |
| RXA (pharmacy administration) | PatientImmunization, Medication |

The mappings tell you where data goes; something still has to receive and parse the feed. MuleSoft's **HL7 EDI Connector** 5.0 reads and writes v2.x messages, ships schemas from 2.1 to 2.8.1 and generates acknowledgments. It is a Premium connector that needs a purchased HL7 license and Mule 4.6.24 or later.[^s5] MuleSoft also publishes a Health Cloud ORU listener template. It accepts messages over HTTP or MLLP, acknowledges immediately, and uses Anypoint MQ so that processing can continue reliably afterwards.[^s7]

## Limits and gotchas

- **Two target models.** The older packaged EHR data model stores OBX data in EhrObservation, while the standard-object mapping uses CareObservation. Confirm which model the org uses before building.[^s4][^s8]
- **Version mismatch.** Salesforce's published mapping targets v2.3, while MuleSoft's connector handles many later versions, so a newer feed needs its own mapping review.[^s3][^s5]
- **Incomplete detail.** The messages page names MDM as supported but gives no segment list for it, unlike the other message types.[^s3]
- **Local variation.** Codes starting with Z are reserved for locally defined segments, so each interface can carry content the standard never describes.[^s1] NLM notes that v2 relies on agreements between the parties and is often heavily customized.[^s2]
- **Acknowledgment is not completion.** An enhanced-mode accept code confirms only safe storage, so track application errors separately.[^s1]

## When to use it (and when not)

Accept HL7 v2 when the source system already emits it, especially for event feeds such as admissions, orders and results.[^s2][^s3] Put middleware in front of Salesforce to handle parsing, acknowledgment and queuing, as MuleSoft's template does.[^s7]

When the other side can offer FHIR, weigh that first for new resource-based exchange. The two can also be bridged. HL7's v2-to-FHIR guide, a trial-use specification at version 1.0.0, maps segments, data types and vocabulary to FHIR R4. It maps the base standard only: it leaves out Z-segment data and local variations, and warns that some v2 codes have no FHIR counterpart.[^s6] Budget time for site-specific mapping.

## Connections

HL7 v2 sits under `kt:integration-patterns` as an external message contract.[^s1] It **contrasts with** `kt:fhir`, HL7's resource-based standard, to which HL7 publishes mappings.[^s6] It is **consumed by** `kt:health-cloud`, whose developer guide maps v2.3 messages to standard objects.[^s3] `kt:mulesoft-anypoint-platform` provides the connector, and `kt:anypoint-mq` backs reliable acquisition in the ORU template.[^s5][^s7] Its trigger events, where a real-world occurrence prompts a message, relate it to `kt:event-driven-architecture`.[^s1] `kt:hipaa` is related because these messages carry identifiable patient data, such as the PID segment.[^s2]

## Sources

[^s1]: HL7, "HL7 Version 2.8, Chapter 2: Control". https://www.hl7.eu/HL7v2x/v28/std28/ch02.html (accessed 2026-12-16)
[^s2]: U.S. National Library of Medicine, "Health Data Standards and Terminologies: A Tutorial - Version 2 (V2)". https://www.nlm.nih.gov/oet/ed/healthdatastandards/03-300.html (accessed 2026-12-16)
[^s3]: Salesforce Developers, "HL7 v2.3 Messages Supported in Salesforce Standard Objects (Health Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.health_cloud_object_reference.meta/financial_services_cloud_object_reference/map_hl7_messages.htm (accessed 2026-12-16)
[^s4]: Salesforce Developers, "HL7 v2.3 Segments Supported in Salesforce Standard Objects (Health Cloud Developer Guide)". https://developer.salesforce.com/docs/industries/health-cloud-dev-guide/guide/map-hl7-segments.html (accessed 2026-12-16)
[^s5]: MuleSoft Documentation, "HL7 EDI Connector 5.0". https://docs.mulesoft.com/hl7-connector/latest/ (accessed 2026-12-16)
[^s6]: HL7 International, "HL7 Version 2 to FHIR (v1.0.0, STU 1): Introduction". https://hl7.org/fhir/uv/v2mappings/introduction.html (accessed 2026-12-16)
[^s7]: MuleSoft (Anypoint Exchange), "Health Cloud HL7 v2 ORU Listener - Implementation Template". https://anypoint.mulesoft.com/exchange/org.mule.examples/hls-sfdc-oru-listener/ (accessed 2026-12-16)
[^s8]: Salesforce Developers, "Storing HL7 Observation Results (ORU) Data in the Packaged EHR Data Model (Health Cloud Developer Guide)". https://developer.salesforce.com/docs/industries/health-cloud-dev-guide/guide/hl7-oru.html (accessed 2026-12-16)
