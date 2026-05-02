# Module 05 — Data Engineering for ML (Week 9)

> **What this module owns:** the data layer that ML engineers own. Pipelines, validation, feature stores, schema evolution, streaming basics. Most ML production failures are data failures — this module is where you stop having those.

---

## Why One Week (Not Two)

Data engineering is a discipline of its own. A senior data engineer is different from a senior ML engineer.

What an ML engineer needs is the **interface layer**: enough vocabulary, enough patterns, enough hands-on to design data flow into and out of an ML system.

This week installs that interface — not a full DE curriculum.

---

## Concepts (in learning order)

### 1. The data pipeline mental model
- ETL vs ELT — the difference and when each fits
- Batch vs streaming — and the hybrid (lambda, kappa architectures, briefly)
- Idempotency — why every pipeline step must be replayable
- **Depth target:** sketch a 5-step ML data pipeline on a whiteboard, identify each step's failure mode

### 2. Storage choices for ML
- Parquet (columnar) — why it dominates ML batch storage
- Delta Lake / Iceberg — Parquet + ACID transactions (briefly)
- HDF5, Zarr — when you need them (large arrays, scientific data)
- Object stores (S3, GCS, Azure Blob) — the lingua franca
- **Depth target:** explain why Parquet beats CSV for ML workloads with 5 specific reasons

### 3. Schema management
- Schema-on-read vs schema-on-write
- Schema evolution: backward / forward compatibility
- Pydantic for runtime validation, Avro/Protobuf for cross-service
- **Depth target:** evolve a Pydantic model to add a field, maintain backward compatibility, write the migration

### 4. Data validation in pipelines
- Great Expectations — the standard
- Pandera — the Pydantic-style alternative
- What to validate: schema, ranges, uniqueness, freshness
- **Depth target:** add Pandera validation to a real pipeline, demonstrate a validation failure

### 5. Feature stores
- The problem they solve: train/serve skew, feature reuse, point-in-time correctness
- Open-source: Feast, Hopsworks
- Cloud-native: Vertex AI Feature Store, Azure ML Feature Store
- Online vs offline feature stores
- **Depth target:** build a tiny custom feature store (Pydantic schema + offline Parquet + online Redis) for a small ML problem

### 6. Data versioning
- DVC — Git for data
- MLflow's data tracking (lighter)
- LakeFS, Pachyderm (heavier)
- Why versioning data matters: reproducibility, model debugging
- **Depth target:** version a dataset with DVC, change it, roll back

### 7. Streaming basics (lite)
- Kafka — topics, partitions, consumers
- Redis Streams — when Kafka is overkill
- Backpressure — what happens when consumers can't keep up
- Dead-letter queues
- **Depth target:** write a producer + consumer pair in Python with `kafka-python`, demonstrate backpressure

### 8. Orchestration
- Airflow — DAGs, operators, sensors, the standard
- Prefect, Dagster — the modern alternatives
- When orchestration matters (multi-step, dependencies, retries)
- **Depth target:** write a 4-step Airflow DAG that retries on failure with exponential backoff

### 9. Data drift and quality monitoring
- Distribution drift — KS test, PSI (Population Stability Index)
- Feature drift vs label drift vs concept drift (the 3-way distinction)
- Tools: Evidently AI, NannyML
- **Depth target:** detect drift in a synthetic dataset where you control the shift

### 10. Train / test / serve consistency
- The cardinal sin: feature engineering that differs between training and inference
- Single-source-of-truth feature definitions
- Online/offline parity testing
- **Depth target:** design a system that guarantees train/serve consistency for 5 features

---

## Curated Resources

### Primary
**[Designing Machine Learning Systems (Chip Huyen) — Ch 3–5](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)** — same book that anchors Module 06. Read these chapters this week.

### Reference
**[Designing Data-Intensive Applications (Martin Kleppmann) — Ch 3, 5, 11](https://dataintensive.net/)** — read selectively. The whole book is a senior engineer essential, but for this week stick to those chapters.

### Hands-on tools
- [Pandera docs](https://pandera.readthedocs.io/) — for the validation challenge
- [DVC docs](https://dvc.org/doc) — for the versioning challenge
- [Feast quickstart](https://docs.feast.dev/getting-started/quickstart) — for the feature store challenge

### Skip
- Hadoop / MapReduce content — historical, not for ML engineers in 2026
- Spark deep-dives — relevant only if your job specifically demands it
- "Big data" hype articles — vocabulary without substance

---

## Real Challenges

### Challenge 1 — Streaming aggregation pipeline
- **Task:** simulate a stream of `(user_id, event, timestamp)` events. Build a pipeline that maintains a 7-day rolling per-user feature, written to Parquet hourly.
- **Constraints:** idempotent (replays produce same result). Validates with Pandera. Versions output with DVC.
- **Deliverable:** a Python project + tests + write-up

### Challenge 2 — Tiny feature store
- **Task:** build a feature store that supports both offline (Parquet, batch training) and online (Redis, real-time inference) retrieval. Same feature definition for both.
- **Constraints:** Pydantic-typed feature schemas. Point-in-time correctness for offline. Sub-10ms latency for online.
- **Deliverable:** a small library + benchmark + 1-page architecture doc

### Challenge 3 — Drift detector
- **Task:** given a baseline distribution and a current distribution, output drift metrics (KS test p-value, PSI). Alert if PSI > 0.25.
- **Constraints:** works on both numerical and categorical features. Outputs a structured report.
- **Deliverable:** a single-file library + tests + a notebook applying it to a synthetic dataset where you control the drift

### Challenge 4 — End-to-end pipeline with Airflow
- **Task:** build a 5-step ML data pipeline as an Airflow DAG. Steps: ingest → validate → transform → split → write.
- **Constraints:** retries with backoff, alerts on failure, schema validation between steps.
- **Deliverable:** a DAG file + Docker-compose to run Airflow locally + write-up

---

## Microsoft Cert Mapping

This module's content is partly covered in **Course 5: ML Workflows on Azure** and partly in **Course 6: Production-Ready ML on Azure**. Run those courses in parallel through Modules 05 and 06.

---

## Definition of Done

- [ ] All 10 concepts understood
- [ ] At least 2 Real Challenges completed and pushed
- [ ] One blog post: "Why most ML production failures are data failures"
- [ ] Microsoft Course 5 (started or completed)
- [ ] Module 05 row checked off in `progress.md`

---

## Anti-Patterns

- Treating data engineering as "the data team's problem" — at senior level, you own the data interface
- Skipping validation because "the source is clean" — it never is
- Building a "feature store" that's just a folder of CSVs — that's not a feature store
- Skipping orchestration because "the script just runs in cron" — fine for a demo, dangerous in production
- Spending 2 weeks here — one week is enough at the depth this module targets

---

## What This Module Replaces

- The "I just call `pd.read_csv` and pray" pattern
- The 3am production incident where train/serve features didn't match
- The bewildered "what's a feature store" moment in a senior interview
