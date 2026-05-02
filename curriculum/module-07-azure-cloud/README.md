# Module 07 — Azure Cloud (Weeks 12–13)

> **What this module owns:** Azure ML at production depth. Training pipelines, model deployment, monitoring, cost control. Aligned tightly with the Microsoft Azure for AI/ML course in the Microsoft Professional Certificate.

---

## Why Azure (And Not AWS / GCP)

Three reasons:
1. **Saudi enterprise reality** — Azure has the largest enterprise footprint in KSA (regulatory + Microsoft partnerships)
2. **The cert** — the Microsoft Azure AI & ML Engineering Professional Certificate is Azure-specific
3. **Vendor lock-in is reversible** — once you understand cloud ML on one provider, the second is 30% effort

Pick Azure first. AWS / GCP later if the role demands it.

---

## Concepts (in learning order)

### 1. Azure account fundamentals
- Subscriptions, resource groups, regions
- Azure CLI (`az`) basics
- Service principals + managed identities
- Cost analysis at the resource group level
- **Depth target:** create a resource group, deploy something, delete it cleanly without leaving orphaned resources

### 2. Azure Machine Learning (Azure ML) workspace
- Workspace as the central container
- Compute targets: CI (compute instance), CC (compute cluster), AKS, ACI
- Datastores and datasets
- The Azure ML Python SDK v2 (NOT v1)
- **Depth target:** stand up an Azure ML workspace, register a dataset, run a training job from your laptop

### 3. Training pipelines on Azure ML
- Components — reusable steps
- Pipelines — composed of components
- Pipeline parameters and outputs
- Scheduling pipelines
- **Depth target:** build a 3-step pipeline (data prep → train → eval) using the SDK v2 components

### 4. Model registration and deployment
- Registering a model from a job output
- Online endpoints (real-time, REST)
- Batch endpoints (offline, scheduled)
- Managed online endpoints — autoscaling, traffic split, blue/green
- **Depth target:** deploy a model to a managed online endpoint, send a prediction request, view logs

### 5. Azure ML environments
- Curated environments vs custom Docker
- Environment versioning
- Conda + pip + Docker hybrid environments
- **Depth target:** build a custom environment with a specific PyTorch version and verify it on training jobs

### 6. Compute orchestration and cost
- When to use compute clusters (training) vs instances (interactive)
- Low-priority compute for cost reduction
- Idle shutdown for compute instances
- Reading the cost analysis dashboard
- **Depth target:** train the same model two ways (standard vs low-priority) and compare cost

### 7. Monitoring deployed models
- Application Insights integration
- Data drift monitoring (Azure ML built-in)
- Endpoint metrics (request count, latency, errors)
- Custom logging from your model code
- **Depth target:** deploy a model with drift monitoring enabled, simulate drift, see the alert fire

### 8. MLflow on Azure ML
- Azure ML acts as an MLflow tracking server (already!)
- Logging from inside Azure ML jobs
- Reading runs and registered models via the MLflow API
- **Depth target:** train a model logged via MLflow on Azure ML, retrieve and load it from the registry

### 9. Generative AI on Azure (intro)
- Azure OpenAI Service — what it is, how it differs from openai.com
- Prompt flow — Azure's tool for building LLM apps
- Vector search via Azure AI Search
- **Depth target:** build a small RAG app using Azure OpenAI + Azure AI Search

### 10. CI/CD with Azure DevOps or GitHub Actions
- Azure DevOps pipelines vs GitHub Actions for Azure ML
- Service connections and authentication (managed identity preferred)
- Promoting models across environments (dev → staging → prod)
- **Depth target:** GitHub Actions workflow that retrains on data update, registers the model, deploys to staging endpoint

---

## Curated Resources

### Primary
**[Microsoft Learn — Train and deploy machine learning models with Azure ML SDK v2](https://learn.microsoft.com/en-us/training/paths/train-deploy-machine-learning-models-azure-ml-sdk-v2/)** — official, deep, free.

### Secondary (the cert course)
**[Microsoft Azure for AI and Machine Learning (Coursera)](https://www.coursera.org/learn/microsoft-azure-for-ai-and-machine-learning?specialization=microsoft-ai-and-ml-engineering)** — this exact course is the spine of Module 07. Take it in parallel.

### Reference
**[Azure ML SDK v2 Python docs](https://learn.microsoft.com/en-us/python/api/overview/azure/ai-ml-readme)** — bookmark, search as needed.

### Cost discipline
**[Azure Cost Management docs](https://learn.microsoft.com/en-us/azure/cost-management-billing/)** — read the "set up budgets and alerts" section. Burn money once, never again.

### Skip
- Random YouTube "Azure ML in 30 minutes" videos — superficial
- Old SDK v1 tutorials — deprecated, will mislead you
- AWS comparisons — distracting at this stage

---

## Real Challenges

### Challenge 1 — Full Azure ML pipeline
- **Task:** build an end-to-end Azure ML pipeline for a real ML problem (your choice). Steps: data registration → data prep component → training component → eval component → model registration.
- **Constraints:** SDK v2 only. Components are reusable (could be applied to a different dataset). Outputs are versioned.
- **Deliverable:** a public repo + a 1-page architecture diagram

### Challenge 2 — Managed online endpoint with traffic split
- **Task:** deploy two versions of a model to the same managed online endpoint. Set up a 90/10 traffic split.
- **Constraints:** demonstrate metrics differ between v1 and v2 (e.g., one is intentionally slightly worse). Show how Azure ML attributes traffic.
- **Deliverable:** Azure ARM/Bicep template (or SDK script) + screenshots of the metrics dashboard

### Challenge 3 — Drift monitoring in production
- **Task:** deploy a model. Configure data drift detection on its inputs. Send synthetic drifted traffic. Confirm Azure ML's drift detector catches it.
- **Constraints:** alert routes to email or webhook. Document the false-positive / false-negative tradeoff.
- **Deliverable:** repo + write-up of the drift you simulated and the detector's response

### Challenge 4 — Cost-optimized training
- **Task:** train a non-trivial model (≥ 1 hour on standard compute). First run on standard compute, then on low-priority. Measure cost difference.
- **Constraints:** must complete the low-priority run despite preemption (use checkpointing).
- **Deliverable:** before/after cost report + a write-up of the checkpointing strategy

### Challenge 5 — RAG on Azure OpenAI
- **Task:** build a small RAG app using Azure OpenAI for generation and Azure AI Search for retrieval. Deploy as an Azure Function or Container App.
- **Constraints:** sources cited in every answer. Telemetry to Application Insights.
- **Deliverable:** public repo + deployed demo URL

---

## Microsoft Cert Mapping

This module is the **direct counterpart** of:
- **[Microsoft Azure for AI and Machine Learning](https://www.coursera.org/learn/microsoft-azure-for-ai-and-machine-learning?specialization=microsoft-ai-and-ml-engineering)** — Course 7 of the Microsoft cert

These two run in lockstep. Treat the curriculum module as the "build it" layer and the Coursera course as the "be tested on it" layer.

---

## Definition of Done

- [ ] All 10 concepts understood
- [ ] At least 2 Real Challenges completed and pushed
- [ ] One blog post: "Azure ML pipelines vs Kubernetes pipelines: when to choose what"
- [ ] Microsoft Course 7 completed
- [ ] Azure resources cleaned up (don't leave a $200/month lab running)
- [ ] Module 07 row checked off in `progress.md`

---

## Anti-Patterns

- Following Azure tutorials in the portal — the SDK is what you'll use professionally; learn it from day 1
- Forgetting to delete compute clusters / managed endpoints — Azure bills hourly
- Using SDK v1 because some old blog post is still indexed — v1 is deprecated
- Treating Azure ML as "just a Kubernetes wrapper" — it's a discipline of its own
- Skipping the cost dashboard until the bill arrives

---

## What This Module Replaces

- The "I've heard of Azure ML" hand-wave
- The credibility gap when a Saudi enterprise role asks for hands-on Azure
- The "I'd need to learn the cloud" line in interviews
