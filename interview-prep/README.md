# Interview Prep — Senior ML Engineer

> Interview readiness is its own muscle. It atrophies fast.
> Run this in parallel with the curriculum from week 1, not at the end.

---

## The Four Pillars

A senior MLE interview tests:

| Pillar | What it looks like | How to practice |
|---|---|---|
| **Coding** | Implement an ML algorithm under time pressure | [deep-ml.com](https://www.deep-ml.com/), [LeetCode top 100](https://leetcode.com/problem-list/top-100-liked-questions/) |
| **SQL + data manipulation** | Real interview SQL from FAANG-tier | [StrataScratch](https://platform.stratascratch.com/algorithms) |
| **ML system design** | "Design a recommendation system at Netflix scale" | Write up 8 designs over 12 weeks (template below) |
| **ML deep dives + behavioral** | "Why cross-entropy?" + "Tell me about a project" | [InterviewQuery](https://www.interviewquery.com/), prep specific stories |

---

## Cadence

- **Tue + Thu evenings, 60–90 min** — alternate deep-ml + StrataScratch
- **Saturday afternoon, 90 min** — InterviewQuery (one full medium/hard problem)
- **Every other Saturday morning** — write one ML system design exercise

Total: ~5 hours/week. Holds steady through the entire 16 weeks of curriculum.

---

## Coding (deep-ml + LeetCode)

**deep-ml.com** is the heart of this — implement ML algorithms from scratch. Pairs perfectly with the curriculum's depth philosophy.

Sequence problems by curriculum module:
- Module 02 done → linear algebra + optimization problems
- Module 03 done → classical ML problems (k-means, gradient boosting, calibration)
- Module 04 done → backprop, attention, LSTM gates

LeetCode-only material: hash maps, two pointers, BFS/DFS, common DP patterns. Aim for 30 LC mediums by end of curriculum.

---

## SQL (StrataScratch)

Sequence:
- Weeks 1–4: window functions (ROW_NUMBER, RANK, LAG, LEAD, AVG OVER)
- Weeks 5–8: CTEs + recursive CTEs
- Weeks 9–12: optimization awareness (EXPLAIN plans)
- Weeks 13–16: real interview patterns (cohort retention, sessionization, top-N per group)

Time targets:
- Easy: < 5 min
- Medium: 10–15 min
- Hard: 20–30 min

---

## ML System Design (The Hardest Pillar)

No platform fully covers it. Build the muscle by **writing up 8 designs** over 12 weeks.

### The 8 Designs

| # | Design |
|---|---|
| 1 | Production complaint classification API at 10k req/s |
| 2 | Document RAG system over a domain corpus |
| 3 | Pilgrim flow prediction (operational AI) |
| 4 | Real-time fraud detection at a payments startup |
| 5 | Recommendation system for a streaming platform |
| 6 | Voice transcription pipeline at scale |
| 7 | Multi-tenant text-to-SQL service |
| 8 | A/B testing framework for ML models |

### Standard Template (use every time)

```markdown
# Design: <System Name>

## Context
- Users, scale, business goal

## Functional Requirements
3–5 MUST-DO bullets

## Non-Functional Requirements
- Latency (p50, p95, p99)
- Throughput
- Accuracy target
- Availability
- Cost budget

## Data
- Sources, schemas, freshness, volume
- Labeling strategy
- Privacy / regulatory

## ML Problem Formulation
- Problem type
- Features
- Target

## Architecture
- Diagram (ASCII or mermaid)
- Component descriptions
- Data flow

## Model Choices
- Baseline (simple, fast, interpretable)
- Production (better, expensive)
- Ensemble / fallback

## Training
- Cadence (online / batch)
- Compute requirements
- Versioning

## Serving
- Where the model runs
- Caching strategy
- Batching strategy
- Cold start

## Evaluation
- Offline metrics + datasets
- Online metrics (business KPIs)
- A/B testing
- Guardrails

## Monitoring
- Data drift
- Model drift
- Latency / error / throughput
- Alerts

## Failure Modes
- What can break, how we know, how we recover

## Open Questions
- What I don't know yet

## Tradeoffs Explicitly Discussed
- Why I chose X over Y at 3 critical points
```

Stick to the template. Repetition builds the muscle.

---

## ML Deep Dives (The Defendable-Decisions Test)

Senior interviews test whether you can defend every choice in your stack from first principles.

Prepare answers (memorized phrasing, NOT memorized content):
- "Why cross-entropy and not MSE for classification?"
- "Why Adam and not SGD?"
- "Why MARBERT and not multilingual BERT?"
- "Why this learning rate / batch size / epoch count?"
- "How do you decide between fine-tuning and prompting?"
- "What's the bias-variance tradeoff intuitively?"
- "Explain calibration. Why does it matter in your system?"

Write the answers out once. Re-read before any interview.

---

## Behavioral

Senior interviews include behavioral. The pattern: STAR (Situation, Task, Action, Result).

Prepare 5 stories:
1. A hard ML production debug
2. A model you killed (and why — judgment signal)
3. A disagreement with a stakeholder you resolved
4. A decision you made with incomplete information
5. A recent learning that changed how you work

Each story = 90 seconds. Practice out loud, not in your head.

---

## Resources

- [deep-ml.com](https://www.deep-ml.com/) — ML coding from scratch
- [StrataScratch](https://platform.stratascratch.com/algorithms) — SQL + Python from real interviews
- [InterviewQuery](https://www.interviewquery.com/) — ML system + behavioral
- [LeetCode top 100](https://leetcode.com/problem-list/top-100-liked-questions/) — generic algorithmic
- [Chip Huyen's ML Interviews Book](https://huyenchip.com/ml-interviews-book/) — free, mid-level baseline

---

## Definition of "Interview Ready"

By end of week 16:
- 30+ deep-ml problems shipped (with notes)
- 50+ StrataScratch problems shipped
- 8 system designs written up
- 5 behavioral stories practiced out loud
- All "ML deep dive" answers written + memorized
- Mock interview done with at least one peer

That sequence converts the curriculum's depth into interview-readiness.
