# Module 08 — Advanced Techniques (Weeks 14–15)

> **What this module owns:** XAI (SHAP, LIME), Federated Learning, Generative AI in production. The three "advanced" topics that increasingly appear in senior MLE job descriptions and that the Microsoft Capstone course directly covers.

---

## Why These Three Together

- **XAI** — regulatory requirement (PDPL, EU AI Act). No serious enterprise ships uninterpretable models in 2026+.
- **Federated Learning** — privacy-preserving ML. Saudi PDPL + healthcare + finance push this from "research" to "expected."
- **Generative AI** — the most-asked-about topic in 2026 interviews. Production deployment, not toy demos.

A senior MLE who can speak credibly to all three has a real advantage. The Microsoft cert capstone covers exactly these — this module makes the skills permanent.

---

## Concepts (in learning order)

### Part A — Explainable AI (Week 14, first half)

#### 1. Why XAI exists
- Regulatory drivers (GDPR's "right to explanation," PDPL, EU AI Act)
- Trust drivers (medical, legal, hiring decisions)
- Debug drivers (you can't fix what you can't explain)
- The interpretability/accuracy tradeoff (and why it's overstated)
- **Depth target:** defend a real ML decision (use one of your existing models) using XAI output

#### 2. SHAP (SHapley Additive exPlanations)
- Shapley values from cooperative game theory
- The four axioms: efficiency, symmetry, dummy, additivity
- KernelSHAP (model-agnostic, slow)
- TreeSHAP (model-specific, fast)
- Global vs local explanations
- **Depth target:** explain a tree-model prediction with TreeSHAP, defend each feature's contribution

#### 3. LIME (Local Interpretable Model-Agnostic Explanations)
- Local linear approximation idea
- Perturbation-based explanation
- Stability problems (and why they exist)
- When LIME beats SHAP, when it doesn't
- **Depth target:** apply LIME to a text classifier, identify when explanations are unstable

#### 4. XAI for deep learning specifically
- Integrated Gradients
- Attention as explanation (and the critique of this view)
- Saliency maps for vision models
- Concept Activation Vectors (TCAV) — briefly
- **Depth target:** apply Integrated Gradients to an image classifier, compare with saliency maps

### Part B — Federated Learning (Week 14, second half)

#### 5. The federated learning problem
- Data privacy + data sovereignty
- Why "just send the model, not the data" matters
- Cross-silo (a few trusted clients) vs cross-device (millions of phones)
- **Depth target:** explain when federated learning is the right tool — and when it's overkill

#### 6. FedAvg and the FL training loop
- Local training → upload weights → server aggregates → broadcast → repeat
- Communication cost (the actual bottleneck)
- IID vs non-IID data — why non-IID is the hard case
- **Depth target:** implement a simulated FedAvg (3 clients, 1 server) on MNIST in PyTorch

#### 7. Beyond FedAvg
- FedProx — handles client heterogeneity
- SCAFFOLD — controls drift
- FedNova — normalized aggregation
- When each beats vanilla FedAvg
- **Depth target:** replace your FedAvg simulator's aggregation with FedProx, measure the difference

#### 8. Privacy in FL (lite)
- Differential privacy at the FL aggregation step
- Secure aggregation (cryptographic primitives, not implemented yourself)
- Why FL alone is NOT sufficient privacy
- **Depth target:** add DP noise to your FedAvg aggregation, measure utility loss

### Part C — Generative AI in Production (Week 15)

#### 9. Production LLM patterns
- Prompt engineering at engineering scale (versioned prompts, evals)
- Structured output (JSON schema enforcement)
- Function calling / tool use
- Streaming responses
- Cost monitoring per request
- **Depth target:** build a function-calling tool with structured-output validation, deploy as an API

#### 10. RAG (Retrieval-Augmented Generation)
- Embedding model choice (Nomic, E5, Cohere, OpenAI)
- Vector DB choice (Qdrant the default)
- Chunking strategy (the under-taught part)
- Hybrid search (BM25 + vector + reranking)
- Citation faithfulness
- **Depth target:** build a RAG system over a real corpus, measure retrieval quality with a small eval set

#### 11. LLM evaluation
- LLM-as-judge — when it works, when it lies
- Reference-based metrics (BLEU, ROUGE) — and their limits
- Human eval rubrics
- Adversarial / red-team eval
- **Depth target:** build a small eval suite for one LLM task, including LLM-as-judge with calibration

#### 12. LLM safety and ops
- Prompt injection — the OWASP for LLMs
- Output filtering, content moderation
- Rate limiting + cost caps
- Caching at multiple levels (request, embedding, prompt)
- **Depth target:** add rate limiting + prompt-injection mitigation to a deployed LLM API

---

## Curated Resources

### XAI primary
**[Interpretable Machine Learning (Christoph Molnar)](https://christophm.github.io/interpretable-ml-book/)** — free online, the canonical text. Read Ch 5, 6, 8, 9, 10.

### XAI hands-on
**[SHAP docs](https://shap.readthedocs.io/)** + **[LIME GitHub](https://github.com/marcotcr/lime)** — for the API surface.

### Federated Learning primary
**[Flower framework docs](https://flower.dev/docs/)** — best practical entry. Even if you don't use Flower in production, it teaches the concepts cleanly.

### FL paper foundation
**[Communication-Efficient Learning of Deep Networks from Decentralized Data (McMahan 2017)](https://arxiv.org/abs/1602.05629)** — the FedAvg paper. Interrogate it.

### Generative AI in production
**[Eugene Yan — Patterns for Building LLM-Based Systems](https://eugeneyan.com/writing/llm-patterns/)** — the best free production-LLM resource.

### RAG specifically
**[Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)** — production-grade thinking.

### Skip
- "GPT-4 will solve everything" hype articles
- LangChain-only tutorials — over-abstracted, will hurt you
- Generic "deep learning" courses that don't cover production patterns

---

## Real Challenges

### Challenge 1 — XAI on a real model
- **Task:** take a model from Module 03 or 04. Apply BOTH SHAP and LIME. Compare outputs on 10 representative predictions.
- **Constraints:** identify at least one disagreement between SHAP and LIME, explain why
- **Deliverable:** notebook + analysis write-up suitable for a stakeholder

### Challenge 2 — FedAvg simulator
- **Task:** implement FedAvg in pure PyTorch with 3 simulated clients on a non-IID partition of MNIST.
- **Constraints:** Dirichlet partition (α=0.3) for non-IID. Plot accuracy curves IID vs non-IID. Compare against centralized baseline.
- **Deliverable:** public repo + comparison plots + 1-page write-up

### Challenge 3 — Production RAG
- **Task:** build a RAG service over a real corpus (your choice — could be Saudi laws, Quran, ML papers).
- **Constraints:** Qdrant for vector storage. Hybrid search (BM25 + vector + cross-encoder rerank). Every answer cites its sources.
- **Deliverable:** deployed service + a 50-question eval set with measured retrieval quality

### Challenge 4 — LLM eval harness
- **Task:** build a small eval suite for an LLM task (summarization, QA, or classification). Include LLM-as-judge.
- **Constraints:** validate LLM-as-judge against 50 human-labeled examples. Report agreement (Cohen's Kappa). Adjust LLM-judge prompt to improve agreement.
- **Deliverable:** repo with the eval harness + the 50-example validation set + a write-up

### Challenge 5 — LLM safety hardening
- **Task:** take a deployed LLM API (yours or a wrapper). Add: prompt-injection detection, output content filter, per-user rate limit, cost cap.
- **Constraints:** prompt injection caught with both rule-based and ML-based detection. Cost cap enforced at the user level.
- **Deliverable:** before/after design docs + the implemented service

---

## Microsoft Cert Mapping

This module is the **direct counterpart** of:
- **[Advanced AI and Machine Learning Techniques and Capstone](https://www.coursera.org/learn/advanced-ai-and-machine-learning-techniques-and-capstone?specialization=microsoft-ai-and-ml-engineering)** — Course 9 of the Microsoft cert (the capstone)

That course explicitly covers XAI and Federated Learning. The capstone project there can be the same as your Module 09 capstone (one project, two purposes).

Also overlaps with **Course 8: Generative AI on Azure** — take that in parallel.

---

## Definition of Done

- [ ] All 12 concepts understood
- [ ] At least 3 Real Challenges completed and pushed (this module is dense — 3 minimum)
- [ ] One blog post on each of: XAI, Federated Learning, Production LLMs (3 posts total)
- [ ] Microsoft Courses 8 + 9 completed
- [ ] Module 08 row checked off in `progress.md`

---

## Anti-Patterns

- Treating SHAP / LIME as a "feature importance" tool — they're explanation tools, the difference matters
- Implementing FedAvg "for show" without measuring non-IID degradation — half the lesson lost
- Calling a LangChain demo a "RAG system" — production RAG needs measurement
- Shipping LLM apps without eval — the most common production failure pattern in 2026
- Skipping prompt-injection mitigation because "we trust our users" — the senior interview WILL ask about this

---

## What This Module Replaces

- The "I've used SHAP a few times" surface gap
- The "what's federated learning?" confusion
- The "we'll add LLMs to it later" punt
- The 2026 senior MLE interview where "build me a production RAG" is the live exercise
