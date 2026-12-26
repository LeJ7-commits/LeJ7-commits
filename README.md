## Hi, Jay Le here

Data engineer at **Viaplay** in Stockholm. I build data-quality platforms, Airflow and dbt pipelines, and AI agents on production data.
I catch bad data before anyone downstream sees it.

Website: https://lej7-commits.github.io/profile/

---

## Tech Stack

| Domain | Tools |
|---|---|
| **Languages** | Python · PostgreSQL · T-SQL · TypeScript · R |
| **Pipelines** | Airflow · dbt · Meltano |
| **Cloud** | AWS (S3, Redshift, Glue, Lambda, Step Functions) · Azure (Data Factory, Blob, SQL) · GCP (BigQuery, Vertex AI) |
| **Lakehouse** | Databricks · Delta Lake · Structured Streaming · PySpark |
| **AI agents** | LangGraph · OpenAI SDK · Nebius Token Factory · Tavily · MCP |
| **Infrastructure** | Terraform · Docker · GitHub Actions · GitLab |

**Certifications:** AWS Solutions Architect Associate · Databricks Data Engineer Associate · Nebius Agentic AI Builder

---

## Current Focus
- **Viaplay** (Aug 2026 to present): ad-sales and content data for a Nordic streamer. Automated data-quality monitoring on the core ad-sales tables, a PostgreSQL v2 cutover, and an MCP server that lets non-engineers ask video-performance questions in plain language.
- **Silko Labs**, co-founder: applied AI for businesses in Uzbekistan → [site](https://lej7-commits.github.io/silko-labs/)

---

## Selected Projects

### Unified Probabilistic Validation (master's thesis, with EnBW)
*One GREEN, YELLOW or RED call for every probabilistic energy forecast.*

- Validation framework for probabilistic energy-market models, built at Lund University with Energy Quant Solutions Sweden and EnBW Group
- Caught a solar model that had 91.4% coverage and was still miscalibrated
- 451 tests, AI-written report cards and a live demo

Repo: https://github.com/LeJ7-commits/unified-probabilistic-validation  
Live demo: https://unified-probabilistic-validation.streamlit.app

---

### 🌿 Daun — Carbon-Aware AI Prompting
*Quantifying the ecological footprint of your AI, in real time, where you actually type.*

A lightweight tool suite that makes LLM usage transparent by converting prompts into cost and environmental signals: **Prompt → Tokens → API Cost → Energy → CO₂**.

- Chrome extension injecting a live token/cost/CO₂ HUD into ChatGPT, Claude, and Gemini
- Web calculator for estimating prompt cost and carbon impact before you send
- Prompt efficiency analyser with inline rewrite suggestions to reduce token waste
- Usage telemetry pipeline → Supabase, powering per-user AI FinOps dashboards
- Built with TypeScript · Vanilla JS (Manifest V3) · Supabase (PostgreSQL) · Vite · React

Repo: https://github.com/LeJ7-commits/daun  
Live demo: https://ibudaun.lovable.app/

---

### Vertex AI Demand Forecasting with Conformal Prediction
*Production-style ML system on Google Cloud with automated training, deployment, and monitoring.*

- BigQuery-based feature engineering
- Vertex AI Pipelines for reproducible training
- Conformal prediction intervals for calibrated uncertainty
- Model registry, online endpoint, and feature drift monitoring

Repo: https://github.com/LeJ7-commits/vertex-ml-demand-forecasting

---

### Near Real-Time Clickstream Streaming Lakehouse (AWS + Databricks)
*Streaming data platform implementing a Bronze–Silver–Gold lakehouse architecture.*

- Near real-time ingestion into S3 with micro-batch Structured Streaming
- Exactly-once semantics with stateful deduplication and watermarking
- Analytics-ready Gold layer for downstream consumption

Repo: https://github.com/LeJ7-commits/clickstream-streaming-lakehouse

---

### Double Descent in Overparameterized MLPs
*A case study of the double-descent curve in deep networks.*

Repo: https://github.com/LeJ7-commits/double-descent-overparameterized-mlps

---

## Contact

- Website: https://lej7-commits.github.io/profile/
- LinkedIn: https://www.linkedin.com/in/jiayangle
- Email: jiayangle@gmail.com
