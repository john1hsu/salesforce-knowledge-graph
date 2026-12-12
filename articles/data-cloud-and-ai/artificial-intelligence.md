---
id: kt:artificial-intelligence
type: ExternalConcept
title: Artificial Intelligence
aliases: [AI, artificial intelligence systems, AI system]
domain: data-cloud-and-ai
summary: >-
  The field of building machine-based systems that, for a given set of objectives, produce outputs such as
  predictions, recommendations, decisions or content with varying levels of autonomy; it spans machine learning,
  deep learning, natural language processing, computer vision and generative AI, and underlies Salesforce's
  predictive Einstein features and Agentforce.
release: "Winter '27"
status: concept
broader: [kt:computer-science]
related: [kt:generative-ai, kt:einstein-prediction-builder, kt:einstein-trust-layer, kt:ai-models]
relations:
  - {predicate: hasPart, object: kt:machine-learning}
  - {predicate: hasPart, object: kt:natural-language-processing}
  - {predicate: consumedBy, object: kt:agentforce}
sources:
  - id: s1
    title: "Artificial Intelligence Risk Management Framework (AI RMF 1.0): Executive Summary"
    publisher: National Institute of Standards and Technology (NIST AI Resource Center)
    url: https://airc.nist.gov/airmf-resources/airmf/0-ai-rmf-1-0
    type: standards-body
    accessed: 2026-12-12
  - id: s2
    title: "Artificial Intelligence (AI) Coined at Dartmouth"
    publisher: Dartmouth College
    url: https://home.dartmouth.edu/about/artificial-intelligence-ai-coined-dartmouth
    type: academic
    accessed: 2026-12-12
  - id: s3
    title: "Data Fundamentals for AI: Discover AI Techniques and Applications"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai/discover-ai-techniques-and-applications
    type: official-learning
    accessed: 2026-12-12
  - id: s4
    title: "Salesforce AI Associate Certification Prep: Review AI Fundamentals"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cert-prep-salesforce-ai-associate/review-ai-fundamentals
    type: official-learning
    accessed: 2026-12-12
  - id: s5
    title: "Salesforce AI Associate Certification Prep: Get Started"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cert-prep-salesforce-ai-associate/get-started-with-salesforce-ai-associate-certification-prep
    type: official-learning
    accessed: 2026-12-12
created: 2026-12-12
---

# Artificial Intelligence

Artificial intelligence (AI) is the broad field of making machines learn and reason in ways that resemble human thinking; Trailhead describes it as the expansive effort to make machines "learn and think like humans."[^s3] For governance work, the most useful definition is NIST's: an AI system is an engineered or machine-based system that, for a given set of objectives, generates outputs such as predictions, recommendations or decisions, and that is built to operate with varying levels of autonomy.[^s1] NIST notes that it adapted this wording from the OECD Recommendation on AI (2019) and ISO/IEC 22989:2022, so the same definition lines up with international standards that customers and auditors already use.[^s1]

## Origins

Dartmouth College traces the field to the 1956 Dartmouth Summer Research Project on Artificial Intelligence, a workshop organized by John McCarthy and widely regarded as the birth of AI as a research discipline.[^s2] The proposal behind it rested on the conjecture that learning, and any other feature of intelligence, could in principle be described precisely enough for a machine to simulate it.[^s2] That framing — intelligence as something that can be specified and computed — still separates AI from ordinary rules-based automation.

## Main techniques

Trailhead's data fundamentals module groups modern AI into a handful of overlapping technologies:[^s3]

- **Machine learning** applies mathematical algorithms to data to find insights and make predictions.[^s3]
- **Deep learning** is a kind of machine learning built on neural networks with many layers.[^s3]
- **Natural language processing (NLP)** and **large language models** let machines interpret and produce human language.[^s3]
- **Computer vision** lets machines interpret images and video; **robotics** lets them carry out physical tasks.[^s3]

Machine learning itself is usually split by how a model learns. In supervised learning a model learns from labelled examples so it can classify or predict new records; in unsupervised learning it finds groupings and hidden structure in unlabelled data; and in reinforcement learning an agent improves by trial and error to maximise a reward.[^s3] The same unit distinguishes **predictive AI**, which forecasts outcomes or classifies data, from **generative AI**, which creates new content, and warns about overfitting, underfitting and bias that come from poor training data.[^s3]

## Trustworthy AI

Because AI outputs influence decisions, NIST's AI Risk Management Framework sets out characteristics of trustworthy systems: valid and reliable; safe; secure and resilient; accountable and transparent; explainable and interpretable; privacy-enhanced; and fair, with harmful bias managed.[^s1] The framework organises risk work into four functions — govern, map, measure and manage — which gives architects a vendor-neutral vocabulary for reviewing any AI feature, including those in Salesforce.[^s1]

## AI in the Salesforce ecosystem

Salesforce treats AI fundamentals as baseline knowledge. The AI Associate certification prep lists core AI concepts, the components of AI systems, and the types of AI (NLP, deep learning, generative and predictive AI) as one exam section.[^s4] That section is 17% of the exam; ethical considerations (39%) and data for AI (36%) together make up most of the rest, and AI capabilities in CRM account for 8%.[^s5] The exam has 40 questions and a 65% passing score.[^s5] The heavy weighting on ethics and data reflects the point that model quality depends on data quality and that bias is a data problem first.[^s3][^s5]

## Connections

AI is a branch of **computer science** and the parent concept of **generative AI**, which Trailhead contrasts with predictive AI as the branch that creates new content.[^s3] Its parts include **machine learning** and **natural language processing**, the techniques Trailhead lists as the building blocks of AI applications.[^s3] Predictive features such as **Einstein Prediction Builder** and the **AI Models** workspace sit on the predictive side of that split, while **Agentforce** builds on large language models; the AI Associate exam tests how such AI capabilities appear in CRM.[^s3][^s5] The **Einstein Trust Layer** is Salesforce's control point for the trustworthiness concerns NIST describes, such as privacy, accountability and managing harmful outputs.[^s1]

## Sources

[^s1]: NIST AI Resource Center, "Artificial Intelligence Risk Management Framework (AI RMF 1.0): Executive Summary". https://airc.nist.gov/airmf-resources/airmf/0-ai-rmf-1-0 (accessed 2026-12-12)
[^s2]: Dartmouth College, "Artificial Intelligence (AI) Coined at Dartmouth". https://home.dartmouth.edu/about/artificial-intelligence-ai-coined-dartmouth (accessed 2026-12-12)
[^s3]: Trailhead, "Data Fundamentals for AI: Discover AI Techniques and Applications". https://trailhead.salesforce.com/content/learn/modules/data-fundamentals-for-ai/discover-ai-techniques-and-applications (accessed 2026-12-12)
[^s4]: Trailhead, "Salesforce AI Associate Certification Prep: Review AI Fundamentals". https://trailhead.salesforce.com/content/learn/modules/cert-prep-salesforce-ai-associate/review-ai-fundamentals (accessed 2026-12-12)
[^s5]: Trailhead, "Salesforce AI Associate Certification Prep: Get Started". https://trailhead.salesforce.com/content/learn/modules/cert-prep-salesforce-ai-associate/get-started-with-salesforce-ai-associate-certification-prep (accessed 2026-12-12)
