# Drake Talley

Senior data scientist and AI/ML engineer. Founder of [PrismBase AI](https://www.prismbase.ai).

I build production ML and LLM systems end to end: the data pipelines under them, the models, the services that serve them, and the evaluation that proves they work. Nine years in data, six-plus in data science and AI, across public health, federal fraud, banking, telecom, real estate IoT, higher education and biotech. The thread through all of it: a model is only as good as the data behind it, so I check where every feature comes from before I trust a metric.

**[draketalley.ai](https://www.draketalley.ai)** · **[prismbase.ai](https://www.prismbase.ai)** · **[LinkedIn](https://www.linkedin.com/in/drake-talley)** · **[Medium](https://medium.com/@cdraket)**

## Career

**Public health data (2017–2020).** I started as a data analyst at the Georgia Department of Public Health, replacing manual reporting with Python and SQL (30% faster reporting cycles) on HIPAA-protected data used by program staff and leadership.

**Federal fraud detection (2021–2022).** At CyberData Technologies I moved fraud models from SAS to Python and built Spark, Kafka and Databricks pipelines for a 20 TB+ federal environment, raising detection accuracy 30% under federal security requirements.

**Real estate IoT.** As lead data scientist on 2.5 TB+ of production data, I worked across IoT device telemetry, access-event time series and geospatial real estate data, built predictive maintenance and risk models for the lockbox fleet, and replaced one-off notebooks with a company-wide Vertex AI train, evaluate and deploy path that cut model rollout time 30%. At **SentriLock** (2022–2025), my data science work on IoT device telemetry and access-event data delivered **50% lower cloud cost, 80% fewer failures, and 35% less downtime.**

**Banking and telecom consulting via Infosys (2022–2024, concurrent).** I built RAG document search on LangChain, GPT and BigQuery for Morgan Stanley and tuned chunking and retrieval against a labeled query set, deployed fraud models on US Bank's live payment scoring path, and built fulfillment-risk models for Lumen. At Verizon I led an 8-person offshore data science team whose models on network, telemetry and hardware data fed monthly chaos-engineering reports on infrastructure resilience.

**Higher education and biotech, PrismBase AI (2026–present).** For a higher-education client I took over a churn and outreach model stalled at "not enough data," found the target leakage, rebuilt prediction-time features and reached 0.81 test AUC. I wrote up the leakage pattern (an `exit_date` feature that only exists after a customer leaves) in [The Model Wasn't Broken. The Features Were.](https://medium.com/@cdraket/the-model-wasnt-broken-the-features-were-ee15ec1ce485) For a biotech client I built a real-time monitoring system for a live fleet of LC-MS lab instruments in about a month: interpretable scoring from rolling signal stability and intensity, a fleet dashboard with about a 1-second refresh, and raw-file replay for offline review. AI coding tools let me design and ship whole systems at that pace; the judgment about the data stays mine.

## Featured repositories

| Repo | What it shows |
|---|---|
| **[DocuMind](https://github.com/cdtalley/DocuMind)** | Local-first RAG (FastAPI, Chroma, Ollama, Next.js) with structured citations, two indexed libraries and a measured ablation of baseline, FLARE-style, HyDE and multi-query retrieval. |
| **[Google ADK Portfolio](https://github.com/cdtalley/Google-ADK-Portfolio)** | Multi-agent app on Google ADK (Gemini or local Ollama): tool-grounded answers, least-privilege tool partitions, and golden-trajectory evals in CI. |
| **[leakage-audit](https://github.com/cdtalley/leakage-audit)** | Library and CLI that flags target, temporal and post-outcome leakage in tabular data, built from the churn-model incident above. |
| **[iot-incident-agent](https://github.com/cdtalley/iot-incident-agent)** | Seasonal and workload-aware anomaly detection for IoT telemetry, a tool-grounded triage agent and a synthetic-fleet benchmark. |
| **[Student-Prediction](https://github.com/cdtalley/Student-Prediction)** | Lead scoring and student retention on synthetic enrollment data. Audited, found post-outcome features and resampling before the split, fixed both and published the before and after numbers (lead AUC 1.000 to 0.78, retention 0.83 to 0.74). |
| **[PrismLens](https://github.com/cdtalley/PrismLens)** | RAG evaluation CLI: claim-level hallucination rate, retrieval precision and citation accuracy with LLM-as-judge, runs locally. |
| **[MCP Connect Starter](https://github.com/cdtalley/mcp-connect-starter)** | MCP server starter with read-only SQL enforced twice, per-tool scopes, PII redaction and audit logs. |

## Skills and tools

- **ML and data science:** XGBoost, LightGBM, scikit-learn, PyTorch, anomaly detection, time series, geospatial features, SHAP, drift monitoring, leakage auditing
- **LLMs and agents:** RAG, retrieval evaluation, LLM-as-judge, LangGraph, LangChain, Google ADK, MCP, Ollama
- **Data engineering:** Spark, Databricks, Kafka, BigQuery, SQL, PostgreSQL, Redis
- **MLOps and platform:** Vertex AI Pipelines, Cloud Composer, Azure ML, Docker, GitHub Actions, FastAPI
- **Trust and governance:** data provenance, PII redaction, RBAC, audit trails, HIPAA

Based in the Atlanta area. Open to remote data science, AI/ML engineering, data engineering and forward-deployed roles.
