<h1 align="center">Hi, I'm Prashasti 👋</h1>
<h3 align="center">AI engineer building retrieval and agentic systems that cite their sources, measure their quality, and say "I don't know" instead of guessing</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/prashasti-srivastava-7bb41711b"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/MS_Data_Science_%26_AI-USF-00543C?style=for-the-badge" alt="MS Data Science & AI, USF">
  <img src="https://img.shields.io/badge/9_years-in_data-6E40C9?style=for-the-badge" alt="9 years in data">
</p>

<p align="center"><b>Visa · BCG · Optum · Genpact · IBM</b></p>

---

### 🛠️ What I build

| | Focus | How |
|---|---|---|
| 📚 | **Grounded RAG** | Hybrid retrieval, reranking, citation checks, honest refusals |
| 📏 | **Measured quality** | Golden eval sets, Ragas scoring, CI gates that block regressions |
| 🤖 | **Agentic workflows** | LangGraph state machines, tool use, evidence-linked outputs |
| 🔁 | **Data pipelines** | Spark, SQL star schemas, orchestration, free-tier deployment |

---

### ⭐ Featured projects

#### 📋 [FDA GuidanceRAG](https://github.com/Prashasti9/FDA_GuidanceRAG): ask FDA guidance a question, get a cited answer or an honest "I don't know"
- **What:** RAG over 84 FDA CMC guidance documents. Every sentence must cite a source passage, checked by a validator.
- **How:** four switchable retrieval stacks (vector, BM25 hybrid, two cross-encoder rerankers); a LangGraph flow retries once, then refuses
- **Result:** Recall@5 **92%**, faithfulness **0.98**, **12/12** unanswerable questions refused; a GitHub Actions gate blocks any PR that lowers quality
- **Stack:** Python · LangGraph · OpenAI · ChromaDB · Ragas · [▶ Live demo](https://prashasti9.github.io/FDA_GuidanceRAG/)

#### 🧭 [Founder Compass](https://github.com/Prashasti9/founder-compass): evidence-backed VC deal sourcing
- **What:** pulls public signals from GitHub, Hacker News, arXiv and YC, then scores each person on three separate axes with GPT-4o
- **How:** every score links back to its source. Thin evidence is marked *unscorable*, and memo gaps are flagged instead of filled in.
- **Team:** 4 people, Hack-Nation Global AI Hackathon · [▶ Live demo](https://foundercompass.world)

#### 🎧 [Live Answer Card](https://github.com/Prashasti9/live-answer-card): real-time answers during sales calls
- **What:** hears a prospect's technical question and shows a grounded 2–3 keyword answer in about 3 seconds. Below the confidence bar it deliberately shows nothing.
- **My part:** the retrieval lane: corpus ingestion, the retrieval module, and the Render deployment
- **Team:** 4 people, 12-hour Prompt Driven Hackathon (Palo Alto), built prompt-first with Claude Code

#### 📰 [AI Shorts](https://github.com/Prashasti9/AI-News-Application): AI news in 60 words
- **What:** an Inshorts-style phone app (PWA) that picks the 5 most important AI stories a day from ~30 sources and sends one notification
- **How:** keyword filtering, cross-outlet de-duplication, a 0–10 importance score that penalises clickbait, and extractive summaries, all without paid AI APIs
- **Stack:** Python · FastAPI · Postgres (Neon) · Render · GitHub Actions

---

### 📂 More projects

| Project | What it is | Stack |
|---|---|---|
| [Agentic AI Payments Governance](https://github.com/Prashasti9/agentic-payments-governance-sim) | Research code: a simulation study of governance controls for AI agents in real-time payments, plus a check on the AgentCommerceBench benchmark | Python · scikit-learn · Jupyter |
| [AI Crisis Decision Room](https://github.com/Prashasti9/AI-Crisis-Decision-Room) | Multi-agent crisis-response prototype with live public APIs and Slack alerts (IBM SkillsBuild, team project) | LangGraph · IBM watsonx.ai / Granite · Streamlit |
| [Hospital Quality vs Spending](https://github.com/Prashasti9/hospital-quality-db) | Do hospitals that spend more per Medicare patient give better care? Six CMS datasets in a star schema (team of 5) | PostgreSQL · Metabase · Docker |
| [Amazon Appliance Insights](https://github.com/Prashasti9/amazon_appliance_insights) | Spark RDD pipeline that cleans 2.1M Amazon reviews and joins them to product metadata (team of 5, in progress) | PySpark · Databricks · GCP |
| [FinLLM](https://github.com/Prashasti9/FinLLM) | End-to-end AML alert review: Dagster pipeline, rules + Isolation Forest + XGBoost, human-in-the-loop retraining | Dagster · MLflow · XGBoost |

---

### 🧰 Stack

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

<p align="center"><i>Open to AI engineering roles. Let's connect on <a href="https://www.linkedin.com/in/prashasti-srivastava-7bb41711b">LinkedIn</a>.</i></p>
