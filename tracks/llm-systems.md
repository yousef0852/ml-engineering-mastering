# Track — LLM Systems

> The trendiest track in 2026 — and also the most over-marketed.
> Production LLM engineering is real, but it's not what most "AI influencer" tutorials describe.
> This track separates real LLM engineers from prompt-tinkerers.

---

## Vocabulary To Own

**Architecture:** decoder-only, MoE, attention variants (sliding window, sparse), KV cache
**Production:** vLLM, TensorRT-LLM, Triton, dynamic batching, speculative decoding
**Patterns:** RAG, agents, tool use, function calling, structured output, ReAct loops
**Eval:** LLM-as-judge (and its biases), reference-based metrics, adversarial eval
**Safety:** prompt injection, jailbreaking, output filtering, content moderation
**Cost:** token economics, prompt caching, embedding cache

---

## Papers To Read

### Foundations (re-read at depth even if you've seen them)
1. Attention Is All You Need (Vaswani 2017)
2. GPT-3 (Brown 2020)
3. InstructGPT (Ouyang 2022)
4. Chain-of-Thought (Wei 2022)

### Modern engineering
5. ReAct (Yao 2022) — agents
6. Toolformer (Schick 2023)
7. RAG (Lewis 2020)
8. ColBERT (Khattab 2020)
9. Self-Refine (Madaan 2023)
10. Voyager (Wang 2023) — agent design

### Inference / serving
11. FlashAttention (Dao 2022)
12. vLLM PagedAttention (Kwon 2023)
13. Speculative Decoding (Leviathan 2023)

### Eval + safety
14. Holistic Evaluation of LMs (Liang 2022)
15. Lost in the Middle (Liu 2023)
16. Prompt injection survey papers

---

## Books / Long-form

**[Eugene Yan — Patterns for Building LLM-Based Systems](https://eugeneyan.com/writing/llm-patterns/)** — read fully. Best free production-LLM resource.
**[Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)** — the production-grade agent design.
**[Lilian Weng's blog](https://lilianweng.github.io/)** — agents, prompting, hallucination.

---

## Hard Projects (Pick 2)

### Project 1 — Production RAG With Faithfulness Eval
- RAG over a real domain corpus
- Hybrid retrieval + reranking
- Citation-faithful generation
- 100-question eval set with human-validated faithfulness scores
- Deployed with cost monitoring

### Project 2 — Function-Calling Agent
- Agent that uses 3+ real tools (e.g., Notion API + GitHub API + a database)
- Structured output validation
- Failure recovery loop
- Eval suite for tool selection accuracy

### Project 3 — LLM Eval Harness
- Build a small but rigorous eval system for ONE LLM task
- Validate LLM-as-judge against human ground truth (50+ examples)
- Detect known biases (position, length, dialect)
- Open-source the harness

### Project 4 — Prompt Injection Defense System
- A small layer that detects and blocks prompt injection attempts
- Combines rule-based + ML-based detection
- Benchmarked on a public PI dataset
- Deployed as a middleware

### Project 5 — Self-Hosted LLM API
- Deploy a small open-source LLM (Llama, Mistral, Phi) with vLLM
- Achieve specific latency / throughput targets
- Cost-per-1K-tokens vs hosted APIs
- Public benchmarks

---

## Interview Questions

- "How do you evaluate a RAG system?"
- "What's prompt injection and how do you defend against it?"
- "When would you use fine-tuning vs RAG vs prompting?"
- "Explain KV cache and why it matters for inference latency."
- "What are the failure modes of LLM-as-judge?"
- "How do you cap token costs in production?"

---

## Voices To Follow

| Person | Focus |
|---|---|
| Andrej Karpathy | Foundations + clearest teacher |
| Eugene Yan | Production patterns |
| Hamel Husain | LLM eval |
| Simon Willison | Practical tooling |
| Lilian Weng | Agents + foundations |
| Chip Huyen | Production ML systems (broader, includes LLM) |

---

## Anti-Patterns Specific To This Track

- LangChain-only learning. LangChain is over-abstracted; build with direct API calls + Pydantic + small wrappers.
- Treating "LLM Engineer" as separate from "ML Engineer." It isn't — you still need eval, deployment, observability discipline.
- Skipping eval. Most LLM apps are broken in evaluable ways nobody measures.
- Ignoring cost. A senior engineer who can't tell you their app's cost-per-request fails the senior bar.

---

## Definition of "Specialist"

End of 12 weeks:
- 8+ papers interrogated
- 2 hard projects shipped publicly
- One eval harness open-sourced
- Comfortable speaking to business stakeholders about LLM cost / accuracy / latency tradeoffs
- Recognized voice on production LLM engineering (blog, talk, podcast appearance)
