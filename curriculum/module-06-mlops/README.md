# Module 06 — MLOps (Weeks 10–11)

> **What this module owns:** the operational layer of ML. MLflow, model registries, CI/CD for models, Docker, Kubernetes basics, observability. By the end of this module, you can deploy a model with a story.

---

## What MLOps Actually Means

Not "DevOps but for ML" — that misses the point.

MLOps is: **the discipline of running ML systems reliably in production.**

This includes everything DevOps does (CI/CD, containers, observability) PLUS the ML-specific concerns (model versioning, drift, retraining, eval before promotion, canary deploys with rollback).

A senior MLE owns this. There is no "the platform team will handle it."

---

## Concepts (in learning order)

### 1. Experiment tracking with MLflow
- Tracking server, runs, experiments, artifacts
- `mlflow.log_param`, `log_metric`, `log_model`
- The model signature and input examples
- Searching runs programmatically
- **Depth target:** stand up a local MLflow server, log 10 hyperparameter-search runs, query for the best one

### 2. Model registry
- Stages: None → Staging → Production → Archived
- Model versioning + promotion workflow
- Tagging models with metrics + source data version
- **Depth target:** register a trained model, promote it from Staging to Production via the API

### 3. Containerization for ML
- Dockerfile fundamentals (revisited from Module 01)
- Multi-stage builds — separating build deps from runtime
- Image size optimization — slim base, compiled wheels, no cache
- `.dockerignore` discipline
- **Depth target:** containerize an ML service, get the image under 800 MB (start point typically > 2 GB)

### 4. Docker Compose for local stacks
- Services, networks, volumes
- Healthchecks and depends-on
- Compose for a multi-service ML system (model + DB + Redis + API)
- **Depth target:** stand up a 4-service stack (model API + Postgres + Redis + Prometheus)

### 5. Kubernetes basics (just enough)
- Pod, Deployment, Service, Ingress
- ConfigMap, Secret
- Why K8s for ML: autoscaling, rolling updates, GPU scheduling
- Helm charts at the user level
- **Depth target:** deploy a model API to a local K8s (kind / minikube), expose via Service, scale to 3 replicas

### 6. CI/CD for ML
- GitHub Actions workflows
- Test → build → deploy pipeline
- ML-specific gates: data validation pass, eval metric above threshold, model card present
- Rollback strategy
- **Depth target:** write a GitHub Actions workflow that runs pytest, builds the Docker image, pushes to a registry, and deploys on metric-pass

### 7. Model serving patterns
- Sync REST API (FastAPI) — the default
- Async / batch inference (queue + worker)
- Streaming inference (rare, but worth knowing)
- gRPC vs REST tradeoffs
- **Depth target:** serve a model two ways (sync + async), measure p50/p95/p99 latency under load

### 8. Latency optimization
- Model quantization (int8, fp16) — ONNX
- Triton Inference Server — when it's worth the complexity
- Dynamic batching for throughput
- Caching strategies (request-level, embedding-level)
- **Depth target:** reduce a model's p95 latency by ≥ 30% using one of these techniques

### 9. Observability for ML systems
- Metrics: latency, throughput, error rate (the RED method)
- ML-specific metrics: prediction distribution, input distribution, feature drift
- Logs: structured, queryable
- Traces: how a request flows through services
- Prometheus + Grafana stack
- **Depth target:** instrument an ML API with 5 custom Prometheus metrics, build a Grafana dashboard

### 10. Continual learning + retraining
- When to retrain (schedule, drift trigger, performance threshold)
- A/B testing a new model in production
- Shadow deploys (new model runs alongside, doesn't serve)
- Canary releases (small % traffic → new model)
- **Depth target:** design (not implement) a continual-learning system for a real use case — write the doc

---

## Curated Resources

### Primary
**[Designing Machine Learning Systems (Chip Huyen) — Ch 7, 8, 9, 10](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)** — the central reference for this module.

### MLflow deep-dive
**[MLflow Official Docs — Tracking + Models + Registry sections](https://mlflow.org/docs/latest/index.html)** — the docs are unusually well-written.

### Docker
**[Docker for Python Developers (TestDriven.io)](https://testdriven.io/courses/docker-for-python/)** — good middle-ground depth. Skip if you already containerized a service this year.

### Kubernetes lite
**[Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)** — only if you want depth. For this module, skim **[the Kubernetes basics tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/)** instead.

### CI/CD
**[GitHub Actions for ML — official examples](https://github.com/marketplace/actions/setup-python)** + the `mlflow` GitHub Actions community workflows.

### Skip
- Reading the entire K8s docs — useless for an MLE at this stage
- "Cloud-native ML" hype talks — vocabulary, no substance
- Trying to learn 3 different CI tools (Jenkins / GitLab CI / GitHub Actions) — pick GitHub Actions

---

## Real Challenges

### Challenge 1 — End-to-end MLflow workflow
- **Task:** train 20 hyperparameter variants of a model, log each to MLflow, register the best, deploy it to a local FastAPI service.
- **Constraints:** the API loads the model from MLflow registry by name and stage (NOT by file path). Demonstrate model promotion (Staging → Production).
- **Deliverable:** a public repo + screen recording of the promotion flow

### Challenge 2 — Optimized Docker image
- **Task:** containerize an ML service with a non-trivial model (transformer, ResNet, or similar). Get the image under 800 MB.
- **Constraints:** multi-stage build. Use `python:3.11-slim` base. Document every size-reduction step.
- **Deliverable:** the Dockerfile + a `BEFORE_AFTER.md` showing image-size progression

### Challenge 3 — Full CI/CD pipeline
- **Task:** GitHub Actions workflow: on push to `main`, run pytest → run mypy → build Docker image → push to GitHub Container Registry → deploy to a free hosted service (Railway, Render, Fly).
- **Constraints:** must include an "eval gate" — workflow fails if model accuracy drops below threshold.
- **Deliverable:** a public repo with `.github/workflows/` + a working deployed service

### Challenge 4 — Observability stack
- **Task:** add Prometheus + Grafana to an ML API. Track: request latency p50/p95/p99, error rate, prediction distribution.
- **Constraints:** dashboards as code (Grafana JSON exports committed to repo). Alerts for p95 > 500ms and error rate > 1%.
- **Deliverable:** repo + screenshots of the Grafana dashboard

### Challenge 5 — Latency optimization
- **Task:** take an existing ML service. Reduce its p95 latency by ≥ 30% using ONE of: model quantization, dynamic batching, caching.
- **Constraints:** measure with proper load testing (k6 or Locust). Document tradeoffs (e.g., quantization may slightly reduce accuracy).
- **Deliverable:** before/after benchmarks + write-up

---

## Microsoft Cert Mapping

This module aligns with **Course 6: Production-Ready ML on Azure** and partially with **Course 5: ML Workflows on Azure**. The Azure-specific content moves into Module 07; this module is provider-agnostic foundations.

---

## Definition of Done

- [ ] All 10 concepts understood
- [ ] At least 3 Real Challenges completed and pushed (this module is heavier than others)
- [ ] One blog post: "How I cut my Docker image from 2.4 GB to 780 MB"
- [ ] Microsoft Course 6 completed
- [ ] Module 06 row checked off in `progress.md`

---

## Anti-Patterns

- Calling a single `model.pkl` "deployment" — that's an artifact, not a system
- Skipping observability ("we'll add metrics later") — you won't, and nobody can debug a system without them
- Using `kubectl apply -f` from your laptop and calling that production
- Building a CI/CD pipeline that doesn't include an eval gate — defeats the point
- Optimizing latency before measuring it — guess-driven optimization wastes weeks
- Skipping this module because "I'll learn MLOps on the job" — recruiters filter on this exact gap

---

## What This Module Replaces

- The "I trained a great model but it's stuck in a notebook" gap
- The "we just SSH and `python script.py`" deployment story
- The credibility deficit when a senior engineer asks "how do you deploy?"
