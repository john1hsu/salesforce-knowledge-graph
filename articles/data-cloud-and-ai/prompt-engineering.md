---
id: kt:prompt-engineering
type: ExternalConcept
title: Prompt Engineering
aliases: [prompt design, prompt writing, prompting techniques, few-shot prompting, chain-of-thought prompting]
domain: data-cloud-and-ai
summary: >-
  The practice of structuring and iterating the instructions, context, examples and constraints given to a large
  language model so it returns accurate, consistent output; on Salesforce it is applied mainly when writing Prompt
  Builder templates and Agentforce instructions grounded in CRM data.
release: "Winter '27"
status: concept
broader: [kt:generative-ai]
related: [kt:large-language-models, kt:retrieval-augmented-generation-in-salesforce, kt:agentforce]
relations:
  - {predicate: consumedBy, object: kt:prompt-builder}
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
  - {predicate: mitigates, object: kt:prompt-injection}
sources:
  - id: s1
    title: "Get Started with Prompts (Prompt Fundamentals)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/get-started-with-prompts
    type: official-learning
    accessed: 2026-12-20
  - id: s2
    title: "Write Better Prompts (Prompt Fundamentals)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/write-better-prompts
    type: official-learning
    accessed: 2026-12-20
  - id: s3
    title: "Improve Prompts Using Different Prompt Techniques (Prompt Engineering Techniques)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/prompt-engineering-techniques/improve-prompts-using-different-prompt-techniques
    type: official-learning
    accessed: 2026-12-20
  - id: s4
    title: "Applying Fundamentals of Prompt Engineering with Prompt Builder"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/07/applying-fundamentals-of-prompt-engineering-with-prompt-builder
    type: official-blog
    accessed: 2026-12-20
  - id: s5
    title: "Prompt Engineering for Salesforce Developers"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/12/prompt-engineering-for-salesforce-developers
    type: official-blog
    accessed: 2026-12-20
  - id: s6
    title: "Prompt Like a Pro: AI Prompt Writing for Salesforce Admins"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2025/prompt-like-a-pro-ai-prompt-writing-for-salesforce-admins
    type: official-blog
    accessed: 2026-12-20
created: 2026-12-20
---

# Prompt Engineering

Prompt engineering is the discipline of writing and refining the text input that tells a large language model (LLM) what to do. Salesforce's developer guidance describes a prompt as the text input that instructs an LLM, and treats crafting prompts as an iterative craft much like software engineering: you write, test, observe and revise.[^s5] Trailhead frames it simply: the clearer and more specific the prompt, the better the model's answer, and a vague prompt gets a vague response.[^s1]

On the Salesforce Platform the concept is not abstract. Every Prompt Builder template, every Agentforce topic instruction and every generative step in a flow is a prompt, and its quality decides whether the output is usable in front of a customer.[^s4][^s6]

## Anatomy of a prompt

Trailhead's Prompt Fundamentals module breaks a prompt into up to six components: role, context, task or goal, instructions, format and constraints. Not every prompt needs all six; a short rewrite request may need only a task and a format.[^s1] The Admins blog condenses this into a "power trio" of role, data and guardrails, and calls the data part grounding, which it says is critical for accuracy.[^s6]

Several writing practices recur across the Salesforce material:

- **Separate data from instructions.** Fencing record data in triple quotes tells the model the block is data to use, not commands to follow.[^s2]
- **Reference each input once.** Repeating the same data, such as overlapping merge fields in Prompt Builder, can produce inconsistent results.[^s2]
- **Say what not to do.** Guardrails such as "reply 'information not available' if data is missing" curb guessing.[^s6]
- **Test, iterate and document.** Prompts are revised against real records and recorded so a team can reuse them.[^s2]

## Techniques

Salesforce's Prompt Engineering Techniques module and developer blogs describe a common toolkit:[^s3][^s4]

- **Zero-shot (direct) prompts** give an instruction with no examples. They are quick but can be too broad for specific business tasks.[^s3][^s4]
- **Few-shot prompts** include a handful of worked examples so the model copies format, tone and domain style; the developer blog notes that usually 5–10 good examples improve results for common use cases.[^s3][^s4]
- **Chain-of-thought prompts** ask the model to reason through intermediate steps before answering, which suits multistep work such as lead qualification or case routing.[^s3][^s4]
- **Role-based prompts** assign a persona first, for example asking the model to act as a Salesforce expert or a service manager.[^s3][^s5]

The same module adds a lifecycle of develop, test, monitor and iterate, with monitoring done through the Einstein Trust Layer and Data 360 AI reporting.[^s3]

## How it applies on Salesforce

In Prompt Builder, grounding is done with merge fields and resources rather than pasted text. The developer blog shows templates that pull record inputs such as `{!$Input:Case.Contact.Name}`, related lists such as `{!$RelatedList:...}`, and Apex-supplied data such as `{!Apex:GetSimilarCases}`, combining them with few-shot examples and JSON output formats.[^s4] The Admins blog adds that flows and Apex can feed data into a template, and recommends chaining prompts or using flows rather than asking one prompt to do too much at once.[^s6]

## Limits and gotchas

- **Hallucination.** Missing context is where invented answers creep in; grounding and explicit "don't guess" guardrails reduce them.[^s6] Few-shot examples also help reduce incorrect output.[^s5]
- **Sensitive data.** The developer blog warns against putting customer-sensitive data into an LLM outside a trusted path.[^s5] Inside Salesforce, the Einstein Trust Layer masks sensitive data automatically and nothing is stored outside Salesforce.[^s6]
- **Model differences.** Prompts that work on one model may not transfer; the 2024 blog recommended a stronger model for reasoning-heavy chain-of-thought prompts, so retest after changing models.[^s4]
- **Human review.** Where accuracy matters, keep a human in the loop rather than trusting generated output blindly.[^s5]

## Connections

Prompt engineering sits under **generative AI** (`kt:generative-ai`) and is the way people steer **large language models** (`kt:large-language-models`).[^s5] It is **consumed by** `kt:prompt-builder`, whose templates are the platform's main place to apply it, and it ties to `kt:retrieval-augmented-generation-in-salesforce`, which supplies grounding context retrieved from data.[^s4] It **depends on** `kt:einstein-trust-layer` for data masking and monitoring, and the same separation of data from instructions helps **mitigate** `kt:prompt-injection`.[^s2][^s3][^s6] It is **related** to `kt:agentforce`, whose agent instructions and actions are prompts in practice.[^s4]

## Sources
[^s1]: Salesforce Trailhead, "Get Started with Prompts". https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/get-started-with-prompts (accessed 2026-12-20)
[^s2]: Salesforce Trailhead, "Write Better Prompts". https://trailhead.salesforce.com/content/learn/modules/prompt-fundamentals/write-better-prompts (accessed 2026-12-20)
[^s3]: Salesforce Trailhead, "Improve Prompts Using Different Prompt Techniques". https://trailhead.salesforce.com/content/learn/modules/prompt-engineering-techniques/improve-prompts-using-different-prompt-techniques (accessed 2026-12-20)
[^s4]: Mohith Shrivastava, "Applying Fundamentals of Prompt Engineering with Prompt Builder", Salesforce Developers Blog (2024-07-02). https://developer.salesforce.com/blogs/2024/07/applying-fundamentals-of-prompt-engineering-with-prompt-builder (accessed 2026-12-20)
[^s5]: Mohith Shrivastava, "Prompt Engineering for Salesforce Developers", Salesforce Developers Blog (2023-12-07). https://developer.salesforce.com/blogs/2023/12/prompt-engineering-for-salesforce-developers (accessed 2026-12-20)
[^s6]: Mike Gerholdt, "Prompt Like a Pro: AI Prompt Writing for Salesforce Admins", Salesforce Admins Blog (2025-05-13). https://admin.salesforce.com/blog/2025/prompt-like-a-pro-ai-prompt-writing-for-salesforce-admins (accessed 2026-12-20)
