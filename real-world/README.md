# Real-World — How ML Actually Runs At Scale

> Case studies of real ML systems at real companies. Read these to learn what *actually* gets deployed — not what tutorials describe.
> Each case study links to a public engineering blog post or paper.

---

## Why This Folder Exists

Most curricula end with toy projects. The real world is messier:
- Models are simpler than the literature suggests
- Half the engineering effort is data pipelines, not models
- Cost monitoring is everywhere
- Latency budgets are tight
- Drift detection is non-negotiable

These case studies bridge "I learned the concept" → "I understand how it shows up in production at a company you've heard of."

---

## How To Read These

For each case study, ask:
1. What problem are they solving?
2. What's their architecture in one paragraph?
3. What's the failure mode they explicitly designed around?
4. What surprised me about their choices?
5. What would I steal for my own systems?

5 questions × 30 minutes = 2.5 hours per case study. Do one a week.

---

## The Case Studies

### Stripe — Fraud detection
**[Stripe Engineering Blog — How we built Capture for Stripe Identity](https://stripe.com/blog/online-marketplace-fraud-detection)**
- Real-time fraud detection at Stripe scale
- Hybrid system: rules + ML
- The eval methodology (precision @ low FPR)

### Airbnb — Embedding-based search
**[Airbnb listing embeddings paper (Grbovic & Cheng, KDD 2018)](https://arxiv.org/abs/1810.07499)**
- Real-time personalization
- Embedding training under business constraints
- Cold-start handling

### Netflix — Recommendation system architecture
**[Netflix Tech Blog — Modeling user preferences](https://netflixtechblog.com/)**
- Two-tower retrieval + ranking
- A/B testing infrastructure
- Multi-armed bandit exploration

### Uber — Michelangelo (their ML platform)
**[Uber Engineering — Michelangelo](https://www.uber.com/blog/michelangelo-machine-learning-platform/)**
- Internal ML platform that supports thousands of models
- Feature store before "feature store" was a term
- Deployment + monitoring at scale

### Spotify — Discover Weekly
**[Spotify Engineering — How we built Discover Weekly](https://engineering.atspotify.com/)**
- Collaborative filtering at scale
- Cold-start handling for new users
- Personalization without explicit user feedback

### Pinterest — Visual search
**[Pinterest Engineering — Visual search](https://medium.com/pinterest-engineering)**
- Embedding-based image retrieval
- Real-time inference
- Indexing billions of images

### Doordash — Delivery time prediction
**[DoorDash Engineering Blog](https://doordash.engineering/)**
- Time-series + spatial features
- Cost-aware predictions
- Continual model retraining

### LinkedIn — People you may know
**[LinkedIn Engineering Blog](https://engineering.linkedin.com/)**
- Graph + ML hybrid
- Ranking under privacy constraints
- A/B testing at platform scale

---

## Saudi / Gulf Examples (Lighter Coverage)

Public engineering blogs from KSA companies are rare. Still, watch for:

- **STC, Bayan, SDAIA** — occasional case studies
- **Mozn** — Arabic NLP for fraud / compliance, occasional public talks
- **Tabby** — fintech ML, occasional engineering posts
- **Saudi banks (SNB, Al Rajhi)** — fraud + risk ML, mostly internal

If you find a public Saudi case study, add it here. Document discipline matters.

---

## What To Steal

The case studies share patterns. Internalize them:

| Pattern | Why it shows up everywhere |
|---|---|
| **Two-stage retrieval** (recall → rank) | Production scale demands two-pass for latency |
| **Feature stores with online/offline parity** | Train/serve skew kills model accuracy |
| **A/B testing infrastructure as a first-class system** | Without it, you can't validate new models |
| **Drift detection + auto-alerts** | Production data drifts; un-monitored models silently degrade |
| **Cost monitoring per inference** | At scale, cost-per-request determines viability |
| **Rollback strategy as a deploy step** | New models fail. Reverting must be instant. |

These show up at every senior MLE interview. Hearing them in case studies makes them familiar, not abstract.

---

## Anti-Pattern Reads

- Engineering posts that are mostly marketing
- "We use AI to do X" without architecture or numbers
- Case studies older than 2018 (architectures have moved on)

---

## Definition of Done

Across the 16 weeks of curriculum, read at least 8 of these case studies. By the end:
- You speak production-ML vocabulary fluently
- You can compare your own systems against industry references
- You stop romanticizing "the right architecture" because you've seen 8 different right architectures for similar problems
