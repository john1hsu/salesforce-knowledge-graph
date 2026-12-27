---
id: kt:agentforce-guardrails
type: SecurityControl
title: Agentforce Guardrails
aliases: [agent guardrails, AI guardrails in Agentforce, Agentforce trust patterns]
domain: data-cloud-and-ai
summary: >-
  The layered rules that bound what an Agentforce agent may do: global policies (AUP, AI AUP, model containment),
  agent type and subagent (topic) scope, natural-language instructions, action and data access, the Einstein Trust
  Layer, escalation to humans, and monitoring.
release: "Winter '27"
status: current
broader: [kt:agentforce]
related: [kt:agentforce-subagents, kt:agent-actions, kt:agentforce-observability, kt:agent-development-lifecycle]
relations:
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
  - {predicate: mitigates, object: kt:prompt-injection}
  - {predicate: configuredVia, object: kt:agent-script}
  - {predicate: configuredVia, object: kt:agentforce-subagents}
sources:
  - id: s1
    title: "Understanding Agentforce Guardrails and Trust Patterns (Trusted Agentic AI)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/trusted-agentic-ai/explore-agentforce-guardrails-and-trust-patterns
    type: official-learning
    accessed: 2026-11-29
  - id: s2
    title: "Define the Agent Guardrails (Agentforce: Agent Planning)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-planning/define-the-agent-guardrails
    type: official-learning
    accessed: 2026-11-29
  - id: s3
    title: "AI Guardrails: A Guide to Responsible AI"
    publisher: Salesforce
    url: https://www.salesforce.com/welcome-to-the-agentic-enterprise/ai-guardrails/
    type: official-blog
    accessed: 2026-11-29
  - id: s4
    title: "Best Practices for Secure Agentforce Implementation"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/best-practices-for-secure-agentforce-implementation/
    type: official-blog
    accessed: 2026-11-29
exam_checked: 2026-12-27
created: 2026-11-29
---

# Agentforce Guardrails

Agentforce guardrails are the boundaries that keep an autonomous agent doing only the job it was built for. Trailhead frames them as natural-language rules that set the operational boundaries of each agent, backed by platform mechanisms such as harm and toxicity detection in the Einstein Trust Layer.[^s2] They are not one feature or Setup page: they are a stack of policies, configuration choices and runtime controls that admins own and that leadership typically signs off.[^s1]

## The layers

Salesforce describes guardrails at two levels. **Platform guardrails** apply globally across products: the Acceptable Use Policy, the AI Acceptable Use Policy (which bars AI from making legal or other important decisions without a human making the final call), and model containment policies that can limit which data a model can reach.[^s1] **Agentforce guardrails** are rules and best practices tailored to a specific cloud, product and business use, including ethical guardrails against hallucination and security guardrails against threats such as prompt injection.[^s1]

Inside an agent, guardrails are configured through the same building blocks that define its behaviour:[^s1][^s4]

- **Agent type.** Prebuilt types carry their own rules; Service Agent uses its instructions to decide when to hand off to a human.[^s1]
- **Subagents (topics).** Topic classification limits the agent to the jobs it was designed for, which Trailhead lists as a pattern for reducing hallucinations.[^s1]
- **Instructions.** Rules written as "Always…", "Never…", "If x, then y…" or "As a first step…" tell the agent what it must and must not do.[^s1]
- **Actions and data.** Limiting the agent's access and splitting public actions from private ones that need identity verification narrows what a manipulated agent could do.[^s1][^s4]

Salesforce's security guidance recommends that private actions sit behind a customer verification topic, so sensitive topics and actions stay locked until the user is verified.[^s4] It also applies data access, governance and minimization so the agent sees only the data the role needs.[^s4]

## Runtime protections

At run time the Einstein Trust Layer supplies data grounding, zero data retention with third-party LLM providers, toxicity detection that flags potentially harmful responses, and AI monitoring through event logs.[^s1] Salesforce's guide adds data masking before data reaches an LLM and audit logging of agent actions.[^s3] The security blog lists three guardrail mechanisms together: supervisory LLMs that watch prompts and responses, the Trust Layer, and the agent's instructions.[^s4]

Because instructions are interpreted by a model, Salesforce points to **Agent Script** when steps must be deterministic, since it fixes which steps an agent can take and in what order.[^s3] For evidence that guardrails work, **Agentforce Observability** reports session traces, instruction adherence and toxicity scores, and the Agentforce Gateway applies enterprise policy to calls to external tools and data.[^s3]

## Escalation and human oversight

Human handoff is itself a guardrail. Trailhead's planning guidance says to describe in the agent's instructions the keywords, language or requests that should trigger escalation, to pass a summary of the conversation to the service rep, and to define escalation criteria as a business rule.[^s2] Other recommended patterns include telling users plainly that they are talking to AI, a welcome message that sets expectations, caps on how often an agent sends emails with an opt-out, and copying a manager or using an oversight dashboard on agent-led outreach.[^s1][^s2]

## Gotchas

- Natural-language instructions guide a model; they don't enforce anything. Put must-happen logic in Agent Script, permissions or action design.[^s3]
- Guardrails depend on data permissions being understood and enforced; Trailhead lists unenforced access as a core data risk.[^s2]
- Public channels draw spam and adversarial prompts, so pair agent rules with authentication, session timeouts and input sanitization.[^s4]
- Test guardrails in a sandbox and document them for audits before activating an agent.[^s2]

## Connections

Guardrails are part of `kt:agentforce` and lean on the `kt:einstein-trust-layer` for masking, toxicity detection and zero retention.[^s1][^s3] They are configured through `kt:agentforce-subagents` (scope and instructions), `kt:agent-actions` (what the agent can do) and `kt:agent-script` (deterministic steps).[^s1][^s3] They help mitigate `kt:prompt-injection`, are monitored with `kt:agentforce-observability`, and should be defined and tested as part of the `kt:agent-development-lifecycle`.[^s1][^s2][^s3]

## Sources
[^s1]: Salesforce Trailhead, "Understanding Agentforce Guardrails and Trust Patterns". https://trailhead.salesforce.com/content/learn/modules/trusted-agentic-ai/explore-agentforce-guardrails-and-trust-patterns (accessed 2026-11-29)
[^s2]: Salesforce Trailhead, "Define the Agent Guardrails". https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-planning/define-the-agent-guardrails (accessed 2026-11-29)
[^s3]: Salesforce, "AI Guardrails: A Guide to Responsible AI". https://www.salesforce.com/welcome-to-the-agentic-enterprise/ai-guardrails/ (accessed 2026-11-29)
[^s4]: Salesforce, "Best Practices for Secure Agentforce Implementation". https://www.salesforce.com/blog/best-practices-for-secure-agentforce-implementation/ (accessed 2026-11-29)
