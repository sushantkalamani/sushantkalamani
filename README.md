<img align="right" width="132" alt="Sushant Kalamani — Data Engineer at Plume Design, Pune" src="./assets/sushant-kalamani.jpeg" />

# Sushant Kalamani

**Data Engineer at Plume Design** · Pune, India · *Building towards Data Systems and AI*

I build production Spark, Airflow, and Delta Lake pipelines across **8+ deployments** on AWS and GCP — and the AI/agent tooling that takes on-call root-cause analysis from hours to minutes.

Outside work, I benchmark local LLMs on an M2 Pro, lift weights (built [Iron Log](https://sushantkalamani.github.io/iron-log/) so I could track sets offline at the gym), and study inference engine internals.

**[sushantkalamani.netlify.app](https://sushantkalamani.netlify.app/)** · **[LinkedIn](https://www.linkedin.com/in/sushantkalamani/)** · **[Email](mailto:sushantkalamani@gmail.com)**

---

## Experience

**Data Engineer · Plume Design** *(Jan 2026 – Present)*
- **Near-real-time pipelines:** Shipped **7 Spark/Scala & Airflow pipelines** moving network analytics from daily batches to **15-min and hourly** updates across **8+ prod deployments** (PII + anonymized Delta tables).
- **EMR on EKS migration:** Moved legacy Databricks reporting jobs to **Airflow on EMR on EKS** — **23 output tables** verified against production with **0 logic bugs**.
- **Lakehouse & live RCA:** Redesigned live Delta freshness tables (**85 GiB / 780k files** reclaimed) and traced root causes across Spark shuffle, Delta MERGE, Postgres (**32 TiB bloat**), and K8s sidecars — cutting a data-quality job from **5–14h → 7 min**.

**Data Engineering Intern · Plume Design** *(Jan 2025 – Dec 2025)*
- First-line incident responder across Airflow and Databricks, zero-downtime **Airflow 1.x → 2.x → 3.x** upgrades, and top committer on [Project Lumos](https://github.com/goyal-chintan/project-lumos).

**B.Tech in Electronics & Computer Engineering · Walchand Institute of Technology** *(2022 – 2025 · 8.9 CGPA)*

---

## Selected Work

- **Weave** — Living architecture map across **125 repos** (`123` commit-anchored evidence cards, `207` code-backed HTTP/Kafka/gRPC links, `601` tests), built via parallel verifier & bug-hunt agent teams.
- **Multi-Agent RCA & Agent Skills** — 5-agent investigator (Jira, Slack, code at deployed tag, docs) + reusable debugging skills powering **200+ source-checked runbooks**.
- **[Project Lumos](https://github.com/goyal-chintan/project-lumos)** — Open-source DataHub CLI for multi-source ingestion, lineage, RBAC, and data-quality checks.
- **[Iron Log](https://sushantkalamani.github.io/iron-log/)** — Single-file, offline-first workout PWA tuned for iOS (`e1RM` progression, PR tracking, consistency heatmap).

---

## ML Systems Lab

- **[Sarvam-1 on Apple Silicon](https://github.com/sushantkalamani/explore-llm)** — MLX vs. Transformers on M2 Pro (`~7×` faster TTFT at 4-bit vs. fp16; `3.1×` throughput from batch 1 → 4).
- **Inside the vLLM Engine** — 49-question source-code map across 20 subsystems of vLLM v1 (PagedAttention, KV-cache lifecycle, prefix caching, chunked prefill, preemption).
- **Transformers for Inference** — KV-cache memory math, prefill (compute) vs. decode (bandwidth) bottlenecks, and `makemore` from scratch.

---

<img align="right" width="148" alt="Tetris pieces assembling into a QR code" src="https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExMG13NjQyb2J4Z2U4NndjMnlqdmU1dm1nMGRxZWo5c2djN2l2Nmx5YyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/Gf5QiP1TWCO8qYKmt7/giphy.gif" />

## Core Stack

- **Data & Infra:** Apache Spark · Scala · Apache Airflow · Delta Lake · EMR on EKS · Databricks · Kafka · Kubernetes · AWS · GCP
- **Systems & Stores:** Python · SQL · PostgreSQL · MongoDB · Docker · CI/CD
- **AI & Inference:** Multi-Agent Systems · MCP · Claude Code · vLLM · MLX · Quantization
