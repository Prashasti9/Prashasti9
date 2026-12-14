<h1 align="center">Hello, I am Prashasti</h1>
<h3 align="center">AI engineer building retrieval and agentic systems that cite their sources, measure their quality, and respond "I do not know" rather than guess</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/prashasti-srivastava-7bb41711b"><img src="https://img.shields.io/badge/LinkedIn-0A84FF?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/MS_Data_Science_%26_AI-USF-16A34A?style=for-the-badge&labelColor=2563EB" alt="MS Data Science and AI, University of San Francisco">
  <img src="https://img.shields.io/badge/9_years-in_data-9333EA?style=for-the-badge&labelColor=0891B2" alt="9 years in data">
</p>

<p align="center"><b>Visa · BCG · Optum · Genpact · IBM</b></p>

---

### Areas of Expertise

| Focus | Approach |
|---|---|
| **Grounded RAG** | Hybrid retrieval, reranking, citation verification, and transparent refusals |
| **Measured Quality** | Golden evaluation sets, Ragas scoring, and CI gates that block regressions |
| **Agentic Workflows** | LangGraph state machines, tool use, and evidence-linked outputs |
| **Data Pipelines** | Spark, SQL star schemas, orchestration, and free-tier deployment |

---

### Featured Projects

#### [FDA GuidanceRAG](https://github.com/Prashasti9/FDA_GuidanceRAG): cited answers to FDA guidance questions, or a transparent "I do not know"
- **Overview:** A retrieval-augmented generation system over 84 FDA CMC guidance documents. Every sentence must cite a source passage, and a validator verifies each citation.
- **Approach:** Four switchable retrieval stacks (vector, BM25 hybrid, and two cross-encoder rerankers). A LangGraph flow retries once and then refuses to answer.
- **Results:** Recall@5 of **92%**, faithfulness of **0.98**, and **12 of 12** unanswerable questions correctly refused. A GitHub Actions gate blocks any pull request that lowers quality.
- **Stack:** Python · LangGraph · OpenAI · ChromaDB · Ragas · [Live demo](https://prashasti9.github.io/FDA_GuidanceRAG/)

#### [Founder Compass](https://github.com/Prashasti9/founder-compass): evidence-backed venture capital deal sourcing
- **Overview:** Collects public signals from GitHub, Hacker News, arXiv, and Y Combinator, then scores each individual on three separate axes using GPT-4o.
- **Approach:** Every score links to its source. Insufficient evidence is marked as *unscorable*, and gaps in the memo are flagged rather than filled in.
- **Team:** Four members, Hack-Nation Global AI Hackathon · [Live demo](https://foundercompass.world)

#### [Live Answer Card](https://github.com/Prashasti9/live-answer-card): real-time answers during sales calls
- **Overview:** Listens for a prospect's technical question and displays a grounded two-to-three-keyword answer in approximately three seconds. When confidence falls below the threshold, it intentionally displays nothing.
- **My Contribution:** The retrieval lane, including corpus ingestion, the retrieval module, and the Render deployment.
- **Team:** Four members, 12-hour Prompt Driven Hackathon (Palo Alto), built prompt-first with Claude Code

#### [AI Shorts](https://github.com/Prashasti9/AI-News-Application): AI news in 60 words
- **Overview:** An Inshorts-style progressive web app that selects the five most important AI stories each day from approximately 30 sources and delivers a single notification.
- **Approach:** Keyword filtering, cross-outlet de-duplication, a 0 to 10 importance score that penalizes clickbait, and extractive summaries, all without paid AI APIs.
- **Stack:** Python · FastAPI · Postgres (Neon) · Render · GitHub Actions

---

### Additional Projects

| Project | Description | Stack |
|---|---|---|
| [Agentic AI Payments Governance](https://github.com/Prashasti9/agentic-payments-governance-sim) | Research code for a simulation study of governance controls for AI agents in real-time payments, including a validation against the AgentCommerceBench benchmark | Python · scikit-learn · Jupyter |
| [AI Crisis Decision Room](https://github.com/Prashasti9/AI-Crisis-Decision-Room) | Multi-agent crisis-response prototype with live public APIs and Slack alerts (IBM SkillsBuild team project) | LangGraph · IBM watsonx.ai / Granite · Streamlit |
| [Hospital Quality vs Spending](https://github.com/Prashasti9/hospital-quality-db) | Analysis of whether hospitals that spend more per Medicare patient deliver better care, using six CMS datasets in a star schema (team of five) | PostgreSQL · Metabase · Docker |
| [Amazon Appliance Insights](https://github.com/Prashasti9/amazon_appliance_insights) | Spark RDD pipeline that cleans 2.1 million Amazon reviews and joins them to product metadata (team of five, in progress) | PySpark · Databricks · GCP |
| [FinLLM](https://github.com/Prashasti9/FinLLM) | End-to-end anti-money-laundering alert review with a Dagster pipeline, rules, Isolation Forest, XGBoost, and human-in-the-loop retraining | Dagster · MLflow · XGBoost |

---
### Open source

- **[SHAP](https://github.com/shap/shap)**, the explainability library: [accepted answer](https://github.com/shap/shap/discussions/4188) on why `KernelExplainer` works for nonlinear (polynomial) models, and when `ExactExplainer` is the better choice
- - [![Accepted answer](https://img.shields.io/badge/SHAP-Accepted_Answer-2ea44f?style=flat-square&logo=github&logoColor=white)](https://github.com/shap/shap/discussions/4188) **[SHAP](https://github.com/shap/shap)**, the explainability library: answer on why `KernelExplainer` works for nonlinear (polynomial) models, and when `ExactExplainer` is the better choice

---
### Technical Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=flat-square&logo=dagster&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5B00?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

<p align="center"><i>I am open to AI engineering roles. Please connect with me on <a href="https://www.linkedin.com/in/prashasti-srivastava-7bb41711b">LinkedIn</a>.</i></p>
