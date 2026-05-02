# ML Engineering Mastering — From Zero to Senior ML Engineer

> **One discipline. One destination.**
> A structured, depth-first path to becoming a Senior ML Engineer — assuming you start with nothing.
> Built for Yousef Ammar. Public so others can use it. Private decisions about projects/research/life live elsewhere.

---

## What This Repo Is

A 16-week curriculum + certification path + interview prep for **Machine Learning Engineering** — and only ML Engineering.

Not Data Science. Not pure research. Not a "be everything" generalist track.

The role this trains for:
> **A Senior ML Engineer who designs, builds, deploys, monitors, and maintains production ML systems at scale.**

Concretely: the person who turns a Jupyter notebook into a fault-tolerant API serving 10k req/s with observability, versioned models, drift detection, and a rollback plan.

---

## Why This Repo Exists (And `data-science-mastery` Wasn't Enough)

`data-science-mastery` was a beginner survey of Data Science. This is different:

- **Single role focus** — Senior MLE only. Everything else cut.
- **From zero, but at depth** — assumes nothing. Re-teaches everything that matters from first principles, even topics you "know."
- **Production-first** — every concept is taught with deployment, monitoring, and scale in mind.
- **No quizzes. No toy problems.** Real demand-driven challenges only — what employers actually ask for.
- **Two certs woven in** — Microsoft Azure AI & ML Engineering Professional Certificate + DataCamp ML Engineer track.

If `data-science-mastery` was a "what is data science" tour, this is a "become the engineer who runs it in production" path.

---

## The 16-Week Curriculum

| W | Module | Theme |
|:---:|---|---|
| 1–2 | [01 — Python Engineering](curriculum/module-01-python-engineering/) | Production-grade Python: typing, OOP, async, packaging, testing |
| 3–4 | [02 — Math Foundations](curriculum/module-02-math-foundations/) | Linear algebra, calculus, probability — only what ML actually uses |
| 5–6 | [03 — Classical ML](curriculum/module-03-classical-ml/) | sklearn deep, regression, classification, ensembles, calibration |
| 7–8 | [04 — Deep Learning](curriculum/module-04-deep-learning/) | PyTorch, CNN, RNN, Transformer fundamentals, training mechanics |
| 9 | [05 — Data Engineering](curriculum/module-05-data-engineering/) | Pipelines, feature stores, data validation, schema evolution |
| 10–11 | [06 — MLOps](curriculum/module-06-mlops/) | MLflow, model registry, CI/CD, Docker, Kubernetes basics |
| 12–13 | [07 — Azure Cloud](curriculum/module-07-azure-cloud/) | Azure ML, training pipelines, deployment, monitoring (Microsoft cert) |
| 14–15 | [08 — Advanced Techniques](curriculum/module-08-advanced-techniques/) | XAI (SHAP, LIME), Federated Learning, Generative AI in production |
| 16 | [09 — Capstone](curriculum/module-09-capstone/) | One real, deployed, monitored ML system — your portfolio centerpiece |

> **Expected pace:** ~15–20 hours/week. This is not a hobby track.

---

## How To Start

```bash
git clone https://github.com/yousef0852/ml-engineering-mastering.git
cd ml-engineering-mastering

# Read the philosophy first — 5 minutes
open PHILOSOPHY.md

# Read the operating manual — 5 minutes
open HOW-TO-USE.md

# Open Module 1
cd curriculum/module-01-python-engineering
```

Each module has:
- A README with concepts, learning order, and links to the matching cert content
- A "Real Challenges" section — in-demand engineering problems (no quizzes)
- Curated resources — limited list, every entry justified

---

## Folder Map

| Folder | What's there |
|---|---|
| [`curriculum/`](curriculum/) | The 9-module spine — sequential, dependent |
| [`certifications/`](certifications/) | Microsoft + DataCamp paths, mapped chapter-by-chapter to the curriculum |
| [`tracks/`](tracks/) | Specializations after Module 9 — NLP, CV, LLM systems, deployment |
| [`interview-prep/`](interview-prep/) | Senior-MLE interview material — system design, coding, ML deep-dives |
| [`awesome-list/`](awesome-list/) | Curated resources — books, courses, people |
| [`real-world/`](real-world/) | Case studies — how ML is actually deployed at Stripe, Uber, Netflix, Saudi tech |

---

## Companion Certifications

The curriculum runs in parallel with two industry validations:

1. **[Microsoft Azure AI & ML Engineering Professional Certificate](certifications/microsoft-azure-ai-ml.md)** — 9-course Coursera path, including Azure for AI/ML and the Advanced AI/ML Capstone (XAI + Federated Learning)
2. **[DataCamp ML Engineer Track](certifications/datacamp-ml-engineer.md)** — practical, fast, portfolio-aligned

Either one alone validates "I can do ML engineering." Both stacked = unambiguous senior signal.

---

## What This Repo Is NOT

- A research track (papers, peer review, novel contributions)
- A Data Science survey (statistics, BI, dashboarding, A/B testing)
- A junior-level tutorial (you'll find better at fast.ai or DeepLearning.AI)
- A "learn AI in 30 days" gimmick — it's 4 months of real work or it's nothing

---

## License

MIT — fork it, use it, share it. If it helped you, drop a star.
