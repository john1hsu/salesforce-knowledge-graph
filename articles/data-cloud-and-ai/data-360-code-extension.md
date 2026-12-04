---
id: kt:data-360-code-extension
type: Feature
title: Data 360 Code Extension
aliases: [Code Extension, Data Cloud Code Extension, Code Extension Script, Code Extension Function, Data Custom Code, datacustomcode]
domain: data-cloud-and-ai
summary: >-
  A Data 360 feature that runs custom Python (PySpark) code in isolated compute inside Data 360: scripts power batch
  data transforms over data lake and data model objects, and functions customize search index processing such as
  chunking. Code is built locally with a Salesforce CLI plugin and Python SDK, tested in a sandbox and promoted with data kits.
release: "Winter '27"
status: current
broader: [kt:data-cloud]
related: [kt:data-lake-objects, kt:data-model-objects, kt:vector-search-in-data-cloud, kt:data-360-tagging-and-classification, kt:data-spaces]
relations:
  - {predicate: consumedBy, object: kt:data-transforms}
  - {predicate: dependsOn, object: kt:data-kits}
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:named-credentials}
  - {predicate: contrastsWith, object: kt:shield-platform-encryption}
sources:
  - id: s1
    title: "Code Extension in Data 360 (Data 360 Code Extension Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "Use Custom Scripts in Data 360"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/use-custom-script.html
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Deploy a Custom Script to Data 360 Sandbox by Using UI"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/deploy-custom-code.html
    type: official-docs
    accessed: 2026-12-04
  - id: s4
    title: "Get to Know Code Extension (Code Extension in Data 360)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/code-extension-in-data-360/get-to-know-code-extension
    type: official-learning
    accessed: 2026-12-04
  - id: s5
    title: "Advanced Code Extension PySpark Examples for Batch Data Transforms"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/advanced-code-extension-pyspark-examples-for-batch-data-transforms
    type: official-blog
    accessed: 2026-12-04
  - id: s6
    title: "Extend Data 360 with the Power of Code: Introducing Code Extension"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/extend-data-360-with-the-power-of-code-introducing-code-extension/
    type: news
    accessed: 2026-12-04
created: 2026-12-04
---

# Data 360 Code Extension

Code Extension lets developers bring their own Python logic into Data 360 when the declarative tools (visual batch transforms, formulas, calculated insights) cannot express a requirement. Data 360 runs the code in isolated compute next to the data, so teams can use libraries such as scikit-learn or difflib for jobs like windowed percentiles, text similarity or parsing raw XML into structured rows, without exporting data to an outside platform.[^s4] Salesforce's developer blog describes it as custom PySpark logic running against data lake objects (DLOs) and data model objects (DMOs) in an isolated Spark environment, and states that Code Extension for batch data transforms is GA.[^s5]

## Two kinds of code extension

- **Scripts** run as batch data transforms, on demand or on a schedule.[^s1]
- **Functions** plug into a search index pipeline, starting with custom chunking for search and AI retrieval.[^s1]

Salesforce's launch post frames scripts as reading and writing Data 360 objects, and says other languages besides Python may follow later.[^s6] A pilot customer read more than 139 million rows, applied custom decryption, and produced 65 million processed records in 17 minutes, according to the same post.[^s6]

## How it works

Developers author code locally in an IDE or notebook, using the Salesforce CLI with the Code Extension plugin and the Data Custom Code Python SDK.[^s2] The SDK exposes a client for reading and writing Data 360 objects. Running `sf data-code-extension script run` executes the Spark job in a local virtual environment that reads through the Connect API and prints results to the console. Running `sf data-code-extension script deploy` packages the code with Docker and uploads it as a transform and code extension pair.[^s5] Helper modules go in `payload/py-files/`, other bundled files such as a trained model go in `payload/files/`, and dependencies are declared in `requirements.txt`.[^s5]

The lifecycle is sandbox-first: validate locally against a sandbox org, deploy to a Data 360 sandbox (UI, API or CLI), check the deployment, build a batch data transform that calls the extension, run it and watch its run history.[^s2] Production delivery goes through a DevOps data kit; adding the batch transform pulls in its code extension automatically.[^s2] In the UI, an admin uploads the zipped package under Setup > Developer Tools > Code Extension, picks Python, the Script code type and the Batch Data Transform feature, then selects a compute size; deployment takes a few minutes.[^s3]

## Setup and permissions

The feature is available in Developer, Enterprise, Performance and Unlimited editions and needs the Data Cloud Architect permission set.[^s2] An admin turns it on in Data Cloud Setup through Feature Manager, which adds a Code Extension tab.[^s2] It is not supported in orgs that have Bring Your Own Key (BYOK) enabled.[^s1]

## Limits and gotchas

- The zipped deployment package must be less than 5 GB.[^s3]
- The deployment API name is at most 40 characters: letters, digits and single underscores.[^s3]
- Compute sizes run from Large (4 compute units per hour) to 4X-Large (32 compute units per hour).[^s3]
- Each size step doubles CPU cores and memory, and larger sizes consume more credits.[^s3]
- A script must read and write the same object family, DLO to DLO or DMO to DMO; DMO output must go to a transform-type DMO.[^s2]
- Governance tags on target objects must be assigned and audited by hand; they don't propagate yet.[^s2]
- All logs land in `DataCustomCodeLogs__dll` in the default data space, outside governance policies, so never log PII or credentials.[^s2]
- Data kits do not carry named credentials, so configure those separately in production.[^s2]
- Local runs sample the first 1,000 rows; deployed runs have no default read limit.[^s5]
- Partition skew and out-of-memory errors therefore often show up only on the deployed run.[^s5]

Deployed jobs also run under fixed memory, timeout and dependency-size limits that Salesforce documents in a separate considerations guide.[^s5]

## When to use it (and when not)

Reach for Code Extension when a transformation needs procedural logic, recursion (for example rolling up an account hierarchy), parsing of nested JSON or XML, or an ML model scored in-platform.[^s5] When a visual batch transform, formula or calculated insight can do the job, those avoid packaging, compute sizing and code maintenance.[^s4]

## Connections

Code Extension scripts are consumed by `kt:data-transforms`: a batch data transform is the runtime that executes them.[^s2] They read and write `kt:data-lake-objects` and `kt:data-model-objects`, and their output must be tagged by hand under `kt:data-360-tagging-and-classification`.[^s2] Functions extend the search index pipeline behind `kt:vector-search-in-data-cloud`.[^s1] Development is configured through the `kt:salesforce-cli`, promotion depends on `kt:data-kits`, and external calls rely on `kt:named-credentials` that must be recreated in production.[^s2] Because BYOK orgs cannot use it, it contrasts with key-management choices made under `kt:shield-platform-encryption`.[^s1] Logs are written to the default of the org's `kt:data-spaces`.[^s2]

## Sources
[^s1]: Salesforce Developers, "Code Extension in Data 360". https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide (accessed 2026-12-04)
[^s2]: Salesforce Developers, "Use Custom Scripts in Data 360". https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/use-custom-script.html (accessed 2026-12-04)
[^s3]: Salesforce Developers, "Deploy a Custom Script to Data 360 Sandbox by Using UI". https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/deploy-custom-code.html (accessed 2026-12-04)
[^s4]: Trailhead, "Get to Know Code Extension". https://trailhead.salesforce.com/content/learn/modules/code-extension-in-data-360/get-to-know-code-extension (accessed 2026-12-04)
[^s5]: Salesforce Developers Blog, "Advanced Code Extension PySpark Examples for Batch Data Transforms" (2026-10-06). https://developer.salesforce.com/blogs/2026/10/advanced-code-extension-pyspark-examples-for-batch-data-transforms (accessed 2026-12-04)
[^s6]: Salesforce, "Extend Data 360 with the Power of Code: Introducing Code Extension" (2026-07-02). https://www.salesforce.com/blog/extend-data-360-with-the-power-of-code-introducing-code-extension/ (accessed 2026-12-04)
