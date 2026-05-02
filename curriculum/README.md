# Curriculum — 16 Weeks, 9 Modules

> The spine of the repo. Sequential. Dependent. From zero.

---

## Why 16 Weeks

Shorter (8–10 weeks) → no depth. You read fast, retain little.
Longer (6 months) → momentum dies. Modules forget you.

16 weeks is the empirically-tight window for "ML Engineer in production by the end."

---

## The 9 Modules

Each links to its own folder with a substantive README.

| # | Module | Weeks | Owns | Microsoft cert mapping |
|---|---|---|---|---|
| 01 | [Python Engineering](module-01-python-engineering/) | 1–2 | Production-grade Python — type hints, OOP, async, packaging, testing | Foundations of AI |
| 02 | [Math Foundations](module-02-math-foundations/) | 3–4 | Linear algebra, calculus, probability — only what ML actually uses | Math for AI/ML |
| 03 | [Classical ML](module-03-classical-ml/) | 5–6 | sklearn deep, model evaluation, calibration, feature engineering | ML with Python |
| 04 | [Deep Learning](module-04-deep-learning/) | 7–8 | PyTorch, training mechanics, CNN, RNN, Transformer fundamentals | Deep Learning + GenAI |
| 05 | [Data Engineering](module-05-data-engineering/) | 9 | Pipelines, feature stores, validation, schema evolution, streaming | (covered through Azure) |
| 06 | [MLOps](module-06-mlops/) | 10–11 | MLflow, model registry, CI/CD, Docker, Kubernetes basics, monitoring | Production-Ready ML |
| 07 | [Azure Cloud](module-07-azure-cloud/) | 12–13 | Azure ML, training pipelines, model deployment, cost monitoring | Azure for AI/ML |
| 08 | [Advanced Techniques](module-08-advanced-techniques/) | 14–15 | XAI (SHAP, LIME), Federated Learning, Generative AI in production | Advanced + Capstone |
| 09 | [Capstone](module-09-capstone/) | 16 | One end-to-end deployed ML system | Capstone project |

---

## Sequencing Rules

Read this once, then live by it:

1. **Don't skip ahead.** Module 6 (MLOps) without Module 5 (Data) means you'll deploy unobservable pipelines. Module 4 (DL) without Module 3 (Classical) means you'll deploy black boxes you can't beat with logistic regression.
2. **Don't parallelize.** The Microsoft cert runs *in parallel* with the curriculum, but the curriculum modules are sequential.
3. **Each module ends with shipped artifacts.** No artifact = module not done.
4. **One module at a time, all the way through.** Switching modules mid-week = no learning compounds.

---

## What "Done" Looks Like At The End

By Friday of week 16, you have:

- ✅ All 9 modules' READMEs fully understood
- ✅ At least 18 Real Challenges completed (2 per module average)
- ✅ 9 module blog posts published (bilingual)
- ✅ Microsoft Azure AI & ML Engineering Professional Certificate earned
- ✅ One capstone project deployed publicly with full system docs
- ✅ Updated CV / LinkedIn / portfolio reflecting senior MLE positioning

That stack is what gets you the senior MLE interview.

---

## What Counts As "On Track"

| Week | Module |
|---|---|
| W1 | Module 01 in flight |
| W2 | Module 01 done |
| W3 | Module 02 in flight |
| ... | ... |
| W16 | Module 09 done |

If by week 4 you haven't finished Module 02, slow down. Drop one tier of challenges. Don't skip — just simplify.

---

## Books You'll Use Throughout

Listed once here so they don't appear 9 times in module READMEs:

- **Hands-On Machine Learning** (Aurélien Géron, 3rd ed) — the spine for Modules 3–4
- **Designing Machine Learning Systems** (Chip Huyen) — the spine for Modules 5–7
- **Designing Data-Intensive Applications** (Martin Kleppmann) — Module 5 + 6 systems thinking
- **Deep Learning Book** (Goodfellow) — reference for Module 4 (selected chapters only)

Don't buy all four at once. Each module's README will tell you when to open which.

---

## Capstone Decision

Module 9 is one project, end-to-end, deployed.

You'll pick the project at the start of Module 7 (week 12) so you have 4 weeks of incidental thinking before week 16. Don't pick on day 1; you'll pick wrong.

See [`module-09-capstone/`](module-09-capstone/) for the criteria of a good capstone.
