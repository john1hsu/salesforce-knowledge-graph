---
id: kt:large-language-models
type: ExternalConcept
title: Large Language Models
aliases: [LLM, LLMs, large language model, foundation language models]
domain: data-cloud-and-ai
summary: >-
  Very large neural language models, with billions of parameters trained on huge text corpora to predict the next
  token, that understand and generate human-like text; in Salesforce they are the models Agentforce, Prompt Builder
  and the Models API call through the LLM gateway and the Einstein Trust Layer.
release: "Winter '27"
status: concept
broader: [kt:generative-ai, kt:artificial-intelligence]
related: [kt:ai-models, kt:models-api, kt:retrieval-augmented-generation-in-salesforce, kt:prompt-engineering]
relations:
  - {predicate: partOf, object: kt:generative-ai}
  - {predicate: consumedBy, object: kt:agentforce}
  - {predicate: consumedBy, object: kt:prompt-builder}
  - {predicate: consumedBy, object: kt:atlas-reasoning-engine}
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
sources:
  - id: s1
    title: "Learn the Basics of Large Language Models (Large Language Models)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/large-language-models/learn-the-basics-of-large-language-models
    type: official-learning
    accessed: 2026-12-13
  - id: s2
    title: "Learn How Salesforce Uses Large Language Models (Large Language Models)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/large-language-models/learn-how-salesforce-uses-large-language-models
    type: official-learning
    accessed: 2026-12-13
  - id: s3
    title: "Supported Models (Agentforce Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/supported-models.html
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "Language Models are Few-Shot Learners"
    publisher: arXiv:2005.14165, Tom B. Brown et al.
    url: https://arxiv.org/abs/2005.14165
    type: peer-reviewed
    accessed: 2026-12-13
created: 2026-12-13
---

# Large Language Models

A **large language model (LLM)** is a neural network trained on a very large body of text so that it can read a prompt and produce fluent, human-like text in reply. Salesforce's Trailhead describes LLMs as advanced models that understand and generate text, and notes that they work by predicting one token, such as a word or a character, at a time.[^s1] "Large" refers to scale: these models typically hold billions of parameters, the learned weights that encode patterns in the training data.[^s1] LLMs are the text-focused branch of generative AI and the engine behind most of the generative features in the Salesforce Platform.[^s1][^s2]

## How they work

Training starts with **pre-training**: the model repeatedly guesses the next piece of text in its corpus, compares its guess with the real text, and adjusts its parameters, cycling through this loop until its predictions become reliable.[^s1] A pre-trained model can then be **fine-tuned**, meaning it is trained further on a smaller, task-specific dataset to specialize it.[^s1] Trailhead gives a sense of growth over time: GPT-3 has around 175 billion parameters, and GPT-4 is estimated at 1.76 trillion.[^s1]

A key finding from the GPT-3 paper (Brown et al., 2020) is that scale changes how models are used. The authors trained a 175-billion-parameter autoregressive model, ten times larger than any earlier non-sparse language model, and showed that it could perform many tasks from a few examples in the prompt, with no gradient updates or fine-tuning.[^s4] This "few-shot" or in-context learning is why prompt design, rather than retraining, became the main way to steer an LLM. The same paper flagged weak spots: few-shot performance still struggled on some datasets, and training on large web corpora raised methodological problems.[^s4]

## Limits and gotchas

LLMs are statistical predictors, not databases of verified facts. Trailhead points to their heavy computational and environmental cost and to biases inherited from training data, and advises treating them as a tool rather than an infallible source of truth.[^s1] Two practical constraints matter in Salesforce specifically:

- Context size can shrink: when data masking is on, the Agentforce model guide limits context to 65,536 tokens.[^s3]
- Models are retired or rerouted over time, so pinning a specific model needs monitoring. The model guide lists older Claude and Gemini versions that now route to newer ones.[^s3]
- Beta models are marked as such and are meant for sandbox or development orgs only, not production use.[^s3]

## LLMs in Salesforce

Salesforce does not build its features around a single model. Its training explains that requests go through an LLM gateway and the **Einstein Trust Layer**, a series of gateways and retrieval steps that ground prompts in customer data using retrieval augmented generation and apply safety controls.[^s2] Customers reach models in three main ways: Salesforce-managed models, configured through the Models API or Prompt Builder; third-party models hosted inside Salesforce infrastructure, such as those from Amazon and Anthropic; and **bring your own LLM** (BYOLLM), where a customer connects a model they already license for use in custom prompt templates.[^s2]

As of Winter '27, the Agentforce developer guide says Anthropic and Amazon models run on Amazon Bedrock entirely within the Salesforce trust boundary, while other providers run in a shared trust zone or are reached directly through BYOLLM.[^s3] It describes the agent default ("Salesforce Default") as a managed mix of trusted models currently including GPT-4o, with an AWS-hosted alternative based on Anthropic Claude on Bedrock.[^s3] BYOLLM currently supports Amazon Bedrock, Azure OpenAI, OpenAI and Google Vertex AI, keeps Trust Layer features, and uses 30% fewer Einstein Requests.[^s3]

## Connections

LLMs are **part of** `kt:generative-ai` and sit under `kt:artificial-intelligence` more broadly.[^s1] On the platform they are **consumed by** `kt:agentforce`, its `kt:atlas-reasoning-engine` and `kt:prompt-builder`, and they are reached programmatically through `kt:models-api`.[^s2][^s3] Their safe use in Salesforce **depends on** `kt:einstein-trust-layer`, which grounds requests through `kt:retrieval-augmented-generation-in-salesforce`.[^s2] `kt:ai-models` is the Data 360 workspace where external LLMs are connected and managed, and `kt:prompt-engineering` covers the prompt design that few-shot learning made central.[^s2][^s4]

## Sources
[^s1]: Salesforce Trailhead, "Learn the Basics of Large Language Models". https://trailhead.salesforce.com/content/learn/modules/large-language-models/learn-the-basics-of-large-language-models (accessed 2026-12-13)
[^s2]: Salesforce Trailhead, "Learn How Salesforce Uses Large Language Models". https://trailhead.salesforce.com/content/learn/modules/large-language-models/learn-how-salesforce-uses-large-language-models (accessed 2026-12-13)
[^s3]: Salesforce Developers, "Supported Models (Agentforce Developer Guide)". https://developer.salesforce.com/docs/ai/agentforce/guide/supported-models.html (accessed 2026-12-13)
[^s4]: Tom B. Brown et al., "Language Models are Few-Shot Learners", arXiv:2005.14165. https://arxiv.org/abs/2005.14165 (accessed 2026-12-13)
