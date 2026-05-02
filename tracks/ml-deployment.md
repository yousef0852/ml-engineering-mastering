# Track — ML Deployment / Platform

> The track for engineers who want to be the platform person — distributed training, inference at scale, ML infrastructure.
> Less glamorous than LLMs, but the highest-paid track in big-tech and Saudi enterprise.

---

## Vocabulary To Own

**Distributed training:** DDP, FSDP, ZeRO, pipeline parallelism, tensor parallelism, gradient checkpointing
**Inference:** Triton, vLLM, ONNX, TensorRT, dynamic batching, model quantization (int8, fp16, fp4)
**Orchestration:** Kubernetes deep, Helm, Argo Workflows, Kubeflow
**Observability:** Prometheus, Grafana, OpenTelemetry, Jaeger
**Storage:** S3-compatible object stores, Parquet, Delta Lake
**Cost:** spot instances, autoscaling, GPU economics

---

## Papers / Long-form To Read

### Distributed training
1. ZeRO (Rajbhandari 2020) — memory-efficient distributed training
2. Megatron-LM (Shoeybi 2019) — tensor parallelism
3. PyTorch FSDP paper / blog
4. FlashAttention (Dao 2022)

### Inference
5. vLLM PagedAttention (Kwon 2023)
6. Triton Inference Server architecture docs
7. TensorRT optimization guide

### Systems
8. Designing Data-Intensive Applications (Kleppmann) — Ch 1, 2, 5, 7, 8, 11
9. Site Reliability Engineering (Google SRE book) — selected chapters

---

## Books

### Primary
**[Designing Data-Intensive Applications (Kleppmann)](https://dataintensive.net/)** — the senior bar for systems thinking. Read selectively.

### Practical
**[Kubernetes Patterns (Bilgin Ibryam)](https://www.oreilly.com/library/view/kubernetes-patterns/9781492050278/)** — for K8s depth.

---

## Hard Projects (Pick 2)

### Project 1 — Distributed Training Pipeline
- Train a non-trivial model (≥ 1B params) across 2+ GPUs using FSDP
- Implement proper checkpointing + recovery
- Measure scaling efficiency (wall-clock time vs single-GPU)
- Public write-up of the engineering tradeoffs

### Project 2 — High-Throughput Inference Service
- Deploy a transformer model with Triton (or vLLM for LLMs)
- Achieve a specific p95 latency target under N concurrent requests
- Implement dynamic batching
- Public benchmarks vs vanilla FastAPI deployment

### Project 3 — ML Platform on Kubernetes
- Build a small ML platform on K8s: training jobs (Argo Workflows), model registry (MLflow on K8s), serving (KServe or custom), monitoring (Prometheus)
- Helm chart for the whole stack
- Cost monitoring

### Project 4 — Observability Stack For ML
- Take an existing ML service. Instrument fully: metrics (Prometheus), logs (Loki or ELK), traces (Jaeger)
- Build a Grafana dashboard with the RED method + ML-specific metrics
- Alerting rules for latency / error / drift

### Project 5 — GPU Cost Optimization Case Study
- Take a model training pipeline. Reduce its cost by ≥ 50% without losing accuracy.
- Possible levers: spot instances, mixed precision, gradient accumulation, smaller batch + more gradient steps
- Public write-up with before/after numbers

---

## Interview Questions

- "Walk me through how you'd train a 70B model on 8 GPUs."
- "Explain DDP vs FSDP vs ZeRO."
- "How does Triton's dynamic batching work?"
- "Design an autoscaling policy for an inference service with bursty traffic."
- "What's the difference between latency-optimized and throughput-optimized inference?"
- "How do you debug a memory leak in a Python ML service?"

---

## Voices To Follow

| Person | Focus |
|---|---|
| Stas Bekman | Distributed training internals (HF) |
| Tim Dettmers | Quantization, hardware-aware ML |
| Tri Dao | FlashAttention, efficient inference |
| Charles Frye (Modal Labs) | ML infrastructure |
| Aleksa Gordić | Practical infrastructure tutorials |

---

## Definition of "Specialist"

End of 12 weeks:
- 6+ papers interrogated
- 2 hard projects shipped
- One open-source contribution to a serving / training framework (vLLM, Triton, FSDP, etc.)
- Comfortable on K8s + Triton at production depth
- Can answer any senior infrastructure interview question without notes
