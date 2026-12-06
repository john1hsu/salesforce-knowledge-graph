---
id: kt:data-360-document-ai
type: Feature
title: Document AI (Data 360)
aliases: [Data 360 Document AI, Data Cloud Document AI, Document AI in Data 360, Salesforce intelligent document processing, Document AI schema configuration]
domain: data-cloud-and-ai
summary: >-
  The intelligent document processing capability of Data 360 (formerly Data Cloud). It uses LLMs and OCR to extract
  fields defined in a schema configuration from PDFs and images, either in batch into data lake objects or on demand
  through a REST API that Flow, Apex and Agentforce can call.
release: "Winter '27"
status: current
broader: [kt:data-cloud]
related: [kt:unstructured-data-in-data-cloud, kt:data-lake-objects, kt:data-model-objects, kt:agentforce, kt:flow-builder]
relations:
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
  - {predicate: dependsOn, object: kt:external-client-apps}
  - {predicate: queriedWith, object: kt:apex}
  - {predicate: consumedBy, object: kt:agent-actions}
  - {predicate: dependsOn, object: kt:digital-wallet}
  - {predicate: contrastsWith, object: kt:agentforce-data-library}
sources:
  - id: s1
    title: "Data 360 Document AI"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/fundamentals/guide/data360-document-ai
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "Get Started with Document AI in Data 360"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/document-ai-in-data-360/get-started-document-ai
    type: official-learning
    accessed: 2026-12-06
  - id: s3
    title: "Process Unstructured Data with Document AI"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/08/process-unstructured-data-with-document-ai
    type: official-blog
    accessed: 2026-12-06
  - id: s4
    title: "Integrate Data Cloud's Document AI with Agentforce"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/09/integrate-data-clouds-document-ai-with-agentforce
    type: official-blog
    accessed: 2026-12-06
  - id: s5
    title: "Step 1 - Create a Document AI Schema Config (Build a Loan Prequalification Agent with Document AI)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/loan-agent/guide/aes-create-document-ai-schema-config.html
    type: official-docs
    accessed: 2026-12-06
created: 2026-12-06
---

# Document AI (Data 360)

Document AI is the intelligent document processing (IDP) capability built into Data 360, the platform formerly called Data Cloud. It reads unstructured or semi-structured files such as invoices, purchase orders, contracts, bank statements and resumes, and returns the fields you asked for as structured data.[^s1][^s2] Salesforce's architect guidance describes it as combining OCR, large language models, prompt-driven language processing and multimodal handling of images embedded in PDFs.[^s1] The extracted values can be joined with CRM data, used in calculated insights, written back to records, or consumed by an agent during a conversation.[^s2]

## How it works

Everything starts with a **schema configuration**: the list of fields to extract, each with a type and a natural-language instruction. You build it in the Data 360 app under unstructured data processing, upload sample documents, pick a model, let auto-extraction propose fields or define them yourself, test against the samples, and save it under an API name.[^s4][^s5] A schema can be created **with a source object**, defined over files already registered in an unstructured data model object, or **without a source object**, for on-demand use from Flow, Apex and Agentforce.[^s3][^s4] In the loan-agent developer guide, for example, a bank-statement schema extracts a monthly salary string and two booleans for existing home and auto loans; the guide recommends Gemini 2.0 Flash for PDF analysis.[^s5]

The schema is then used in one of two pipelines:

- **Batch**: processes the document set behind an unstructured data model object and persists the results as data lake objects, which you map to data model objects for identity resolution, insights and activation.[^s1][^s3]
- **Transactional (API)**: one request sends a file (as base64 data or a file reference) plus the schema, and the response returns the extracted fields as JSON synchronously; fields that are not found come back null.[^s1][^s3]

Source files can come from Amazon S3, Google Cloud Storage or files uploaded to Salesforce records.[^s1][^s2] The REST endpoint sits under the Data 360 Connect API path `ssot/document-processing/actions/extract-data`, and the caller authenticates through an external client app using OAuth.[^s3][^s4] Trailhead's hands-on example shows the usual pattern: a flow hands an uploaded purchase order to an Apex class, the class calls Document AI, parses the JSON, and the flow updates the Opportunity.[^s2] For agents, the configuration is exposed through an invocable Apex method so that an Agentforce agent can extract data, such as skills from a resume, mid-conversation.[^s4]

## Limits and gotchas

The figures below come from the Salesforce architect guide and were checked for Winter '27.[^s1]

- **File types**: PDF and image files (JPEG, PNG), including handwritten documents; password-protected or permission-restricted PDFs aren't supported.[^s1]
- **Size**: up to 10 MB per request; larger files are rejected, and dense multi-page documents can also hit the LLM context window.[^s1]
- **Schema shape**: up to 50 root-level fields, with nested objects up to three levels deep in batch mode with a source object.[^s1]
- **Throughput**: 50 extraction calls per minute per tenant, with typical latency of 5 to 15 seconds, so callers should allow at least 30 seconds before timing out.[^s1]
- **Versioning**: editing a schema after a batch is scheduled leaves in-flight documents on the old version.[^s1]

An earlier developer blog quoted a context limit of under 20 MB and listed Word documents as a future format. Treat the architect guide as the current reference.[^s3][^s1] Accuracy is not guaranteed. The guide suggests using confidence scores to send low-confidence results to a human reviewer, and using one schema per document type rather than one schema for everything.[^s1] Processing consumes Data 360 credits drawn from the Digital Wallet, so set consumption alerts before you run large batches.[^s1]

## When to use it (and when not)

Use Document AI when documents are the system of record for facts you need as fields, when layouts vary too much for templates, or when the output has to feed Data 360 or an agent. It is a poor fit for data that is already structured or for fixed-layout machine-generated files that cheaper parsing can handle. High-stakes decisions should not rely on it without human review.[^s1] Extraction is also not the same job as answering questions from documents: the developer blog lists retrieval-augmented generation as a separate access mode, distinct from the API and batch extraction paths.[^s3]

## Connections

Document AI is a feature of `kt:data-cloud` and builds on the unstructured-data machinery in `kt:unstructured-data-in-data-cloud`. Its batch output lands in `kt:data-lake-objects` and is harmonized into `kt:data-model-objects`.[^s1] LLM calls pass through the gateway governed by `kt:einstein-trust-layer`. Note that document files sent as multimodal input are not PII-masked.[^s1] API access depends on `kt:external-client-apps`. The usual integration surfaces are `kt:apex` and `kt:flow-builder`, with `kt:agent-actions` exposing extraction to `kt:agentforce`.[^s2][^s4] Credits come from `kt:digital-wallet`.[^s1] It contrasts with `kt:agentforce-data-library`, which grounds agents in indexed documents, whereas Document AI returns typed fields defined in a schema.[^s3][^s5]

## Sources
[^s1]: Salesforce Architects, "Data 360 Document AI". https://architect.salesforce.com/docs/architect/fundamentals/guide/data360-document-ai (accessed 2026-12-06)
[^s2]: Trailhead, "Get Started with Document AI in Data 360". https://trailhead.salesforce.com/content/learn/modules/document-ai-in-data-360/get-started-document-ai (accessed 2026-12-06)
[^s3]: Salesforce Developers Blog, "Process Unstructured Data with Document AI" (2025-08-19). https://developer.salesforce.com/blogs/2025/08/process-unstructured-data-with-document-ai (accessed 2026-12-06)
[^s4]: Salesforce Developers Blog, "Integrate Data Cloud's Document AI with Agentforce" (2025-09-11). https://developer.salesforce.com/blogs/2025/09/integrate-data-clouds-document-ai-with-agentforce (accessed 2026-12-06)
[^s5]: Salesforce Developers, "Step 1 - Create a Document AI Schema Config". https://developer.salesforce.com/docs/ai/loan-agent/guide/aes-create-document-ai-schema-config.html (accessed 2026-12-06)
