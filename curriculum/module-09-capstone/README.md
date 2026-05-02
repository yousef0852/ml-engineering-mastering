# Module 09 — Capstone (Week 16)

> **What this module owns:** one real, deployed, monitored ML system that proves everything in Modules 01–08.
> Not a notebook. Not a demo. A running service with a story.

---

## What "Done" Looks Like

By Friday of week 16, you have:

- A deployed ML service at a public URL
- A public GitHub repo with code, README, and architecture diagram
- A written technical post-mortem covering the decisions and tradeoffs
- A 5-minute demo video
- Updated CV / LinkedIn / portfolio reflecting the project

This is the artifact you point at for the next 2 years of senior MLE interviews.

---

## Capstone Criteria (All Five Required)

### 1. Real problem
Solves something a real company would pay for. Not Iris classification. Not MNIST.

Acceptable examples:
- Arabic complaint classification API (with explanation layer)
- Saudi legal RAG with citation faithfulness
- Pilgrim flow prediction from operational data
- Document classification at scale (any real corpus)
- Fraud detection on synthetic-but-realistic transactions

Unacceptable:
- "Cat vs dog classifier" — toy
- "Sentiment analysis of tweets" — done a million times
- Anything requiring < 8 hours from idea to deployment

### 2. Real data
Real data with real-world messiness. Not a sanitized Kaggle CSV.

Acceptable sources:
- Web scraping (legal, respectful)
- Public APIs with real volume
- Synthetic generation calibrated against real distributions
- Open datasets with documented limitations

### 3. Production-grade architecture
At minimum:
- Versioned model (MLflow registry)
- Containerized (multi-stage Docker, < 1 GB image)
- Deployed (Railway, Render, Fly, or cloud — your choice)
- Observable (Prometheus + Grafana OR equivalent)
- CI/CD pipeline (GitHub Actions)
- Eval gate (tests + metric threshold before deploy)

### 4. Module evidence
Each module's content shows up somewhere:
- Module 01 (Python): production-grade code, type hints, tests
- Module 02 (Math): one defensible math choice (loss function, regularization, etc.) with derivation in the docs
- Module 03 (Classical ML): a baseline implemented, beaten by a more complex model — both reported
- Module 04 (Deep Learning): if applicable, a fine-tuned or trained DL model
- Module 05 (Data Engineering): pipeline with validation, versioning, schema control
- Module 06 (MLOps): CI/CD, registry, observability — all live
- Module 07 (Azure): deployed on Azure ML at least once (even if final hosting is elsewhere)
- Module 08 (Advanced): XAI on the model OR an LLM/RAG component

You don't need ALL of those — pick a project that lets you demonstrate ≥ 6 modules.

### 5. The post-mortem
A written document covering:
- Problem statement (one paragraph)
- Architecture diagram + 1 paragraph per component
- 3 hard decisions, with the alternative and why this won
- 2 things that didn't work and what you replaced them with
- Latency, cost, accuracy numbers
- What you'd do differently with more time

This document is what differentiates a senior MLE from a person with deployed code.

---

## Pick Your Capstone (Decision Date: Start of Week 12)

You picked the project at the start of Module 07 — by week 16 you've had 4 weeks of incidental thinking.

The decision matrix:

| Project candidate | Real demand? | Hard enough? | 6 modules covered? | Data accessible? | Score |
|---|---|---|---|---|---|

Score each candidate 1–5 on each axis. Pick the highest sum. Ties broken by:
- Personal interest (you'll spend a week on this — pick what excites)
- Portfolio diversity (does it complement other projects you have?)

---

## Suggested Capstone Templates

These are launching points. Modify, don't copy.

### Template A — Arabic NLP Service
- Multi-task classification (sentiment + topic + intent)
- Fine-tuned Arabic transformer (MARBERT, AraBERT, CAMeLBERT)
- LLM explanation layer
- Deployed API + observability
- XAI dashboard (SHAP per prediction)

### Template B — Domain RAG System
- Choose a corpus (legal, medical, scientific)
- Hybrid retrieval (BM25 + dense + reranking)
- Citation-faithful generation
- Eval set (50+ Q/A) with measured faithfulness
- Production API + monitoring

### Template C — Tabular ML Service
- Real business problem (churn, fraud, conversion)
- Feature store + offline/online consistency
- Model with calibrated probabilities
- A/B testing framework
- Drift monitoring + auto-retrain trigger

### Template D — Forecasting System
- Real time-series problem (operations, demand, inventory)
- Multiple model families compared (statsmodels + Prophet + DL)
- Walk-forward validation
- Confidence intervals on predictions
- Deployed batch + on-demand API

---

## Week 16 Schedule

| Day | Focus |
|---|---|
| Mon | Final architecture decisions. Lock the scope. |
| Tue–Thu | Build. Heads-down. |
| Fri | Deploy + observe + final eval pass |
| Sat | Write the post-mortem. Record the demo. Update the README. |
| Sun | Publish everything. Update LinkedIn / CV. Celebrate. |

If you slip past Sunday, the capstone took 2 weeks. That's fine — but cap it at 2 weeks. Don't drift.

---

## Definition of Done

- [ ] Deployed at a public URL
- [ ] Repo public, README has architecture diagram + run instructions
- [ ] All 5 capstone criteria met
- [ ] 5-minute demo video recorded
- [ ] Post-mortem published (blog / Medium / LinkedIn long-form)
- [ ] CV / LinkedIn / portfolio updated
- [ ] Microsoft cert obtained
- [ ] Module 09 row checked off in `progress.md`
- [ ] Final reflection appended to `progress.md`: "What changed in me over 16 weeks"

---

## Anti-Patterns

- "I'll polish it next month" — no, you'll never come back. Ship in week 16.
- Picking a project that needs more than what 16 weeks taught you — too ambitious is also a failure mode
- Skipping the post-mortem because "the README explains it" — they're different artifacts
- Not deploying because "deployment is a lot of work" — deployment IS the capstone
- Picking a project too similar to one you already have — diversify the portfolio

---

## After The Capstone

This curriculum is over. What's next:

1. Apply for senior MLE roles. The capstone + cert + 16 weeks of evidence = credible candidate.
2. Pick a track in [`tracks/`](../../tracks/) and specialize.
3. Or: do this whole curriculum again at a deeper level. (Some senior engineers do.)

Whatever you choose — **the foundations are now permanent.** That's the entire point of the 16 weeks.
