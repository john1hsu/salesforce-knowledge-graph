---
id: kt:aws-lambda
type: Product
title: AWS Lambda
aliases: [Amazon Lambda, Lambda functions, Salesforce Voice Lambda functions]
domain: integration
summary: >-
  Amazon Web Services' serverless, pay-per-use compute service that runs event-driven functions without server
  management; in the Salesforce ecosystem it powers Salesforce Voice's Amazon Connect call handling and is a common
  AWS-side consumer of Salesforce events delivered through Event Relay and Amazon EventBridge.
release: "Winter '27"
status: current
broader: [kt:serverless-computing, kt:cloud-computing]
related: [kt:event-relay, kt:telephony-integration-api, kt:event-driven-architecture, kt:platform-events, kt:salesforce-functions]
relations:
  - {predicate: integratesWith, object: kt:amazon-connect}
  - {predicate: integratesWith, object: kt:amazon-eventbridge}
  - {predicate: consumedBy, object: kt:salesforce-voice}
sources:
  - id: s1
    title: "What is AWS Lambda? (AWS Lambda Developer Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
    type: partner
    accessed: 2026-12-02
  - id: s2
    title: "Lambda quotas (AWS Lambda Developer Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
    type: partner
    accessed: 2026-12-02
  - id: s3
    title: "Using the Salesforce Voice Lambda Functions for Amazon Connect (Salesforce Voice with Telephony Providers Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.voice_developer_guide.meta/voice_developer_guide/voice_lambda_overview.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "InvokeTelephonyIntegrationApiFunction Lambda Function (Salesforce Voice with Telephony Providers Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.voice_developer_guide.meta/voice_developer_guide/voice_lambda_invoketelephonyintegration.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s5
    title: "Salesforce Event Relay is Generally Available"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/10/salesforce-event-relay-is-generally-available
    type: official-blog
    accessed: 2026-12-02
  - id: s6
    title: "Cloud Programming Simplified: A Berkeley View on Serverless Computing (UCB/EECS-2019-3)"
    publisher: University of California, Berkeley, EECS Department
    url: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2019/EECS-2019-3.html
    type: academic
    accessed: 2026-12-02
created: 2026-12-02
---

# AWS Lambda

AWS Lambda is Amazon Web Services' serverless compute service: you upload code, and AWS takes care of the servers, capacity provisioning, scaling and patching underneath it.[^s1] Its classic form is the event function, a handler wired to a trigger such as Amazon API Gateway, Amazon S3, Amazon SQS or Amazon EventBridge, billed per request plus GB-seconds of execution with no upfront commitment.[^s1] Berkeley researchers describe this serverless model as one that hands nearly all system administration to the cloud provider, and they predicted it would come to dominate cloud computing.[^s6] For Salesforce teams, Lambda shows up in two places: inside Salesforce Voice contact centers built on Amazon Connect, and as AWS-side compute that reacts to Salesforce events.[^s3][^s5]

## How it works

Each invocation runs on its own, and Lambda scales out automatically by creating and destroying execution environments as traffic changes. By default, one environment handles one request at a time.[^s1] Environments can be reused between calls (a warm start), but state isn't guaranteed to survive, so functions should treat local memory as disposable.[^s1] Besides event functions, AWS now also documents Lambda Web Functions, which are HTTP servers with an HTTPS endpoint provided by the service, and Lambda MicroVMs, isolated environments for running untrusted or AI-generated code.[^s1]

## Lambda in Salesforce Voice

When an Amazon Connect instance is provisioned with Salesforce Voice, Salesforce supplies a set of Lambda functions in that instance. You can call them from your own Amazon Connect contact flows.[^s3] They cover call creation, real-time transcription, syncing contact records to the VoiceCall object, generic Salesforce REST calls, Contact Lens processing, voicemail, post-call analysis and real-time alerts. Some of them, such as the disconnect clean-up and alert functions, are triggered by EventBridge rules or CloudWatch alarms instead of flows.[^s3] The workhorse is **InvokeTelephonyIntegrationApiFunction**. A contact flow passes it a `methodName` such as `createVoiceCall`, `executeOmniFlow` or `routeVoiceCall`, and the function calls the matching Voice integration API and returns the response to the flow.[^s4] Custom VoiceCall fields can be filled by setting contact attributes with an `sfdc-` prefix before the Lambda call.[^s4] One function, JwtTokenRotatorFunction, generates a JWT and stores it in AWS Secrets Manager, so Amazon Connect can authenticate to Salesforce for real-time streaming.[^s3]

## Lambda with Event Relay

Event Relay delivers platform events and Change Data Capture events from Salesforce to Amazon EventBridge without custom middleware. EventBridge rules then filter the events and route them to targets.[^s5] The Event Relay GA announcement names Lambda as one of the custom AWS services that event-driven Apex and flows can reach this way. It also points out that Lambda and Step Functions can pass events on to services beyond EventBridge's built-in targets.[^s5] Events can flow back to Salesforce through an EventBridge API destination, which makes a bidirectional event loop possible.[^s5]

## Limits and gotchas

The AWS Lambda quotas page currently lists these limits:[^s2]

- Timeout: up to 1,800 seconds (30 minutes) per invocation; memory 128 MB to 10,240 MB in 1-MB steps.[^s2]
- Concurrency: 1,000 concurrent executions per Region by default, which can be raised.[^s2]
- Payloads: 6 MB each for a synchronous request and response, and 1 MB for an asynchronous invocation.[^s2]
- Packages: 50 MB zipped and 250 MB unzipped (including layers), or a container image of up to 10 GB.[^s2]
- Ephemeral `/tmp` storage of 512 MB to 10,240 MB, and 4 KB total for environment variables.[^s2]

Cold starts matter for synchronous, user-facing paths. Salesforce warns that an unloaded InvokeTelephonyIntegrationApiFunction can make a contact flow time out, and it documents how to keep the function warm.[^s4]

## When to use it (and when not)

Lambda fits request-response and event-driven work such as APIs, data processing and automation.[^s1] In Salesforce terms, that means running code on the AWS side of an integration: reacting to relayed Salesforce events, or extending Amazon Connect call handling.[^s3][^s5] It isn't a place to keep state, because environments are recycled. Long-running or untrusted workloads belong in the other Lambda compute types or in other services.[^s1]

## Connections

AWS Lambda sits under `kt:serverless-computing` and `kt:cloud-computing`, the function-as-a-service model the Berkeley report analyses.[^s6] It **integrates with** `kt:amazon-connect`, whose contact flows call the Salesforce-provided functions, and is **consumed by** `kt:salesforce-voice`.[^s3] Those functions call `kt:telephony-integration-api` on Salesforce.[^s4] It also **integrates with** `kt:amazon-eventbridge`, the event bus that `kt:event-relay` feeds with `kt:platform-events`, a textbook `kt:event-driven-architecture` integration.[^s5] It is related to `kt:salesforce-functions`, Salesforce's own retired function-as-a-service offering, which teams may meet when they compare where to run integration code.[^s6]

## Sources

[^s1]: Amazon Web Services, "What is AWS Lambda?" (AWS Lambda Developer Guide). https://docs.aws.amazon.com/lambda/latest/dg/welcome.html (accessed 2026-12-02)
[^s2]: Amazon Web Services, "Lambda quotas" (AWS Lambda Developer Guide). https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html (accessed 2026-12-02)
[^s3]: Salesforce Developers, "Using the Salesforce Voice Lambda Functions for Amazon Connect". https://developer.salesforce.com/docs/atlas.en-us.voice_developer_guide.meta/voice_developer_guide/voice_lambda_overview.htm (accessed 2026-12-02)
[^s4]: Salesforce Developers, "InvokeTelephonyIntegrationApiFunction Lambda Function". https://developer.salesforce.com/docs/atlas.en-us.voice_developer_guide.meta/voice_developer_guide/voice_lambda_invoketelephonyintegration.htm (accessed 2026-12-02)
[^s5]: Sasha Golubova, "Salesforce Event Relay is Generally Available", Salesforce Developers Blog, 2022-10-31. https://developer.salesforce.com/blogs/2022/10/salesforce-event-relay-is-generally-available (accessed 2026-12-02)
[^s6]: E. Jonas et al., "Cloud Programming Simplified: A Berkeley View on Serverless Computing", UCB/EECS-2019-3, 2019. https://www2.eecs.berkeley.edu/Pubs/TechRpts/2019/EECS-2019-3.html (accessed 2026-12-02)
