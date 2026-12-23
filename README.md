# Drake Talley

Founder & Principal AI Engineer @ [prismbase.ai](https://prismbase.ai) | AI Engineer & Forward Deployed Engineer | LLM agents, RAG and evals in production. Atlanta.

I build production AI end to end: LLM agents, RAG, machine learning, and the data under it, with trusted data sources and provenance. Building LLM systems since 2022; early to AI-assisted engineering as a JetBrains AI Assistant pilot user. Shipped systems are judged on production metrics: detection accuracy, retrieval quality, and monitoring operators can act on. 10 years in data, 6+ in data science and AI.

- +30% fraud detection accuracy on a 20 TB+ federal environment (SAS to Python on Spark/Databricks)
- RAG over millions of financial documents for a Fortune 500 bank
- Real-time monitoring for a life-sciences instrumentation company's LC-MS instrument fleet, built in about a month

[LinkedIn](https://www.linkedin.com/in/drake-talley) · [PrismBase AI](https://prismbase.ai)

## How I think

- **Leakage is a data-lineage problem.** A feature computed after the outcome makes offline scores meaningless. In [pit-feature-store](https://github.com/cdtalley/pit-feature-store) a leaky join scores 0.971 AUC offline and 0.501 in serving; joining on event and arrival time gives 0.825 in both (synthetic data).
- **Statistical significance is not practical significance.** A KS test on thousands of rows a day flags shifts too small to matter, including normal weekday cycles. [drift-to-retrain](https://github.com/cdtalley/drift-to-retrain) adds Bonferroni correction and an effect-size floor: 0 false alarms in 1,055 monitored days, against 345 from p-values alone (synthetic fleet).
- **Measure the judge before trusting it.** An uncalibrated LLM judge is an unvalidated model in the release path. [agent-eval-harness](https://github.com/cdtalley/agent-eval-harness) picks its threshold on one labeled split and reports Cohen's kappa on the other, because raw agreement doesn't correct for chance.
- **Guardrails before execution.** LLM-written SQL is parsed and allowlisted before it runs on a read-only connection ([governed-text2sql](https://github.com/cdtalley/governed-text2sql)).

## What I build

| Capability | Production work | Result |
|---|---|---|
| **LLM and RAG systems** | RAG document search over millions of financial documents in a regulated bank, with chunking and retrieval depth tuned against a labeled query set (Morgan Stanley, via Infosys) | Millions of documents searchable |
| **AI agents** | A multimodal Google ADK agent that turns field text, speech and photos into structured well records, built as sole engineer (oil and gas operator, PrismBase AI) | Engineering complete, deploying on GCP |
| **Fraud and risk ML** | Fraud models moved from SAS to Python on Spark and Databricks under federal security requirements; bank fraud models on a live payment scoring path (CyberData federal program; U.S. Bank, via Infosys) | Detection accuracy up 30% on 20 TB+ |
| **Real-time monitoring** | A live LC-MS instrument fleet monitor scoring health from rolling TIC CV% and intensity, with raw-file replay (life-sciences instrumentation company, PrismBase AI) | About 1-second refresh, multiple instrument types |
| **Predictive ML that survives production** | A churn model stalled on a "not enough data" verdict: found the target leak and rebuilt prediction-time features (higher-education client, PrismBase AI; [write-up](https://medium.com/@cdraket/the-model-wasnt-broken-the-features-were-ee15ec1ce485)) | 0.81 test AUC |
| **IoT and telemetry analytics** | Network, telemetry and hardware models feeding monthly chaos-engineering reports and the executive briefing; led an 8-person offshore team (Verizon, via Infosys). Also fulfillment-risk models for Lumen and analytics QC for Wells Fargo | Infrastructure resilience reporting |

Industries: finance and banking, telecom, federal, biotech, energy, higher education, real estate tech.

Production context: at SentriLock (2022 to 2025) I was lead data scientist on 2.5 TB+ of IoT lockbox data. I cut cloud cost 50%, and the device-health models I worked on cut failures 80% and downtime 35%.

## Selected systems

Open-source builds. Every number below comes from synthetic data, mock providers or a demo database, and each README states its limits.

| Repo | What it does | Measured result (synthetic) |
|---|---|---|
| [FieldBrief](https://github.com/cdtalley/FieldBrief) · [live demo](https://drake-talley-fieldbrief.vercel.app) | Forward-deployed demo: messy utility telemetry to cited field briefs, with human approval on the one write tool | 20 of 20 planted incidents detected; 20-case golden set with a CI gate. Synthetic data |
| [agent-eval-harness](https://github.com/cdtalley/agent-eval-harness) · [live demo](https://agent-eval-harness-lemon.vercel.app) | CI gate for tool-using agents: golden tool-call checks plus a calibrated LLM judge | 3 of 3 simulated regressions caught. Synthetic data |
| [llm-gateway](https://github.com/cdtalley/llm-gateway) · [live demo](https://llm-gateway-dusky.vercel.app) | Cost routing, semantic cache, PII redaction and provider failover in front of LLM APIs | Outage success 8.2% without breaker, 98.7% with it |
| [governed-text2sql](https://github.com/cdtalley/governed-text2sql) · [live demo](https://governed-text2sql.vercel.app) | LLM-written SQL parsed, allowlisted and run on a read-only connection | 0 of 66 injection attempts caused harm. Synthetic data |
| [predictive-maintenance-dispatch](https://github.com/cdtalley/predictive-maintenance-dispatch) · [live demo](https://predictive-maintenance-dispatch.vercel.app) | Remaining-useful-life model feeding a Google ADK dispatch agent | 99.8% of work orders carried the right skill |
| [rag-retrieval-eval](https://github.com/cdtalley/rag-retrieval-eval) · [live demo](https://rag-retrieval-eval.vercel.app) | BM25 vs dense MiniLM vs hybrid on a synthetic corpus that includes superseded drafts | Hybrid MRR 0.750, dense 0.725, BM25 0.650 on 30 queries. Adversarial MRR about 0.38 to 0.44 |
| [leakage-audit](https://github.com/cdtalley/leakage-audit) · [live demo](https://leakage-audit-eight.vercel.app) | Library and CLI for target, temporal and post-outcome leakage | 4 of 4 planted leaks, 0 false alarms. Synthetic data |
| [pit-feature-store](https://github.com/cdtalley/pit-feature-store) · [live demo](https://pit-feature-store.vercel.app) | Point-in-time joins on event and arrival time, with a training-serving skew detector | Leaky join 0.971 offline vs 0.501 served; point-in-time 0.825 both |
| [drift-to-retrain](https://github.com/cdtalley/drift-to-retrain) · [live demo](https://drift-to-retrain.vercel.app) | Drift detection, shadow scoring and a confidence-interval promotion gate | 0 false alarms in 1,055 days; p-value-only KS raised 345 |
| [DocuMind](https://github.com/cdtalley/DocuMind) | Local-first RAG on FastAPI, Chroma and Ollama with enforced citations | 53 tests, 21 RAG regression cases |
| [Student-Prediction](https://github.com/cdtalley/Student-Prediction) | Retention and lead scoring with a published leakage fix | Lead AUC 1.000 to 0.78 after the fix |
| [iot-incident-agent](https://github.com/cdtalley/iot-incident-agent) · [live demo](https://iot-incident-agent.vercel.app) | Workload-aware anomaly detection and a triage agent for device telemetry | 30 of 30 faults, 0 false alarms |
| [crm-score-push](https://github.com/cdtalley/crm-score-push) · [live demo](https://crm-score-push.vercel.app) | Forward-deployed case study: score data contract, CRM upsert and rollout runbook for student risk scores | 48 contacts upserted, 0 contract rejections, 33 tasks opened |
| [commerce-marts-dbt](https://github.com/cdtalley/commerce-marts-dbt) · [live demo](https://commerce-marts-dbt.vercel.app) | dbt staging and marts with tests, Snowflake Terraform and a DuckDB path for CI | dbt build and terraform validate pass in CI, no Snowflake account needed |

Also: [Google ADK Portfolio](https://github.com/cdtalley/Google-ADK-Portfolio), [PrismLens](https://github.com/cdtalley/PrismLens), [mcp-connect-starter](https://github.com/cdtalley/mcp-connect-starter).

## Stack

Python, SQL, PySpark, XGBoost, LightGBM, PyTorch, SHAP · LangGraph, LangChain, Google ADK, MCP, Ollama · Databricks, Spark, Kafka, BigQuery, PostgreSQL · Vertex AI Pipelines, Azure ML, Docker, GitHub Actions, FastAPI

Open to senior data science and AI/ML engineering roles, and contract work through [PrismBase AI](https://www.prismbase.ai). Follow this profile for new systems and write-ups.
