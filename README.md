# Drake Talley

Senior Data Scientist and AI/ML Engineer in Atlanta. I build production ML and LLM systems for Fortune 500 banks and telecom carriers.

**Enterprise end clients, through Infosys (2022 to 2024):** Morgan Stanley · U.S. Bank · Wells Fargo · Verizon · Lumen

[draketalley.ai](https://www.draketalley.ai) · [LinkedIn](https://www.linkedin.com/in/drake-talley) · [Medium](https://medium.com/@cdraket) · [GitHub](https://github.com/cdtalley)

## Client work

| Client | What I built | Scale |
|---|---|---|
| **Morgan Stanley** | RAG document search on LangChain, GPT and BigQuery. Chunk size, overlap and retrieval depth tuned against the client's labeled query set. | Millions of financial documents |
| **U.S. Bank** | Fraud models (anomaly detection plus supervised classification) deployed on the live payment scoring path, tuned with the bank's fraud and ops teams. | Live, high-volume payments |
| **Verizon** | Led the offshore data science team. Models on network, telemetry and hardware data fed the monthly chaos-engineering report and its executive briefing. | 8-person team |
| **Lumen** | Fulfillment-risk and next-best-action models on the order-fulfillment path. | Order-fulfillment path |
| **Wells Fargo** | Quality-control review of Digital Analytics work against quality and compliance standards. | QC review |
| **Federal fraud program** (CyberData Technologies) | Fraud models moved from SAS to Python, with Spark, Kafka and Databricks pipelines under federal security requirements. | 20 TB+, detection accuracy up 30% |
| **Higher-education client** (PrismBase AI) | Churn model stalled on a "not enough data" verdict. Found the target leak, rebuilt prediction-time features. [Write-up](https://medium.com/@cdraket/the-model-wasnt-broken-the-features-were-ee15ec1ce485) | 0.81 test AUC |
| **Biotech client** (PrismBase AI) | Real-time LC-MS fleet monitor scoring instruments from rolling TIC CV% and intensity, with Thermo .raw replay. | Built in about a month |
| **Oil and gas operator** (PrismBase AI) | Google ADK agent that turns field text, speech and photos into WellView records. Engineering complete, deploying on Google Cloud. | Sole engineer |

Production context: at SentriLock (2022 to 2025) I was lead data scientist on 2.5 TB+ of IoT lockbox data. I cut cloud cost 50%, and the device-health models I worked on cut failures 80% and downtime 35%.

## Selected systems

Open-source builds. Every number below comes from synthetic data, mock providers or a demo database, and each README states its limits.

| Repo | What it does | Measured result (synthetic) |
|---|---|---|
| [agent-eval-harness](https://github.com/cdtalley/agent-eval-harness) | CI gate for tool-using agents: golden tool-call checks plus a calibrated LLM judge | 3 of 3 simulated regressions caught |
| [pit-feature-store](https://github.com/cdtalley/pit-feature-store) | Point-in-time joins on event and arrival time, with a training-serving skew detector | Leaky join 0.971 offline vs 0.501 served; point-in-time 0.825 both |
| [drift-to-retrain](https://github.com/cdtalley/drift-to-retrain) | Drift detection, shadow scoring and a confidence-interval promotion gate | 0 false alarms in 1,055 days; p-value-only KS raised 345 |
| [llm-gateway](https://github.com/cdtalley/llm-gateway) | Cost routing, semantic cache, PII redaction and provider failover in front of LLM APIs | Outage success 8.2% without breaker, 98.7% with it |
| [governed-text2sql](https://github.com/cdtalley/governed-text2sql) | LLM-written SQL parsed, allowlisted and run on a read-only connection | 0 of 66 injection attempts caused harm |
| [predictive-maintenance-dispatch](https://github.com/cdtalley/predictive-maintenance-dispatch) | Remaining-useful-life model feeding a Google ADK dispatch agent | 99.8% of work orders carried the right skill |
| [leakage-audit](https://github.com/cdtalley/leakage-audit) | Library and CLI for target, temporal and post-outcome leakage | 4 of 4 planted leaks, 0 false alarms |
| [Student-Prediction](https://github.com/cdtalley/Student-Prediction) | Retention and lead scoring with a published leakage fix | Lead AUC 1.000 to 0.78 after the fix |
| [DocuMind](https://github.com/cdtalley/DocuMind) | Local-first RAG on FastAPI, Chroma and Ollama with enforced citations | 53 tests, 21 RAG regression cases |
| [iot-incident-agent](https://github.com/cdtalley/iot-incident-agent) | Workload-aware anomaly detection and a triage agent for device telemetry | 30 of 30 faults, 0 false alarms |

Also: [Google ADK Portfolio](https://github.com/cdtalley/Google-ADK-Portfolio), [PrismLens](https://github.com/cdtalley/PrismLens), [mcp-connect-starter](https://github.com/cdtalley/mcp-connect-starter).

## Stack

Python, SQL, PySpark, XGBoost, LightGBM, PyTorch, SHAP · LangGraph, LangChain, Google ADK, MCP, Ollama · Databricks, Spark, Kafka, BigQuery, PostgreSQL · Vertex AI Pipelines, Azure ML, Docker, GitHub Actions, FastAPI

Open to senior data science and AI/ML engineering roles, and contract work through [PrismBase AI](https://www.prismbase.ai).
