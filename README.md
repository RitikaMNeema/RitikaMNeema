# Ritika Neema

**Data & AI Engineer** · San Francisco Bay Area

I build systems people have to trust — data pipelines, and the AI that reads their output. Same discipline either way: know when it's wrong, and stop it before anyone downstream believes it.

**Data engineering** is the production half: incremental and idempotent pipelines, lakehouse table design, orchestration, and quality gates that actually block bad data. 2.5+ years of production AWS + PySpark work at TCS on the Eli Lilly account, now finishing an M.S. in Applied Data Intelligence at San José State.

**AI systems** is where I've been pushing since: multi-agent architectures with the governance around them — citation grounding, RBAC on tools, audit logging, human approval on high-risk actions — plus the model fundamentals underneath (transformers, diffusion and CNNs built from scratch, LoRA, quantization, distillation). I care most about evaluation: golden sets, LLM-as-judge regression checks, and reporting negative results as negative.

The overlap is the work I actually want: streaming pipelines that carry a model, agents that read a pipeline's output and explain it, and evaluation treated as seriously as data quality.

[LinkedIn](https://linkedin.com/in/ritika-neema) · [Portfolio](https://ritikamneema.github.io) · [ritikamukesh.neema@sjsu.edu](mailto:ritikamukesh.neema@sjsu.edu)

---

## Featured work

| Project | What it does | Stack |
|---|---|---|
| [**GitHub Events Lakehouse**](https://github.com/RitikaMNeema/github-events-lakehouse) | Incremental, idempotent lakehouse over the public GitHub event stream. Raw → bronze → silver → gold with a blocking quality gate, documented SLAs, and atomic per-file redo. Deliberately model-free — the hard parts are schema evolution, partition design, and late-arriving data. 33/33 dbt tests green on real data. | Iceberg, Spark, dbt on Trino, Airflow, Postgres |
| [**Healthcare Multi-Agent Copilot**](https://github.com/RitikaMNeema/Healthcare-Multi-Agent-Copilot) | Multi-agent copilot for claims-denial management, built so every answer can be audited: planner/executor/critic agents where the critic verifies citations and claim-level grounding, RBAC at tool discovery *and* execution, typed query interfaces instead of raw SQL, append-only audit logging, PII redaction, and human approval before high-risk actions. Hybrid BM25 + dense retrieval with reranking lifted MRR 0.776 → 0.857. Eval harness with a 30-case golden set; fully reproducible offline against a deterministic mock LLM, on synthetic claims. | LangGraph, FAISS, sentence-transformers, OpenTelemetry, SQLite |
| [**FraudLens**](https://github.com/RitikaMNeema/Large_Scale_Product-Review) | End-to-end big-data pipeline over 20.8M records (11 GB): Spark batch ETL, dual sentiment + fraud models, and a Structured Streaming scorer that flagged 20,048 fraudulent records (3.71%). Includes an autonomous LLM auditor that reviews flagged records over an MCP tool server and emits structured audit reports. The clearest example of the overlap — the model rides the pipeline. | PySpark, Kafka, MLflow, FastAPI, Ollama, FastMCP |
| [**Gemma 4 Developer Agent**](https://github.com/RitikaMNeema/data266-gemma4-agent) | Autonomous software-engineering agent for the Kaggle "Gemma 4 Developer Agent" competition. Given a GitHub-style issue and a frozen Python repo, it localizes the bug, edits through harness tools, and submits a patch scored SWE-bench-style against hidden pytest runs. Single agent on a fixed budget with a four-step plan; 129 public tasks across FastAPI, Requests, Rich and HTTPX. *(team project)* | Gemma 4 (31B, 4-bit QAT), Google ADK, Python |
| [**Urban Traffic & Weather**](https://github.com/RitikaMNeema/Urban-Traffic-Weather-Analysis) | Orchestrated pipeline joining live traffic and weather APIs to surface California congestion hotspots, modeled in Snowflake and visualized for real-time situational awareness. | Airflow, Snowflake, dbt, Preset, TomTom & Open-Meteo APIs |
| [**PaySim Fraud Triage**](https://github.com/RitikaMNeema/paysim-fraud-chain-triage) | Fraud detection on 6.3M mobile-money transactions at 773:1 class imbalance. Chain-aware features (TRANSFER→CASH_OUT), 7 models benchmarked, calibrated CatBoost at PR-AUC 0.9986, and a GREEN/YELLOW/RED triage system with SHAP behind every flag. | CatBoost, scikit-learn, SHAP |

---

## What I work with

**Data & warehousing** — PySpark · Spark SQL · Spark Structured Streaming · Apache Iceberg · Trino · dbt · Airflow · Snowflake · Kafka · DuckDB · PostgreSQL · MySQL · Delta/Parquet · partition & schema-evolution design · idempotent reprocessing · late-arriving data · data contracts & SLAs

**LLM & agentic systems** — LangGraph · LangChain · MCP (Model Context Protocol) · Anthropic Claude API · RAG (hybrid BM25 + dense, reranking) · FAISS · sentence-transformers · Ollama · LoRA fine-tuning · GPTQ quantization · knowledge distillation · agent governance (RBAC, audit logging, human-in-the-loop)

**Evaluation** — golden sets · LLM-as-judge regression checks · citation-grounding verification · retrieval benchmarking (MRR) · model calibration (Platt, isotonic) · pre-registered hypotheses · frozen eval protocols · OpenTelemetry tracing

**Deep learning** — PyTorch · transformers from scratch · CNNs & modern CNN architectures · Siamese / U-Net segmentation · transfer learning · diffusion (DDPM, latent) · GANs & autoencoders · self-supervised (SimCLR, NT-Xent) · CLIP · CUDA (basics)

**Classical ML & statistics** — CatBoost · XGBoost · scikit-learn · SHAP · class-imbalance modeling · time-series forecasting (SARIMA, Prophet) · MLflow · A/B testing · hypothesis testing · power analysis · difference-in-differences · causal impact analysis

**Cloud** — AWS (S3, Athena, Glue, EC2, Redshift, Lambda, EMR, CloudWatch, SNS) · Docker · MinIO/object storage · GitHub Actions · AWS Certified Solutions Architect – Associate

**Languages & tools** — Python · SQL (Advanced) · R · FastAPI · Streamlit · Git · pytest

---

## More projects

| Project | What it does | Stack |
|---|---|---|
| [**Clinverify**](https://github.com/Akashkumarsenthil/Clinical-Discharge-Treatment-Plan-Verification) | Neurosymbolic checker for LLM-generated clinical discharge plans. Compiles each plan into logic and tests it with an SMT solver, naming the broken rule when a plan fails. Runs on a synthetic stand-in, so the whole thing is reproducible without credentialed data. *(DATA 298A team project — I own the model track)* | Python, Z3, pandas |
| [**BuildSafe Vision**](https://github.com/danwaseem/levir-change-detection) | Controlled comparison of three change-detection architectures on LEVIR-CD satellite imagery — the Daudt triad under one dataloader, loss and metric module, with a non-learned baseline floor, three seeds, and freeze-before-test discipline enforced in code. One locked evaluation: test F1 0.780, bootstrap 95% CI [0.770, 0.789]. Both pre-registered hypotheses came out negative and are reported that way. *(DATA 255 team project — I own the losses, config/seed matrix and validation gallery, and [found and fixed two scoring defects](https://github.com/danwaseem/levir-change-detection/pull/1) in the team's reported metrics)* | PyTorch, U-Net, Siamese CNNs |
| [**Netflix Analytics Pipeline**](https://github.com/RitikaMNeema/Netflix-Data-Analytics-Pipeline-Snowflake-dbt-AWS-S3) | Enterprise-shaped warehouse workflow: S3 → Snowflake via `COPY INTO`, then modular, tested, version-controlled dbt transformations into analytics models. | AWS S3, Snowflake, dbt |
| [**SkillSync**](https://github.com/RitikaMNeema/SkillSync) | Three-tier distributed LinkedIn simulation — microservices, Kafka event streaming, and agentic AI workflows for hiring and analytics. *(group project)* | TypeScript, Kafka, microservices |
| [**NL2SQL**](https://github.com/RitikaMNeema/NL2SQL) | Conversational analytics over a cloud-hosted relational database: semantic query understanding, adaptive table selection, and LLM-driven SQL generation across 8+ tables. | LangChain, ChromaDB, Streamlit, Gemini |
| [**LiteGround RAG**](https://github.com/RitikaMNeema/liteground-rag) | Claim-level NLI verification plus targeted retrieval repair for RAG, evaluated fully locally on 80 QASPER questions. | Python, local NLI models |

---

## Graduate coursework

**DATA 266 · Generative AI** — built a mini-GPT from scratch; LoRA fine-tuning of LLMs and of Stable Diffusion 1.5; self-supervised learning (SimCLR / NT-Xent, rotation pretext) on STL-10; GANs and autoencoders; DDPM and latent diffusion from scratch; RAG with chunking, reranking and memory; CLIP zero-shot classification; GPTQ quantization and knowledge distillation; multi-agent pipelines; CUDA kernels for matmul. Also on a Kaggle competition team building an autonomous software-engineering agent on Gemma 4 (Google ADK) that localizes bugs and submits patches against hidden tests, SWE-bench style.

**DATA 255 · Deep Learning** — neural networks from first principles, optimization and initialization, regularization and generalization, CNNs, modern CNN architectures and transfer learning, recognition/detection/segmentation, temporal and multimodal visual signals, CNN interpretability, DeepDream and neural style transfer, sequence and generative models. Team project on bi-temporal building change detection (BuildSafe Vision, above): reimplemented the Daudt FC-EF/FC-Siam triad from scratch and ran a nine-run GPU matrix under a single frozen protocol.

**DATA 298A · MS Project I** — leading a model track on neurosymbolic verification of LLM-generated clinical care plans (Team 6): formal rule catalog, SMT-based plan checking, and an evaluation harness on labeled plans.

**Previous semesters** — *DATA 226 Data Warehousing* (Snowflake, dbt, Airflow, Preset; Netflix and traffic pipelines) · *DATA 245 Machine Learning* (PaySim fraud modeling, model selection, imbalance handling) · *DATA 236 Distributed Systems* (microservices, Kafka, three-tier architecture) · *DATA 230 Data Visualization* · *DATA 220 Statistics & Data Mining*

---

## Education & certifications

**M.S., Applied Data Intelligence** — San José State University · expected May 2027  
**B.Tech, Electronics & Communication Engineering** — CHARUSAT · 2018–2022

AWS Certified Solutions Architect – Associate (2026) · Databricks GenAI Fundamentals · HackerRank SQL (Advanced)
