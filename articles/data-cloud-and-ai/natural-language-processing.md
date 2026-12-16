---
id: kt:natural-language-processing
type: ExternalConcept
title: Natural Language Processing
aliases: [NLP, natural language understanding, NLU, natural language generation, NLG, computational language processing]
domain: data-cloud-and-ai
summary: >-
  The branch of artificial intelligence that lets computers understand, interpret and generate human language,
  through tasks such as intent detection, sentiment analysis and named entity recognition; in Salesforce it
  underlies Einstein Bots intents and the language models behind Agentforce.
release: "Winter '27"
status: concept
broader: [kt:artificial-intelligence]
related: [kt:generative-ai, kt:einstein-copy-insights, kt:retrieval-augmented-generation-in-salesforce, kt:unstructured-data-in-data-cloud]
relations:
  - {predicate: partOf, object: kt:artificial-intelligence}
  - {predicate: consumedBy, object: kt:einstein-bots}
  - {predicate: consumedBy, object: kt:agentforce}
  - {predicate: dependsOn, object: kt:machine-learning}
  - {predicate: enables, object: kt:large-language-models}
sources:
  - id: s1
    title: "Get to Know Natural Language Processing (Natural Language Processing Basics)"
    publisher: "Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics/get-to-know-natural-language-processing
    type: official-learning
    accessed: 2026-12-16
  - id: s2
    title: "Learn About Natural Language Parsing (Natural Language Processing Basics)"
    publisher: "Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics/learn-about-natural-language-parsing
    type: official-learning
    accessed: 2026-12-16
  - id: s3
    title: "What is Natural Language Processing (NLP)?"
    publisher: "Stanford HAI"
    url: https://hai.stanford.edu/ai-definitions/what-is-nlp
    type: academic
    accessed: 2026-12-16
  - id: s4
    title: "Introduction to Salesforce Einstein Language"
    publisher: "Salesforce Developers"
    url: https://developer.salesforce.com/docs/analytics/einstein-vision-language/guide/einstein-language.html
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "Write Utterances for Einstein Bots"
    publisher: "Salesforce Help"
    url: https://help.salesforce.com/s/articleView?id=sf.bots_service_intent_manual_utterance.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Attention Is All You Need"
    publisher: "arXiv:1706.03762, Ashish Vaswani et al."
    url: https://arxiv.org/abs/1706.03762
    type: peer-reviewed
    accessed: 2026-12-16
created: 2026-12-16
---

# Natural Language Processing

Natural language processing (NLP) is the branch of AI concerned with getting computers to understand, interpret and generate human language. Stanford HAI describes it as a blend of computational linguistics, machine learning and deep learning applied to text and speech.[^s3] Familiar uses include translation, chatbots, voice assistants, summarization, spell checking and extracting information from documents.[^s3]

The field has two complementary halves. **Natural language understanding (NLU)** turns unstructured text into structured meaning a program can act on. **Natural language generation (NLG)** goes the other way and produces language, including code, from a structured or internal representation.[^s1]

## From rules to transformers

Trailhead traces NLP to the 1950s, when the Turing Test was proposed and early machine translation was attempted with limited success.[^s1] The approach then changed several times:

- **1960s to 1980s:** rule-based systems accepted commands and simple conversation, followed by knowledge-based systems that combined linguistic rules with domain knowledge.[^s1]
- **1990s and early 2000s:** statistical, data-driven methods became popular as the web made large volumes of text available for research.[^s1]
- **Since about 2009:** neural networks and deep learning have dominated, and end-to-end models have largely displaced explicit structures such as parse trees.[^s1]

A turning point within that last period was the 2017 paper that introduced the Transformer, a network built on attention alone, without recurrence or convolutions. It scored 28.4 BLEU on the WMT 2014 English-to-German translation benchmark, more than 2 BLEU above the previous best results.[^s6]

## How text is analyzed

Classic NLP breaks language into parts, a process called parsing. **Syntactic** steps deal with structure:[^s2]

- **Segmentation and tokenization** split text into sentences, then into words, word parts or characters. This is fairly simple in English but harder in Thai, Chinese or German.[^s2]
- **Stemming and lemmatization** reduce words to a base form. Lemmatization considers the part of speech, so it can tell the "leaves" you rake from "leaves" meaning departs.[^s2]
- **Part-of-speech tagging** labels each word as a noun, verb and so on.[^s2]
- **Named entity recognition (NER)** picks out people, places, dates and organizations.[^s2]

**Semantic** steps deal with meaning:[^s2]

- **Sentiment analysis** classifies text as positive, negative or neutral.[^s2]
- **Intent analysis** works out what the writer wants, for example that "I can't log in to my account" is a request for access help.[^s2]
- **Context analysis** uses surrounding text to settle phrases with several possible meanings.[^s2]

## NLP in the Salesforce ecosystem

**Einstein Bots** show the classic intent approach. An admin supplies sample customer phrases, called utterances, for a dialog. Until the intent model's minimum number of utterances is reached, the bot relies on exact matching; after that, the admin can turn on Einstein to apply NLP to the intent.[^s5] The minimum differs by model, duplicate utterances are dropped, and emoji, capitals and punctuation are ignored in training.[^s5]

**Einstein Language** offered NLP as APIs: Sentiment, Intent for custom categories such as case routing, and NER.[^s4] Salesforce's documentation says the product is being retired. Subscriptions could not be renewed after May 1, 2024, existing ones run to the end of their order term, and customers are told to move to another solution first.[^s4] New designs should not depend on it.

**Large language models** now cover many of these tasks with one model. Because natural language is unstructured, Trailhead notes that techniques such as retrieval-augmented generation are needed to connect a company's data to an LLM.[^s1]

## Limits and gotchas

- **Ambiguity is inherent:** multiple word meanings, homophones and misplaced modifiers are hard for machines to resolve.[^s2]
- **Real input is messy:** misspellings, mumbling, accents and dialects all make interpretation harder, so test with genuine customer phrasing.[^s2]
- **Language coverage is uneven:** most research has focused on English, and features follow suit. Einstein Sentiment, for instance, supports only English, while Einstein Intent supports several languages.[^s2][^s4]
- **More data is not always better:** extra utterances often improve a bot's accuracy, but Salesforce warns that too many or too few can change the output.[^s5]

## When a narrow technique is enough

A fixed classification, such as tagging sentiment or routing a case by intent, has a small set of allowed answers, which makes it straightforward to test.[^s4] Open-ended work, such as summarizing, answering questions or drafting replies, calls for generation.[^s1] Architects should decide which of the two a requirement needs before choosing a product.

## Connections

NLP is **part of** `kt:artificial-intelligence` and today **depends on** `kt:machine-learning`, chiefly deep learning.[^s1][^s3] Its neural turn **enables** `kt:large-language-models`, which drive the text side of `kt:generative-ai`.[^s1][^s6] It is **consumed by** `kt:einstein-bots` for intent matching, and by `kt:agentforce`, since autonomous customer-service agents are among Trailhead's examples of NLP at work.[^s1][^s5] `kt:einstein-copy-insights` applies language analysis to marketing subject lines. `kt:retrieval-augmented-generation-in-salesforce` and `kt:unstructured-data-in-data-cloud` address the problem of making free text usable alongside structured records.[^s1]

## Sources

[^s1]: Trailhead, "Get to Know Natural Language Processing (Natural Language Processing Basics)". https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics/get-to-know-natural-language-processing (accessed 2026-12-16)
[^s2]: Trailhead, "Learn About Natural Language Parsing (Natural Language Processing Basics)". https://trailhead.salesforce.com/content/learn/modules/natural-language-processing-basics/learn-about-natural-language-parsing (accessed 2026-12-16)
[^s3]: Stanford HAI, "What is Natural Language Processing (NLP)?". https://hai.stanford.edu/ai-definitions/what-is-nlp (accessed 2026-12-16)
[^s4]: Salesforce Developers, "Introduction to Salesforce Einstein Language". https://developer.salesforce.com/docs/analytics/einstein-vision-language/guide/einstein-language.html (accessed 2026-12-16)
[^s5]: Salesforce Help, "Write Utterances for Einstein Bots". https://help.salesforce.com/s/articleView?id=sf.bots_service_intent_manual_utterance.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s6]: arXiv:1706.03762, Ashish Vaswani et al., "Attention Is All You Need". https://arxiv.org/abs/1706.03762 (accessed 2026-12-16)
